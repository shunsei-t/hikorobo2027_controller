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
- [実機評価計画 (Hardware Validation)](validation/README.md)
- [システム起動・RTOSタスク設計 (System Initialization / Task Scheduling)](system/README.md)
- [飛行制御システム (Flight Control System)](control/README.md)

## 今後の検討
制御タスク、センサー処理、経路追従、アクチュエータ処理、通信管理、地上局ブリッジ、無線法令適合性。詳細クラス構造は未確定。

参考: https://github.com/shunsei-t/hikorobo2026_controller

## MicoVIO USB実測試験（2026-12-30）
- 試験資料: `MicoVIO-MicoUSB-1798445953735.csv`。USB接続で取得した実測データであり、意図的にVIOロストを発生させた試験である。
- 先行集計では1985サンプル、約20.54秒、平均約96.6 Hz。USB側の観測値でありUARTの性能保証ではない。
- 取得項目: ローカルXYZ位置、XYZ速度、roll/pitch/yaw、ToF距離、quality、confidence、state、flags、reset、時刻情報。
- VIOロスト時には位置推定が停止し、速度は一部変化する場合がある。姿勢・ToFは更新を継続した。数値の変化だけで有効性を判定しない。
- USB flagsの暫定解釈: bit 0 初期化、bit 1 位置・速度、bit 2 姿勢、bit 3 ToF。bit 4 (0x10) の正式な意味は未確認であり、安全判定には使用しない。
- SensorStateでは通信、初期化、位置・速度、姿勢、ToFの有効性を独立して扱う方針とする。
- 共分散・角速度は取得できない想定で設計し、必須入力としない（実機UARTでは未確認）。
- UART側のメッセージ構成、有効性判定、更新周期、座標系、リセット時の連続性は設計余地として残す。USB flagsをUARTにそのまま適用しない。半自動・自動制御の必須センサー条件は後日決定する。
