# 外部ソフトウェアの仕様と設計メモ

このドキュメントは、保守・開発担当者向けに**ソースコードだけからは読み取りにくい外部ソフトウェアの仕様や制約**と、**このリポジトリにおける重要な設計理由**をまとめたものです。

上流のコミット固定値やパッケージバージョンといった変わりやすい情報はここには記載せず、各 `Dockerfile` を正としています。

---

## EDCB (`xtne6f/EDCB`)

### xtne6f 版の採用と `CompatFlags=4095`
- Linux 環境での動作において、`tkntrec` 版（`my-build`）と `xtne6f` 版（`work-plus-s-*` タグ）の実質的な挙動差は `CompatFlags` の扱いのみです（`tkntrec` 版は `4095` 固定、`xtne6f` 版は `EpgTimerSrv.ini` の `[SET] CompatFlags` を参照し既定は `0`）。
- `xtne6f` 版はリリースごとにタグが打たれるため、履歴改変があってもタグとコミットの対応でビルド再現性を保てます。
- `tkntrec` 版の EpgTimerNW（Windows クライアント）との互換性を維持するため、プロビジョニングで既定値として `CompatFlags=4095` を書き込みます（Legacy WebUI からは閲覧のみで変更不可）。

### BonDriver とチャンネル定義の認識
- EDCB が認識する BonDriver 一覧は、`Setting/` 内の `*.ChSet4.txt` のファイル名（`(` より前の文字列 + `.so`）から構築されます（`EpgTimerSrvSetting.cpp`）。ChSet4 が存在しない BonDriver は EDCB から存在しないものとして扱われるため、本数 0 の種別は ChSet4 を作らないことで無効化しています。
- `ReloadSetting`（制御コマンド / Lua API）は `ChSet5.txt` と ini のみを再読み込みし、**BonDriver 一覧と `ChSet4` は起動時にしか読み込みません**。そのため、`edcbctl chscan` や `edcbctl prune` の反映にはコンテナ再起動が必要です。
- チャンネルスキャン（`EpgDataCap_Bon -chscan`）は、`Setting/` の ChSet4 を直接上書きし、`ChSet5.txt` に対しては見つかったサービスの行を置き換えます（その際、EPG 取得対象・検索対象のフラグが既定値にリセットされます）。プロビジョニング側ではスキャン用に一時名の BonDriver を用意し、スキャン後に ChSet5 の既存フラグを復元しています。
- 選局に失敗したチャンネル（バックエンドに空きチューナーが無い場合など）はスキャン中にスキップされ、終了コードもエラーになりません（引数誤り以外は常に `0`）。

### HTTP / HTTPS とアクセス制御（ACL）
- `HttpPort` に `s` 付きポート（HTTPS）が含まれる状態で `ssl_cert.pem` が存在しない場合、EDCB は **HTTP ポートも含めて一切待ち受けず** WebUI に接続できなくなります。
- HTTP（CivetWeb）の `HttpAccessControlList` では、デュアルスタックのポートで IPv4 クライアントが IPv4 射影アドレス（`::ffff:a.b.c.d`）として見えることがあるため、既定値に IPv4 と IPv4 射影アドレスの両方を含めています。
- TCP（`Common/TCPServer.cpp`）の `TCPAccessControlList` は各ルールを接続元のアドレスファミリーで評価し、解釈できないルールが 1 つでもあると接続を拒否します。**IPv4 と IPv6 のルールを混在させるとすべての接続が拒否される**ため、既定値は IPv4 のみにしています。
- ホスト自身から Docker の公開ポートへ接続すると、EDCB からは Docker ネットワークのゲートウェイ IP（`172.x` など）からのアクセスに見えます。

### 終了処理と btrfs 対策
- `EpgTimerSrv` は SIGTERM を受けると各チューナープロセスへ終了を要求し、最大 30 秒待機してから強制終了します。録画ファイルを安全に閉じるため、`compose.yml` では `stop_grace_period: 2m` を設定しています。
- 録画開始時の領域確保（`fallocate`）は `KeepDisk=1` で制御されますが、`KeepDisk=0` にすると「番組の予定サイズに基づく保存先フォルダ選択」まで無効化されます。そのため、フォルダ選択を維持したまま btrfs 上での `fallocate` のみを抑止するパッチ（`Prealloc=2`）を当てています。
- 録画中にストリーム受信が途絶えても、EDCB 自体は同じチャンネルへの再選局を行いません。mirakc の再起動等で録画が空にならないよう、BonDriver 側で再接続パッチを当てています。

