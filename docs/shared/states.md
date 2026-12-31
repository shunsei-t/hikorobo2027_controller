# 共通状態量 (SharedTypes / StateSharing)

## 決定事項
六つのStateを機体内RTOSタスク間共有とTelemetryで共通利用する。通信専用の状態量を二重管理しない。
- VehicleState: 位置、速度、姿勢、角速度等の機体運動状態。
- SensorState: センサー計測・推定値、品質、有効性。
- RcState: SBUS操縦入力・受信状態。
- ControlState: 目標値、誤差、制御出力。
- ActuatorState: サーボ・ESCへの最終指令。
- FlightState: 飛行モード、異常、フェイルセーフ。

Stateはデータ構造とし、共有機構StateBuffer<T>とは分離する。各タスクが安全に読み書きできる共通インターフェースを設ける。通信が制御を待たせない構造とする。
独立更新される計測値には機体内時刻を保持し、同時取得した成分は時刻を共有する方針。

## 提案・未決定
- C++の固定長struct、Stateごとのhpp、States.hppによる集約。
- ロック待ちの上限、競合時の処理、将来的な別実装への切り替え条件。
- SensorStateとVehicleStateの具体的なメンバー・変換内容は実機仕様と制御設計に応じて決める。責務分離は後述。
- PID等の制御器内部状態とControlStateの具体的な診断項目は制御設計時に決める（責務は後述）。
- 各Stateの具体的なメンバー、単位、座標系、時刻の型は未確定。

## StateBufferと更新主体 (Single Writer / Multiple Readers)

### 決定事項
- 各Stateの更新主体は1タスクに限定し、複数タスクからの読み込みを許容するSWMR方式を採用する。
- StateBuffer<T>は書き込み（publish）と整合したスナップショットの読み込み（snapshot）の共通インターフェースを提供する。具体的なAPIシグネチャは未決定。内部同期方式は後述。
- 更新主体を限定しても読み書きの競合は残るため、StateBuffer実装で整合性を保証する。
- 現時点の更新主体の割当は以下のとおり（タスク詳細設計で必要に応じて見直す）。

| State | 更新主体 | 主な参照先 |
|---|---|---|
| RcState | SbusTask | ControlTask, CommunicationTask |
| SensorState | SensorTask | VehicleStateEstimator（SensorTask内部）, CommunicationTask |
| VehicleState | SensorTask | ControlTask, CommunicationTask |
| ControlState | ControlTask | CommunicationTask |
| FlightState | ControlTask | CommunicationTask |
| ActuatorState | ControlTask | CommunicationTask |

CommunicationStateは通信機能の別途管理対象とし、CommunicationTaskを更新主体とする方向。各Stateの初期値、未更新状態、通知方法、相互整合性は今後の検討事項。

## 最新値保持・同期方式 (Latest Value / Mutex + Snapshot)

### 決定事項
- 6種類すべての共通Stateを最新値保持型とする。publish()は現在値を上書きし、snapshot()は非破壊で整合したコピーを取得する。過去サンプルの蓄積・全件取得を保証しない。
- StateBuffer<T>の初期実装はMutex＋Snapshot方式とする。書き込み・コピーの短時間のみMutexを保持し、制御計算や通信処理の間は保持しない。
- 共通インターフェースと同期方式を分離し、実機で競合・コピー時間・制御周期への影響を測定した結果に応じて別実装を検討する。
- Telemetryの送信待ち履歴はStateBufferではなくTransmissionSchedulerのEncoder別FIFOで保持する。これはEncoderが取得・生成したデータの履歴であり、元Stateのすべての更新を記録する保証ではない。

未決定: 初回publish前の具体的なAPI動作、鮮度判定、Mutex待ち上限、具体的なState間の許容時刻差。

## 共通管理情報 (StateHeader)

### 決定事項
各共通Stateは以下の管理情報を持つStateHeaderを含む。

| メンバー | 型 | 用途 |
|---|---|---|
| timestamp_us | uint64_t | State全体の最終更新時刻（機体内単調時刻、µs） |
| sequence | uint32_t | Stateの更新番号 |
| initialized | bool | 初回publishが完了しているか |

- sequenceはStateの更新ごとに進み、Readerが同じStateの再参照と新規更新を区別するために使用する。周回を考慮する。
- initializedは共有Stateの初期化状態を示すもので、含まれるすべての計測値が有効であることを保証しない。
- State全体の更新時刻とは別に、独立に取得・更新される物理量の取得時刻と有効性を各State内で管理する。同時取得した成分は時刻を共有できる。
- StateHeaderの更新とデータ本体の公開は整合した一回のpublishとして扱う。

取得時刻が得られない場合の扱い、用途別の鮮度許容値は未決定。

## Header自動管理・共通時刻源 (SystemClock)

