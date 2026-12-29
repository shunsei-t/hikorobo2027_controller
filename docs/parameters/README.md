# パラメータ管理 (ParameterManager)

## 決定事項
2026年度の責務分担を引き継ぐ。通信側は変更要求を受け付け、キュー経由でParameterTaskへ渡す。ParameterManagerが検証・更新し、共有パラメータを各タスクが参照する。RAM反映とStorageTaskによるNVS保存は分離する。
ParameterManagerは通信層に閉じない機体全体の独立機能とする。
専用のパラメータ定義ファイルを正本とし、型付きの構造体等を生成して parameters.pGain のように参照できる方向とする。内部ではfloat、整数、bool等を適切に使用し、通信との変換を共通化する。

## 提案・未決定
- YAML/JSON等の書式、生成範囲。
- 定義項目: 名前、型、初期値、範囲、保存対象、単位、説明、変更可能条件。
- 共有アクセス: 周期冒頭でミューテックス保護されたスナップショットを取得する案。確定ではない。
- 反映結果の応答、再送、保存指示、飛行中の変更制限、複数値の整合性は詳細未決定。
- MAVLinkパラメータプロトコルの具体的な採用範囲。

2026年度参考: src/parameters/ParameterManager.cpp、ParameterTask.cpp。49項目の定義表と読み書きswitchを手動管理し、通信型はREAL32だった。
