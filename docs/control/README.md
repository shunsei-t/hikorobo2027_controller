# 飛行制御システム (Flight Control System)

## モードの制御概念（決定事項）
- Manual: 操縦者のRC入力から正規化操舵指令を生成し、ActuatorManagerへ渡す。
- SemiAuto: 操縦者が機体状態の目標を与え、機体内のフィードバック制御で指令を生成する。2026年度の姿勢安定化中心の方式から、MicoVIOの位置・速度等を活用した、より高度な操縦支援を目指す。具体的なRC割り当て、姿勢・高度・速度・進行方向等の制御範囲は未決定。
- Auto: 機体内の経路・ミッション管理を目標の生成主体とし、フィードバック制御を介して操舵指令を生成する。PCを必須としない。
- SemiAutoとAutoは必要なフィードバック制御機能を共用できる構造を目指し、目標の生成主体の違いで責務を区別する。具体的な制御層の分割、アルゴリズム、共用する制御器は今後決定する。
- 制御器内部状態の管理、ControlState/ActuatorStateの分離、VehicleStateによるセンサー非依存化は[共通State設計](../shared/states.md)に従う。

## 2026年度との比較
2026年度はManualで手動操舵、SemiAutoでロール・ピッチ角PIDとスティック入力の混合（ラダー・スロットルは手動）、Autoで自動目標姿勢と状況に応じたラダー・スロットル自動指令を用いていた。投下機構はRC入力で操作していた。2027年度の制御アルゴリズムとモード別制御範囲は別途設計する。
参照: https://github.com/shunsei-t/hikorobo2026_controller/blob/main/src/control/ControlTask.cpp

## 今後の議論
1. 制御系全体のブロック構造
2. 姿勢制御
3. 速度・高度制御
4. 経路追従
5. 経路・ミッション管理
6. 投下機構の制御

安全状態の遷移・条件、および各モードでのセンサー有効性の要件は制御設計と実機確認に合わせて明文化する。

## 階層型制御 (Hierarchical / Cascade Control)

### 決定事項
- ミッション管理、誘導（Guidance）、外側制御（Outer Loop）、内側姿勢制御（Inner Loop）、アクチュエータ管理に責務を分離する。
- SemiAutoはRC入力による目標生成、Autoは機体内の経路・ミッションによる目標生成を担う。外側制御、姿勢制御、出力管理は可能な範囲で共用する。
- Manualは正規化操舵指令を生成し、外側・内側フィードバック制御を経由せずActuatorManagerへ渡す。モード・安全状態による出力管理は共通とする。
- 車両状態はVehicleStateを入力とする。各軸の具体的な出力・制御器の接続、どの軸にカスケードを適用するか、各周期は後続設計と実機評価で決める。

```mermaid
flowchart TD
 RC[RC入力] --> M[ManualController]
 RC --> S[SemiAutoController]
 P[Mission / Path] --> A[AutoController]
 S --> G[Guidance / 目標状態]
 A --> G
 G --> O[Outer Loop / 位置・速度等]
 O --> I[Inner Loop / 姿勢]
 V[VehicleState] --> O
 V --> I
 M --> AM[ActuatorManager]
 I --> AM
 AM --> PWM[ESC / Servo]
```

## 姿勢制御 (Attitude Control)

### 決定・暫定方針
- RollController、PitchController、TurnCoordinatorへ責務を分割し、エルロン・エレベーター・ラダーの正規化指令を生成する。
- ロール・ピッチは2026年度同様の角度PIDを初期候補として採用する。MicoVIOから角速度が得られるか未確認のため、角度-角速度カスケード制御は将来の選択肢とする。
- TurnCoordinatorは独立したヨー角PIDではなく旋回協調を中心に設計する。横滑りはこの旋回協調層で考慮する方針。SideslipEstimator / SideslipControllerによるVIOベース推定・補正、旋回フィードフォワードとの統合を候補とする。具体的な採否・制御式は実機評価後に決める。
- 横滑りの推定候補として、VIOの地面基準速度と姿勢から機体座標系の速度を求める方法がある。ただし真の空力横滑り角は対気速度に対する角度であり、VIOだけでは風速と区別できない。低風速仮定、速度・姿勢の同時性、測定有効性、低速時・VIOロスト時の扱いは実機検証し、採否を判断する。
- 具体的な制御式、PID調整値、ラダー制御の詳細、モード別の適用条件は未決定。

## 高度・速度制御 (Altitude-priority / Simplified TECS)

### 決定事項
- 主目的は高度追従・維持であり、速度の厳密な目標追従を必須としない。
- 飛行フェーズ別の基準スロットル（離陸、通常巡航・旋回、上昇、滑空等）をパラメータで管理する。フェーズの区分・遷移条件・値は未決定。
- 基準スロットルに必要に応じた総エネルギー補正を加える簡略化TECS方針とする。u_thr = u_base(phase) + delta_u_energy。初期の固定スロットルのみの評価では補正項を0にできる。エネルギー補正の計算方法、重み、適用条件等は後続設計で決める。
- 高度目標から接近速度（目標鉛直速度）を生成し、鉛直速度制御器で目標ピッチ角を生成、既存PitchControllerで追従するカスケード構成を採用する。
- 急な目標変化を避ける。目標鉛直速度・目標ピッチ・スロットル等の変化を滑らかにする仕組みを設け、具体的な制限値・変化率・モード遷移時の連続性は後続設計と実機評価で決定する。
- VIOの対地速度による運動エネルギー算出は低風速仮定の近似。対気速度や失速余裕を保証するものではない。固定推力で水平飛行可能か、旋回時の干渉、低速時/ロスト時の扱い、滑空時の制御目標は別途確認する。通常の無動力滑空では高度維持を当然の前提としない。

```mermaid
flowchart TD
 F[飛行フェーズ] --> B[基準スロットル]
 E[EnergyController / 補正候補] --> SUM((加算))
 B --> SUM
 SUM --> T[スロットル指令]
 H[目標高度] --> G[AltitudeController / 接近速度生成]
 G --> VS[目標鉛直速度]
 VS --> C[VerticalSpeedController]
 C --> P[目標ピッチ角]
 P --> PC[PitchController]
 V[VehicleState] --> G
 V --> C
 V --> PC
 V --> E
 PC --> A[ActuatorManager]
 T --> A
```

本構成は高度優先の簡略化TECS方針であり、完全なTECSのエネルギーバランス制御式を採用済みという意味ではない。
