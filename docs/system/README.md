# システム起動・RTOSタスク設計 (System Initialization / Task Scheduling)

## 基本方針
2026年のタスク責務分担を参考に、ESP32-C5のシングルコア構成に合わせる。Arduino Core / PlatformIO / FreeRTOSを使用する方向。専用ParameterTaskは設けず、共有ParameterManagerを利用する。PC通信から飛行制御を独立させる。

## タスク構成（暫定）
| タスク | 優先度案 | 実行条件 |
|---|---:|---|
| ControlTask | 6 | 周期実行、10 ms (100 Hz)候補 |
| SbusTask | 5 | 1 msポーリングを2026年から流用する案、UART受信イベント方式も候補 |
| SensorTask | 4 | UART受信イベント、MicoVIOの標準80 Hzを基準候補 |
| CommunicationTask | 3 | 受信イベント・送信可能イベント・Encoder別送信周期 |
| StorageTask | 1 | 保存等の要求イベント |

優先度・周期は実測後に決める。SBUSの監視タイムアウトは受信の有無に依存せず評価する。制御周期とPWM信号周期を区別する。Wi-Fi等のシステムタスクとの競合、Tick周波数、フラッシュ処理による停止時間などの確認は[実機評価計画](../validation/README.md)に記録済み。

## 起動設計 (Composition Root; 提案)
- App::begin()をシステムのComposition Rootとして、SharedStates、ParameterManager、モジュール、タスクへの依存性注入と初期化を担当させる。起動後の通常制御には直接関与しない。
- ハードウェアの安全出力確保、共有データと同期機構の初期化、パラメータ初期化・NVS読み込み、依存関係の接続とタスク生成の順で行う。
- DIの参照先および同期機構はタスク実行前に準備する。タスク生成中の部分初期化状態へのアクセスを防止する仕組みは未決定。
- 起動時はSafeStopを維持し、既定の復帰条件に従ってManualへ遷移する。タスク起動完了だけを飛行許可とはしない。
- NVS不一致・未設定時は初期値にフォールバックする。PC通信は飛行可否の必須条件にしない。MicoVIO異常時のモード別条件は制御設計と実測で決める。
- 初期化失敗時の安全出力、途中失敗したタスクの扱い、再初期化する対象・条件は詳細設計とベンチ試験で確認する。

```mermaid
flowchart TD
 A[setup / App::begin] --> H[ハードウェア初期化・安全出力]
 H --> S[SharedStates・同期機構初期化]
 S --> P[ParameterManager・NVS初期化]
 P --> I[モジュール生成・依存関係接続]
 I --> T[タスク生成・実行開始]
 T --> F[FlightState: SafeStop]
 F --> C{復帰条件を満たすか}
 C -->|Yes| M[Manual]
 C -->|No| F
```

2026年参考: https://github.com/shunsei-t/hikorobo2026_controller/tree/main/src

## タスク性能監視 (TaskMonitor)

### 決定事項
- TaskMonitorを独立したRTOSタスクとせず、各タスクが所有する軽量な計測機能とする。SystemClockを用いて処理開始・終了、起動間隔等を計測する。
- 監視項目候補: 実行間隔 period_us、処理に要した経過時間 execution_us、最大経過時間 max_execution_us、周期・締切超過回数 deadline_miss_count、スタック残量の最小観測値 stack_high_watermark。
- 周期タスクの締切超過とイベント駆動タスクの待機時間を区別する。execution_usは割り込み・プリエンプション・ブロック時間を含み得る経過時間であり、専有CPU時間とは区別する。
- TaskMetricsとして整合した統計を公開し、TaskMetricsEncoderと既存TransmissionSchedulerを利用して練習・デバッグ時に低頻度で送信する。制御処理に通信待ちを持ち込まない。
- 本機能は性能評価・デバッグ用とし、安全状態の判定や独立の監視タスクにはしない。監視負荷自体も実機評価する。
- 統計の保持・初期化方法、MAVLink定義、計測窓・送信周期、stack high water markの取得頻度、周期超過の厳密な判定方法は未決定。

## タスク共通基底クラス (TaskBase)

