# パラメータ管理 (ParameterManager)

## 決定事項
2026年度の責務分担を引き継ぐ。通信側は変更要求を受け付け、ParameterManagerが検証・更新し、共有パラメータを各タスクが参照する。2027年度では専用ParameterTaskを設けず、CommunicationTaskがParameterManagerを呼び出す方向とする。RAM反映とStorageTaskによるNVS保存は分離する。
ParameterManagerは通信層に閉じない機体全体の独立機能とする。
専用のパラメータ定義ファイルを正本とし、型付きの構造体等を生成して parameters.pGain のように参照できる方向とする。内部ではfloat、整数、bool等を適切に使用し、通信との変換を共通化する。

## 提案・未決定
- YAML/JSON等の正本書式、生成ファイルの詳細・生成タイミング。
- 定義項目の必須・任意区分および省略時の既定値。
- 共有アクセス: Mutex＋スナップショット方式（詳細は後述）。
- 飛行中の変更制限、複数値の整合性は詳細未決定。
- 一括取得のタイムアウト・再送回数等の詳細。

2026年度参考: src/parameters/ParameterManager.cpp、ParameterTask.cpp。49項目の定義表と読み書きswitchを手動管理し、通信型はREAL32だった。

## 2026年度Serverを参照した2027年度の運用方針（2026-12-30）
- 参照実装: https://github.com/shunsei-t/hikorobo2026_control_server 。`param_store.py` は `name,value` のCSVをサーバー側に保存し、`api.py` は保存済みCSVを `PARAM_SET` で機体へ書き戻す。機体NVS保存は `/api/storage` の別操作。全パラメータ取得は `PARAM_REQUEST_LIST` / `PARAM_VALUE` を使用。
- **決定**: パラメータ未設定・NVSスキーマ不一致でも、生成済みの初期値で起動し飛行を許可する。多くの値は飛行中リアルタイムで調整する運用。これはパラメータ復旧だけを理由に飛行を一律禁止しないという意味で、SBUSやセンサー等の独立した飛行安全条件は維持する。
- **方針**: 調整値の長期保管はPC側Server、機体RAMは現在値、機体NVSは電源断後の単独起動用。RAM反映とNVS保存は別操作。2027年度も一括保存を基本案とし、ファームウェア変更時の自動マイグレーションは必須としない。
- **実装留意**: NVSの保存データをスキーマ/サイズ等で検証し、不一致・破損時は初期値へフォールバックする。診断状態やServerへの通知方法は未決定。初期値自体は飛行可能な安全な設定とする。
- **未決定**: CSV互換継続か新形式か、2027年度Serverの更新範囲、複数項目の同時反映、飛行中の値変更制限、実際のNVSバージョン形式。

## パラメータ更新・反映確認 (Parameter Protocol)

### 決定事項
- PC側の `ParameterClient` が標準MAVLinkの `PARAM_SET` を送信し、機体の `ParameterHandler` が受け付け、`ParameterManager` が値を検証してRAMに反映する。
- 機体は現在値を `PARAM_VALUE` で応答する。既知のパラメータの更新拒否時も現在値を返す。応答は `TransmissionScheduler` の高優先度経路で送る。パラメータ更新専用ACKは新設しない。
- PC側は送信先・パラメータID・型・値を照合する。値一致を反映確認とし、値不一致を更新失敗として表示する。型ごとの値比較方法は実装時に決定する。
- 応答タイムアウト時はPCが有限回の自動再送を行う。応答値不一致時は自動再送しない。自動再送上限到達時はユーザーに通知し、手動再送を可能にする。
- 一括書き込みは1項目ずつ反映を確認してから次へ進む。更新失敗時は一時停止し、ユーザーが再送・スキップ・中止を選択する。必要に応じて書き込み完了後に別途NVS保存を要求する。
- 再送・タイムアウト管理はPC側の責務とし、機体は要求応答方式を維持する。再送による同じ値の書き込みは冪等に扱う。

### 暫定設定（PC側通信設定）
| 項目 | 初期値 |
|---|---|
| 応答タイムアウト | 500 ms |
| 最大自動再送回数 | 3回（初回送信を除く） |
| 再送間隔 | タイムアウト直後 |

実機での通信品質評価後に調整する。応答のない場合は未反映とは断定できず、反映済みだが応答が欠落した可能性もあるため、PC上では未確認として扱う。

参考: https://mavlink.io/en/services/parameter.html

## パラメータ定義・コード生成 (Parameter Definition / Code Generation)

### 決定事項
- 機体とPCで共通のパラメータ定義ファイルを正本とし、コードおよびPC向けメタデータを自動生成する。手書きの定義表・読み書きswitchの重複管理を廃止する。
- 以下の生成物を基本構成とする（ファイル名・配置の詳細は実装時に調整可能）。

| 生成物 | 責務 |
|---|---|
| `Parameters.hpp` | 型付きパラメータ構造体 |
| `ParameterDefinitions.hpp` | 型・初期値・範囲などの定義 |
| `ParameterRegistry.hpp` | 名前からの読み書き・MAVLinkとの型変換 |
| `parameters.json` | PC側UI等が使用するパラメータメタデータ |

