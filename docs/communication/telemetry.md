# 状態量通信 (Telemetry)

## 決定事項
共通Stateから送信対象を選択してMAVLinkへ変換する。State自体はMAVLinkに依存しない。
Telemetryが送信項目・周期を管理し、Encoderが変換を担当し、Transportが送信する。
共通基底TelemetryEncoder<StateT>を設け、State別Encoderが継承する方向。共通変換処理と個別の項目割当を分離する。
State定義と通信定義の責務を分け、通信定義で送信項目、型、単位、時刻表現を指定する。

## 提案・未決定
- 通信定義をYAML等で一元管理し、MAVLinkカスタムXMLと派生Encoderを生成する。mavgenで機体側Cライブラリ・PC側Pythonライブラリを生成する案。書式と生成範囲は未確定。
- 標準メッセージと独自メッセージの併用。
- 個別送信と一括送信の併用。個別取得時刻は維持する。
- 基準時刻と差分による時刻圧縮は候補。まず正確な時刻を優先し、実測後に最適化する。
- 具体的なメッセージ割当、周期、基底クラスの共通処理範囲は未確定。

## 送信スケジューリング (TransmissionScheduler)

### 決定事項（2026-12-30）
- 受信はパケット到着イベントで処理し、送信はEncoderごとの独立周期で生成する。MicoVIOの更新とは同期させない。80 Hz（12.5 ms）は周期設定の基準候補。
- 各Encoderの送信周波数と有効FIFO長をParameterManagerで管理する。0 Hzで生成を停止する。
- ACK、個別パラメータ応答、時刻同期応答は高優先度FIFO、パラメータ一括取得の応答は専用中優先度FIFO、TelemetryはEncoder別の低優先度FIFOに格納する。
- 送信可能になるたび高優先度FIFO、中優先度FIFOの順に確認する。両方が空の場合のみTelemetryの非空FIFOをラウンドロビンで選択し、1件送信する。空のFIFOは飛ばし、次回は前回選択位置の次から巡回する。
- 送信中のパケットは中断しない。下位層への過剰な先行投入を避ける。
- Telemetryは解析・ロギングを主目的とし、一時的な混雑ではFIFOに蓄積する。満杯時は最古の1件を破棄して新規データを格納する。
- 最大容量はEncoderごとに10件と仮決めする。有効長はパラメータで変更する。静的確保し、縮小時は古いデータから破棄する方針。
- CommunicationMonitorはEncoderごとの満杯による破棄回数とTransport送信失敗回数を累積カウントする。起動時に初期化し、PCからのクリア要求は設けない。
- CommunicationStateは練習中に周期送信する。PC側で累積値の差分を監視し、送信周期を手動調整する。機体側で自動変更しない。監視の送信周波数は未決定。

### 構造図

```mermaid
flowchart TD
    P[ParameterHandler] -->|個別応答| H[高優先度 FIFO]
    P -->|一括取得| MQ[中優先度 FIFO]
    R[RequestHandler / ACK] --> H
    M[時刻同期応答] --> H
    subgraph T[Telemetry: Encoderごとの独立周期]
        V[VehicleStateEncoder] --> VQ[Vehicle FIFO]
        S[SensorStateEncoder] --> SQ[Sensor FIFO]
        C[ControlStateEncoder] --> CQ[Control FIFO]
        O[その他の Encoder] --> OQ[個別 FIFO]
    end
    VQ --> RR[Round Robin]
    SQ --> RR
    CQ --> RR
    OQ --> RR
    H --> TS[TransmissionScheduler]
    MQ --> TS
    RR --> TS
    TS --> MP[MavlinkProtocol / Transport]
    TS -. 満杯・送信失敗 .-> CM[CommunicationMonitor]
    CM --> CS[CommunicationStateEncoder]
    CS --> CSQ[監視用 FIFO]
    CSQ --> RR
```

### 送信順序

```mermaid
flowchart TD
    A[送信可能イベント] --> B{高優先度 FIFO にデータあり?}
    B -->|はい| C[高優先度 FIFO の先頭を選択]
    B -->|いいえ| M{中優先度 FIFO にデータあり?}
    M -->|はい| N[中優先度 FIFO の先頭を選択]
    M -->|いいえ| D{非空の Telemetry FIFO あり?}
    D -->|はい| E[ラウンドロビンで次の FIFO から1件選択]
    D -->|いいえ| F[イベント待機]
    C --> G[1件送信]
    N --> G
    E --> G
    G --> A
```

### 実装時に確認する事項
高・中優先度FIFOの容量・満杯時の処理、一括取得時の投入制御・帯域配分（通常Telemetryの長時間停滞を防ぐ方法）、Transportごとの送信可能判定と失敗通知、監視周期、実測帯域とメモリ使用量は未確定。UDPのローカル送信成功はPCへの到達保証ではない。MAVLinkの送信シーケンスは実際の送信順と整合させる。