### 決定事項
- 抽象基底クラスTaskBaseを設け、RTOSタスク生成、名称・優先度・スタックサイズの設定、実行入口、TaskMonitorなどの共通処理を集約する。
- PeriodicTaskは周期実行、EventDrivenTaskはイベント待機と受信後の処理を共通化し、TaskBaseを継承する。
- ControlTaskはPeriodicTask、SensorTaskとStorageTaskはEventDrivenTask、CommunicationTaskは複合的な起動条件を管理するためTaskBaseから直接継承する。SbusTaskは初期のポーリング案ではPeriodicTask、イベント方式採用時は見直す。
- 計測開始・終了処理は可能な範囲で基底クラスに集約し、イベント待機や周期待機を実処理時間に混ぜない。
- タスクインスタンスの寿命と起動前初期化はAppが管理する。仮想関数の呼出し時期、イベント待機API、起動失敗処理、TaskConfigの具体的な実装は後述。

```mermaid
classDiagram
    class TaskBase {
        <<abstract>>
        +start()
        #run()
    }
    class PeriodicTask {
        <<abstract>>
        #update()
    }
    class EventDrivenTask {
        <<abstract>>
        #waitEvent()
        #handleEvent()
    }
    TaskBase <|-- PeriodicTask
    TaskBase <|-- EventDrivenTask
    PeriodicTask <|-- ControlTask
    PeriodicTask <|-- SbusTask
    EventDrivenTask <|-- SensorTask
    EventDrivenTask <|-- StorageTask
    TaskBase <|-- CommunicationTask
```

## タスク設定 (TaskConfig)

### 決定事項
- 共通TaskConfigにはタスク名、スタックサイズ（bytes）、優先度を定義する。これらはコンパイル時設定とし、実機負荷評価で調整する。
- PeriodicTaskConfigは周期実行に必要な周期情報を扱う。周期の正本がParameterManagerの場合、起動時等にその値を取得し、重複する独立した設定値を持たせない。
- HardwareConfigはGPIO・UART等の固定ハードウェア構成を管理する。
- 制御周期、SBUSタイムアウト、Telemetry送信周期、FIFO有効容量等の調整可能な値はParameterManagerで管理する。
- パラメータ化と飛行中の変更許可は区別する。runtime_mutableに基づく制限は維持し、制御周期等は起動時にのみ反映する運用も可能とする。
- 起動時限定変更を表す定義方法、反映タイミングの通知、実周期・スタックサイズの確定値は今後決定する。

## 周期実行・演算時間差分 (Periodic Scheduling / Delta Time)

### 決定事項
- PeriodicTaskがFreeRTOSの周期待機機構で設定周期を管理し、SystemClockによる連続する実行開始時刻の差を実測Task dtとして派生クラスへ提供する。単位は秒とする。
- Nominal dt（設定周期）、Task dt（タスク実行間隔）、Measurement dt（新規計測値間の時間差）を区別する。TaskMonitorで周期のばらつきを評価する。
- State取得時刻・更新番号を活用し、同一計測値を再参照した場合と新規計測を区別できるようにする。
- PID等の各制御器がどの時間差分を用いるかは後続の制御設計で決める。初回実行、無効なdt、極端な遅延、締切超過後の周期復帰方法も未決定。
- FreeRTOS Tickの分解能と実際の周期精度は実機評価する。

## ハードウェア抽象化 (Device Driver / HAL)

### 決定事項
- Application層、Device Driver層、HAL相当のプラットフォームAPIを分離する。Applicationは接続機器固有の処理をDriverに委譲する。
- SbusReceiver、MicoVioDriver、PwmDriver、LedDriver等を設計し、Arduino Core / ESP-IDFのUART・PWM・GPIO等のAPIを基本的に直接利用する。既存の抽象化を一律に再ラップする独自HALは作らない。
- SystemClock等、型・意味・依存性を統一する明確な目的のある共通機能は維持する。
- 基本設計方針の確定後、採用バージョンのArduino Core・ESP-IDFの公式資料と実装を調査する。ESP32-C5での対応状況、内部バッファ・コピー・イベント・割り込み・ロック・タイマー・PWMリソース、不要な抽象化やポーリングの有無を確認し、効率的な実装に見直す。プラットフォーム依存の詳細はこの段階で詰め、実機計測で検証する。