- `ParameterManager` は共有データの検証・更新・排他制御を担い、生成されたRegistryは名前解決や型変換を担う。パラメータ値の更新はManagerの検証を経由する。

### 未決定事項
- 正本の書式、各フィールドの必須・任意区分、ビルドへの組み込み方。
- PC側と機体側の定義バージョンの照合方法。

### 定義フィールド（決定事項）

| フィールド | 用途 |
|---|---|
| `name` | 一意のパラメータ識別子 |
| `type` | 内部データ型 |
| `default` | 初期値 |
| `min` | 下限・入力検証 |
| `max` | 上限・入力検証 |
| `unit` | 単位、PC側表示 |
| `description` | 説明 |
| `group` | SBUS、センサー、通信、制御などの機能別分類 |
| `persistent` | NVS保存対象かどうか |
| `runtime_mutable` | 飛行中に変更を許容するかどうか |

変更の可否・値の範囲はPC側UIだけでなく機体側ParameterManagerでも検証する。具体的なパラメータごとの範囲、飛行中判定方法、変更制限の詳細は未決定。

### 内部型・通信型・命名規則（決定事項）

標準MAVLinkのPARAM_SET / PARAM_VALUEでByte-wise Encodingを採用する。内部型を区別し、生成されたRegistry等で変換を共通化する。対応する代表型は以下のとおり。

| 内部型 | MAV_PARAM_TYPE |
|---|---|
| `float` | `REAL32` |
| `int32_t` | `INT32` |
| `uint32_t` | `UINT32` |
| `uint8_t` | `UINT8` |
| `bool` | `UINT8`（0/1） |

- 内部型は原則32ビット以内とする。
- パラメータ名はsnake_case、ASCIIで最大16文字とし、重複・長さ・文字種を生成時に検証する。
- PC側も同じByte-wise Encodingに対応する。MAVLinkのfloatフィールドを数値としてキャストせず、整数型はビット列を保持する。実装時にPCとMCU間の32ビット全領域（NaN相当ビットパターンを含む）の往復試験を行う。
- 2026年度のREAL32統一方式とは通信型や変換処理が異なるため、PC側の互換対応は別途確認する。

参考: https://mavlink.io/en/services/parameter.html

## 共有パラメータへのアクセス (Parameter Snapshot)

### 決定事項
- ParameterManagerが共有の型付きParametersを管理し、Mutexで読み書きを保護する。
- 各タスクは処理周期の冒頭で `snapshot()` によりParametersのローカルコピーを取得し、その周期内はコピーを参照する。共有領域を直接変更しない。
- 更新はParameterManagerの検証・更新経路を通す。Mutexは整合したコピーや更新に必要な短時間のみ保持し、制御計算・通信送信・NVS書き込み中は保持しない。
- まずMutex＋スナップショット方式を採用する。実機でロック待ち・コピー時間・制御周期への影響を計測し、必要であれば別方式（ダブルバッファ等）を検討する。

実装上の細部（ロック待ちの上限、競合時の扱い、複数値の原子的な更新、タスクごとの参照範囲等）は未決定。

## NVS保存要求・完了確認 (Storage Request)

### 決定事項
- RAM反映とNVS保存は分離する。PCから明示的に保存要求を送る。
- RequestHandlerが要求を受け付け、StorageTaskに保存処理を依頼する。ParameterManagerから取得した整合したスナップショットを保存対象とし、NVS書き込み中は共有パラメータのMutexを保持しない。
- MAVLink標準のCOMMAND_ACKを使用し、受付・処理中（MAV_RESULT_IN_PROGRESS）と最終結果（MAV_RESULT_ACCEPTEDまたはMAV_RESULT_FAILED）を区別する。ACKはTransmissionSchedulerの高優先度経路から送信する。
- 保存中の重複要求は拒否する。保存失敗時はRAM上の現在値を維持する。
- 保存完了を確認できない場合はPC側で未確認として通知する。NVS保存は自動で再実行せず、ユーザーが再要求する。
- 保存処理中もRAM参照・更新を継続可能な設計とする。ただし実際のフラッシュ処理による制御周期への影響は実機評価し、保存を許可する運用状態を決める。

参考: https://mavlink.io/en/services/command.html

## パラメータ一括取得 (Parameter Synchronization)

### 決定事項
- PC接続時またはユーザー要求時に `PARAM_REQUEST_LIST` を送信し、機体から全パラメータを `PARAM_VALUE` で返す。
- PC側は `param_count` と `param_index` を用いて全件の受信を確認し、不足した項目のみ `PARAM_REQUEST_READ` で再要求する。
- パラメータ変更時は当該項目の応答で確認し、飛行中の定期的な全件取得は行わない。
- 一括取得の応答はTransmissionSchedulerの専用中優先度FIFOで扱い、個別の要求応答・ACKを優先し、通常Telemetryより先に処理する。
- 一括取得時のキュー容量・投入制御、タイムアウト・再要求回数、取得中の値変更との整合性は実装時に詰める。欠落を未取得のまま成功とは扱わない。

参考: https://mavlink.io/en/services/parameter.html
