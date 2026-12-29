# Hikorobo 2027 設計記録

2026-12-30 時点の議論の記録。実装仕様書ではない。決定事項と提案を区別する。

## 機体コントローラ (RobotController)
- XIAO ESP32-C5、Arduino Core for ESP32、PlatformIO、FreeRTOSを基本方針とする。対応状況は実装前に確認する。
- 主センサーはMicoVIO。気圧センサー追加は未決定。
- 本番はPC通信に依存せず、機体内で制御を完結させる。

## 機能別文書
- [通信階層・運用 (CommunicationTask)](communication/README.md)
- [状態量通信 (Telemetry)](communication/telemetry.md)
- [共通状態量・共有機構 (SharedTypes / StateSharing)](shared/states.md)
- [パラメータ管理 (ParameterManager)](parameters/README.md)
- [時刻・通信品質 (TimeSynchronizer / CommunicationMonitor)](communication/time-and-quality.md)

## 今後の検討
制御タスク、センサー処理、経路追従、アクチュエータ処理、通信管理、地上局ブリッジ、無線法令適合性。詳細クラス構造は未確定。

参考: https://github.com/shunsei-t/hikorobo2026_controller