### Legacy WebUI と EMWUI
- Legacy WebUI は、設定をオフにした際にキー削除ではなく `0` を書き込みます。この仕様により、プロビジョニングの「キーが存在しない場合のみ既定値を書く」ルールと衝突せず、WebUI での変更を保持できます。
- EMWUI のライブ視聴（TS-Live!）や PWA は `SharedArrayBuffer` / COOP・COEP のブラウザ制約により、localhost 以外では HTTPS が必須です。
- EMWUI は SSE 通知用に「ブラウザで開いたポート番号 + 10」を使用し、表示ごとに HTTP スレッドを 1 つ占有するため、`HttpNumThreads=50` を既定値としています。
- EMWUI は実行時に `HttpPublic` 配下へサムネイル（`video/thumbs/`）やトランスコードログ（`log/`）を書き込むため、`HttpPublic` はイメージ内ではなくボリューム（`edcb/ini/HttpPublic/`）に配置し、イメージ更新時に差分同期する構成としています。

---

## BonDriver_LinuxMirakc・mirakc / Mirakurun

- `BonDriver_LinuxMirakc` は `dladdr` で自身の `.so` のパスを取得し、末尾に `.ini` を付けた設定ファイルを読み込みます。そのため、接続先・種別ごとに `.so` を別名で**コピー**して配置しています（シンボリックリンク不可）。
- `BonDriver_LinuxMirakc` の受信用リングバッファは、ini の `BUFFER_SIZE` で決まります（`8d74b60` で追加。既定値は 128 MiB で、それ以前は約 23 MiB の固定長）。プロビジョニングが生成する ini では指定せず、上流の既定値を使っています。バッファは `malloc` で確保され、書き込み位置がバッファ全体を一巡するため、受信中の `EpgDataCap_Bon` は 1 プロセスあたり 1 分ほどで約 128 MiB を使います。同時に録画・EPG 取得するチューナー数に応じてメモリ使用量が増えるため、コンテナにメモリ制限を設ける場合は考慮してください。
- チューニング空間（space）は `/api/channels` で同じ `type` が連続する区間ごとに 1 つ割り当てられ、ChSet4 にはその位置インデックスが記録されます。mirakc 側でチャンネルの並びを変えると選局先がずれるため、プロビジョニングで `/api/channels` のハッシュ比較によるずれ検知を行っています。
- mirakc の `/api/services` には TSID が含まれないため、API 応答だけで ChSet4 / ChSet5 を生成することはできず、実スキャンが必要です。
- mirakc は空いているチューナーを `config.yml` の記述順に割り当てます。EDCB と mirakc は互いに独立してチューナーを割り当てるため、両方で「専用チューナー（地上波専用・衛星専用）を先、両対応チューナーを後」に優先配置しています。

---

## 運用・配布に関する設計方針

- **コンテナ名・ボリューム名を固定しない**: 同じホストで本番・検証など複数構成を共存できるよう、`compose.yml` に `container_name` やボリュームの `name:` を書かず、Compose のプロジェクト名に委ねています。
- **設定の 3 層分離**: 環境変数（構成と一致が必要な設定）＞上書き用 ini（固定したい設定）＞WebUI / EpgTimerNW（日常の運用設定）の 3 層に分け、プロビジョニングは「明示されたキー」と「未定義キーの既定値」以外は触りません。
- **再配布・イメージ公開時の注意**:
  - `xtne6f/EDCB` には `LICENSE-Civetweb.md` 以外の再配布条件の明記が見当たりません。`BonDriver_LinuxMirakc` と `EMWUI` は MIT です。
  - 同梱ソースのライセンス文（Civetweb、EMWUI とその同梱ライブラリ、BonDriver_LinuxMirakc、picojson、Lua、lua-zlib）は、イメージの `/usr/local/share/doc/<名前>/` に収録しています。Lua は単独のライセンスファイルがないため、`lua.h` 末尾のコメントを切り出しています。Legacy WebUI の同梱ライブラリのライセンス文は、`HttpPublic/legacy/` 内にあります。
  - `mirakc` コンテナは `libaribb25` を同梱するため、ビルド済みイメージの公開対象外（ローカルビルド前提）としています。