### 決定事項
- StateBuffer<T>::publish()がMutex保護下でデータ本体とHeaderを一体で公開し、timestamp_us、sequence、initializedを自動更新する。個別計測時刻・受信時刻・制御計算時刻は各更新主体が管理する。
- 共通時刻源として静的ユーティリティクラスSystemClockを設ける。ESP32-C5のArduino Core環境ではESP-IDF API esp_timer_get_time() を内部で利用する。
- nowUs()は起動時（ESP Timer初期化時）を基準とする単調増加の64ビットマイクロ秒時刻、nowMs()はそのミリ秒換算を返す。専用タスクやインスタンスは不要。
- センサー、制御、SBUS、通信品質評価などで共通時刻源を用いる。PCとの時刻対応付けで機体内時刻を補正・変更しない。
- SystemClockはプラットフォーム依存の時刻取得APIを局所化し、単位・型の統一を目的とする。採用するESP32-C5対応PlatformIO環境でビルド・動作を確認する。

参照: https://docs.espressif.com/projects/esp-idf/en/stable/esp32c5/api-reference/system/esp_timer.html

## 計測値の有効性・鮮度 (TimedValue / Data Freshness)

### 決定事項
- 個別に取得時刻・有効性を持つデータは共通テンプレート構造体TimedValue<T>を用いる。全変数への一律適用は不要。同時取得したXYZ成分等は1組として扱う。
- メンバー: value (T)、timestamp_us (uint64_t)、valid (bool)。
- timestamp_usは保持する値に対応した機体内取得時刻であり、StateHeaderの公開時刻とは区別する。センサー固有時刻を機体時刻に対応付けられない場合の受信時刻利用等は実機仕様に合わせて決める。
- validはデータの取得元が判断した有効性を示す。起動直後はfalse。VIOロスト等、無効が確認された際はfalseとし、最終有効値を保持する場合はその取得時刻も維持する。通信途絶等で更新されない場合は鮮度も確認する。
- 有効性と鮮度を区別し、利用側はSystemClockと取得時刻の差を用途別の許容時間と比較する。未取得・無効・時刻不整合のデータは有効な新規計測として扱わない。
- TimedValue自身は固定タイムアウト値を持たない。更新元が有効性を管理し、利用側が使用可否と鮮度を判定する。TelemetryEncoderは必要な値・時刻・有効性を抽出する。
- MicoVIOのUARTメッセージ仕様・有効性の詳細・鮮度許容時間は実機確認後に決める。値が数値上変化しないことだけでロストを判断しない。

## 複数Stateの参照 (Asynchronous Snapshot)

### 決定事項
- 各Stateを独立して更新・公開する。ControlTask等のReaderは処理周期冒頭に必要なStateとParametersのスナップショットを個別に取得し、その周期中はローカルコピーを参照する。
- State間の取得・更新時刻の一致は要求しない。複数Stateの共通ロックや同一時刻への補間・同期機構は初期設計では導入しない。
- 各StateのHeaderおよび個別の計測時刻・有効性を維持し、利用側は鮮度や必要な時刻整合性を確認する。
- 同一計測に由来する物理量は可能な範囲で元の計測時刻・計測識別情報を共有する。StateHeaderのsequenceはStateごとの独立更新番号であり、異なるStateのsequenceの一致を前提にしない。
- 非同期スナップショットはState内部の整合性を保証するが、全Stateを横断した原子的な整合性は保証しない。実機評価で必要になった場合は同期・補間を検討する。

## StateBufferのインスタンス管理 (SharedStates / Dependency Injection)

### 決定事項
- SharedStates構造体に6種類のStateBuffer<T>を集約する（vehicle, sensor, rc, control, actuator, flight）。
- main/setup側でSharedStatesを1インスタンス生成・静的寿命で管理し、各タスクの生成時に参照で注入する（Dependency Injection）。ParameterManagerも同様に必要なタスクへ参照渡しする。
- SingletonのgetInstance()等によるグローバルアクセスは採用しない。単一インスタンスの運用とSingletonパターンを区別する。
- RTOSタスク起動前に共有オブジェクトと同期機構を初期化し、タスクの稼働中は参照先の寿命を保証する。
- SWMRの書き込み制限は読み書きインターフェースの分離により明示する（後述）。

## State読み書き権限 (StateReader / StateWriter)

### 決定事項
- SWMRを設計上の規則だけにとどめず、読み取り用StateReader<T>と書き込み用StateWriter<T>のインターフェースを分離する。
- StateReaderはsnapshot等の読み取り操作、StateWriterはpublish等の書き込み操作を公開する。各タスクには必要な権限のみ参照で注入し、更新主体には必要に応じて読み取り権限も与える。
- SharedStatesは起動側で実体となるStateBufferを所有する。各タスクには書き込み可能なSharedStates全体やStateBuffer実体を直接渡さず、必要なReader/Writerの参照またはそれらを集約したタスク別依存構造を渡す。
- 通信処理は共有Stateについて原則Readerのみ（CommunicationState等の自身が所有する状態は別）。権限分離は公開APIを通した意図しない書き込みをコンパイル時に防止するもので、実行時同期は引き続きStateBufferが担当する。
- 各Stateに対するWriterの配布先は起動側で1タスクに限定する。インターフェース分離だけではWriter参照の複数配布は自動的に禁止されない。

