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
- QueueStateBuffer<T> / DoubleStateBuffer<T> 等の実装選択、排他制御、更新主体。
- MicoVIO主体のためSensorStateとVehicleStateの重複範囲は要検討。座標変換・補正後の制御用状態をVehicleStateとする案。
- PID積分値等のControllerInternalStateは制御器内部に保持し、必要に応じControlStateへ反映する案。第七の共通Stateとはしない案。
- 各Stateの具体的なメンバー、単位、座標系、時刻の型は未確定。
