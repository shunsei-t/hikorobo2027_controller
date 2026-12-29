# 通信階層・運用 (CommunicationTask)

## 決定事項
- 通信インターフェース (Transport): ESP-NOW / UDP を起動時に選択する。ESP-NOWは5GHz帯を想定するが、技適・利用条件・実機対応の確認が前提。
- メッセージプロトコル (MavlinkProtocol): MAVLink 2。フレーム化したバイト列をTransportに渡す。
- アプリケーション (CommunicationApplication): Telemetry、パラメータ通信、通信品質監視等。Transportの違いを上位に波及させない。
- 本番モード (CompetitionMode): 約3分の飛行中、PCとの送受信がなくても制御を継続する。経路はPCから逐次送信しない。
- 練習・調整モード (DebugMode): 状態監視、時刻付きログ、確実なパラメータ反映、通信品質評価を重視する。通信断で制御を阻害しない。

## 未決定
通信周期、パケットサイズ・分割、再送方式、モード切替条件、CommunicationManager、GroundStationBridge、RadioValidation。5GHzの法令適合性は未確認。