未決定: 抽象基底クラス（virtual interface）か非仮想の型付きビューか、タスク別参照の集約・生成手順等の具体的な実装。

## センサー状態と機体状態の分離 (SensorState / VehicleStateEstimator)

### 決定事項
- SensorStateはセンサー由来の計測値・推定値・品質・有効性を保持する。MicoVIO以外のセンサー追加にも対応できる拡張境界として維持する。
- VehicleStateは機体制御に用いる共通の運動状態とその有効性を保持する。センサー固有の通信形式・データ構造に依存しない。
- SensorTask内にVehicleStateEstimatorを設け、センサー由来のSensorStateから制御用VehicleStateを生成する。初期実装は必要な座標・単位変換や補正を中心とし、高度な状態推定・フィルタリング・センサーフュージョンは必要時に検討する。
- ControlTaskはセンサー情報についてVehicleStateを参照し、SensorStateやMicoVioDriverに直接依存しない。制御上必要な品質・有効性・距離等はセンサー非依存の意味を持つ情報としてVehicleStateに反映する。RcState、Parameters等の他の必要な入力は引き続き利用する。
- CommunicationTaskは解析用途で必要に応じて両Stateを参照できる。

```mermaid
flowchart LR
  subgraph ST[SensorTask]
    D[MicoVioDriver] --> S[SensorState]
    S --> E[VehicleStateEstimator]
    E --> V[VehicleState]
  end
  S --> T[CommunicationTask]
  V --> T
  V --> C[ControlTask]
```

MicoVIOのUARTで取得できる項目、座標系、補正方法、VehicleStateに必要な具体的な状態量は未決定。

## 制御状態とアクチュエータ状態 (ControlState / ActuatorState)

### 決定事項
- ControlStateは目標値・制御誤差・ハードウェア非依存の正規化制御指令などを保持する。
- ActuatorStateは各ESC・サーボへの最終出力指令を保持する。実際の舵角・回転数などの計測フィードバックと区別する。
- ControlTask内のControllerは制御指令の生成を担い、ActuatorManagerは指令を受けて出力割り当て、方向反転、ニュートラル補正、上下限、FlightStateに基づく安全出力への上書きを担う。PwmDriverはハードウェア出力を担当する。
- 両Stateの更新主体はControlTask。タスク間共有のStateBufferを制御周期内の処理伝達に必須とはせず、ローカルデータで処理し、必要な結果を公開する。
- センサーや操縦状態の異常時の安全出力は通常制御指令より優先する。具体的な量・出力値・復帰条件は別途制御・出力設計と実機確認で決定する。

```mermaid
flowchart TD
    V[VehicleState] --> C
    R[RcState] --> C
    subgraph CT[ControlTask]
        C[Controller] --> CS[ControlState]
        CS --> A[ActuatorManager]
        F[FlightState] --> A
        A --> AS[ActuatorState]
        AS --> D[PwmDriver]
    end
    D --> H[ESC / Servo]
```

正規化指令の具体的な型・範囲、左右エルロンのミキシング、PWMの個別設定と検証手順は未決定。

## 制御器内部状態 (ControllerInternalState)

### 決定事項
- PIDの採用を想定するが、具体的な制御則・PID構成は後続の制御設計で決める。
- PID積分値、前回誤差、前回演算時刻等のアルゴリズム固有の内部状態はPIDController等の制御器内部で所有・更新する。独立した第七の共通Stateは追加しない。
- PIDゲイン等の調整値はParametersで管理する。
- ControlStateは制御目標・誤差・出力と、必要に応じP/I/D各項、積分値等の診断用コピーを公開する。通信側は制御器の可変内部状態に直接アクセスしない。
- 診断情報の具体的な項目、制御器の初期化・リセット・モード遷移時の内部状態の扱いは制御設計時に決定する。

## 単位・座標系 (Units / Coordinate Frames)

### 暫定方針
- 内部演算はSI単位を基本とする。位置・距離はm、速度m/s、加速度m/s²、角度rad、角速度rad/s、計算経過時間s、タイムスタンプとPWMパルス幅はµs。操舵指令は-1～1、スロットルは0～1の正規化表現を候補とする。
- 航空・MAVLinkとの整合性を考慮し、世界側はVIO初期基準のローカルNED型（鉛直下向きを+Zとする右手系）、機体側はFRD（前・右・下）を暫定採用する。ローカル座標のX/Yは真北・真東への整列を前提としない。
- SensorStateはセンサー由来座標の意味・有効性を保持し、VehicleStateEstimatorで機体制御用座標系に変換する。
- ユーザー認識ではMicoVIO UART出力はUSB出力とほぼ同じ情報を取得できる見込みだが、座標や単位の厳密な対応は未検証。USB実測を暫定設計の参考とし、UART実測で最終決定する。

### 実機確認項目
- 初期原点・初期方位、軸の順序・符号・右手系、鉛直軸、初期姿勢との関係。
- 位置・速度の座標フレーム、姿勢の回転方向・回転順序・角度単位、センサー取り付け変換。
- UARTとUSBの出力項目・単位・座標の一致、VIOロスト後の原点／方位リセットの挙動。
