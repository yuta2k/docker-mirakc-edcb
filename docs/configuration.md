# 設定・運用リファレンス

EDCB の自動プロビジョニング仕様、環境変数、上書き用 ini、複数バックエンド、チャンネルスキャンなどの詳細リファレンスです。  
基本的な導入手順は [Setup.md](../Setup.md) を参照してください。

## 目次

- [初回起動時に自動で設定される項目](#初回起動時に自動で設定される項目)
- [環境変数一覧](#環境変数一覧)
- [上書き用 ini](#上書き用-ini)
- [アクセス制御](#アクセス制御)
- [接続先（バックエンド）の設定](#接続先バックエンドの設定)
- [チャンネル定義とスキャン](#チャンネル定義とスキャン)

---

## 初回起動時に自動で設定される項目

`edcb/ini`（コンテナ内 `/var/local/edcb`）の各 ini ファイルに、**該当キーが存在しない場合のみ**以下のデフォルト値を書き込みます。既存のキーは書き換えないため、WebUI で変更した設定は維持されます。

| ファイル | キー | デフォルト値 |
|---|---|---|
| `EpgTimerSrv.ini [SET]` | `HttpAccessControlList` | localhost とプライベートアドレス帯 |
| | `EnableTCPSrv`、`TCPAccessControlList` | `1`、localhost とプライベートアドレス帯（IPv4） |
| | `HttpNumThreads` | `50`（EMWUI 推奨値） |
| | `HttpPort` | `ssl_cert.pem` が存在する場合のみ `5510,5520,5511s,5521s` |
| | `EnableHttpSrv`、`SaveDebugLog` | `1`、`1` |
| | `CompatFlags` | `4095`（tkntrec 版 EpgTimerNW との互換用） |
| `EpgTimerSrv.ini [BonDriver_*.so]` | `Count`、`Priority` など | 接続先のチューナー数（[チューナー数の管理](#チューナー数の管理)） |
| `EpgTimerSrv.ini [TVTEST]` | 視聴に使用する BonDriver | チューナーが存在する全 BonDriver |
| `EpgDataCap_Bon.ini` | `SaveLogo`、`[SET_TCP]` | ロゴ保存有効、リモート視聴用の送信先（SrvPipe、`0.0.0.1:0`） |
| `Setting/HttpPublic.ini`、`Setting/XCODE_OPTIONS.lua` | — | EMWUI の設定ファイル（未存在時のみコピー） |

- プロビジョニングの変更内容は起動ログに `provision:` プレフィックス付きで出力されます。変更前のファイルは `edcb/ini/.provision/backup/` に自動バックアップされます（直近 5 回分を保持）。
- WebUI ファイル（`edcb/ini/HttpPublic/`）はイメージの更新に合わせて自動同期されます。差分のあるファイルはバックアップ後に置き換えられます。
- 実際の変更を伴わずに差分だけを確認するには、`docker compose exec edcb edcbctl provision --diff` を実行します。

---

## 環境変数一覧

`edcb.env` または `compose.override.yml` の `environment` で指定します。  
**指定した変数に対応する ini キーは、コンテナ起動のたびにその値で上書きされます。** 未指定の変数はキーが存在しない場合のみデフォルト値を書き込みます。変更を反映するには `docker compose up -d` でコンテナを再作成してください。

### 基本設定

| 変数名 | 内容 | デフォルト |
|---|---|---|
| `PUID` / `PGID` | EDCB を実行するユーザー ID / グループ ID | `1000` / `1000` |
| `UMASK` | 作成ファイルの umask | （変更しない） |
| `TZ` | タイムゾーン | `Asia/Tokyo` |
| `EDCB_HTTP_ACL` | WebUI の接続許可アドレス（`EpgTimerSrv.ini [SET] HttpAccessControlList`） | localhost とプライベートアドレス帯 |
| `EDCB_HTTP_PORT` | `HttpPort` の値（そのまま記述。末尾 `s` で HTTPS） | `ssl_cert.pem` があれば `5510,5520,5511s,5521s` |
| `EDCB_HTTP_NUM_THREADS` | `HttpNumThreads`（1〜50） | `50` |
| `EDCB_TCP_ENABLE` | TCP サーバ（EpgTimerNW 等）の有効化（`true` / `false`） | `true` |
| `EDCB_TCP_ACL` | TCP の接続許可アドレス（`TCPAccessControlList`）。IPv4 と IPv6 を混在させるとすべて拒否されます | localhost とプライベートアドレス帯（IPv4） |
| `EDCB_COMPAT_FLAGS` | `CompatFlags` | `4095` |
| `EDCB_REC_FOLDERS` | 録画保存フォルダ（`Common.ini` の `RecFolderPath<N>`）。カンマ区切り | （書き込まない） |
| `EDCB_LEGACY_ALLOW_SETTING` | Legacy WebUI からの設定変更許可（`true` / `false`）。起動のたびにこの値に戻ります | `false` |
| `EDCB_EMWUI_ALLOW_SETTING_LIST` | EMWUI の設定ページから変更可能な接続元（`Setting/HttpPublic.ini [SET] ALLOW_SETTING_LIST`） | （書き込まない。EMWUI 既定は `127.0.0.1,::1`） |
| `EDCB_CHSCAN` | `first`: `Setting/ChSet5.txt` が無い初回起動時のみ自動スキャン。`never`: 自動スキャンしない | `first` |
| `EDCB_LOG_STDOUT` | EDCB のデバッグログを `docker compose logs` にも出力する（`true` / `false`） | `true` |

### 接続先（バックエンド）

`<名前>` は英大文字で始まる英大文字と数字（最大 32 文字）です。アンダースコアは使えず、`T` と `S` は予約語のため指定できません。

| 変数名 | 内容 | デフォルト |
|---|---|---|
| `EDCB_BACKEND_<名前>_URL` | 接続先 URL（`http://ホスト:ポート`）。ポート省略時は `40772` | （必須） |
| `EDCB_BACKEND_<名前>_TUNERS` | チューナー数。`auto` または `M:2,T:2,S:0` 形式 | `auto` |
| `EDCB_BACKEND_<名前>_PRIORITY` | BonDriver が mirakc / Mirakurun へ送信する優先度 | `10` |
| `EDCB_BACKEND_<名前>_DECODE` | mirakc / Mirakurun 側でスクランブル解除を行うか（`1` / `0`） | `1` |

※ v1 互換の `MIRAKC_ADDRESS` / `MIRAKC_PORT` も引き続き `DEFAULT` の接続先として読み込まれます（`EDCB_BACKEND_DEFAULT_URL` が優先）。

### Docker Compose 用（`.env` に記載）

| 変数名 | 内容 | デフォルト |
|---|---|---|
| `COMPOSE_PROJECT_NAME` | Compose プロジェクト名（コンテナ名・ボリューム名の接頭辞） | ディレクトリ名 |
| `EDCB_HOST_TCP_PORT` | コンテナ内 `4510` を公開するホスト側ポート（`アドレス:ポート` 指定可） | `4510` |
| `EDCB_HOST_HTTP_PORT` | コンテナ内 `5510` を公開するホスト側ポート（同上） | `5510` |

---

## 上書き用 ini

環境変数が用意されていない設定を固定したい場合は、`edcb/overrides/` に ini ファイルを配置します。  
`edcb/ini/` 内の同じ相対パスにあるファイルに対し、**記述したキーだけ**を起動のたびに上書きします。

```ini
; edcb/overrides/BonCtrl.ini
[EPGCAP]
EpgCapTimeOut=20
```

- 配置例: `edcb/overrides/EpgTimerSrv.ini`、`edcb/overrides/Setting/HttpPublic.ini`
- 記述していないキー・セクション・コメントは維持されます。対象ファイルが無ければ新規作成します。
- 配置・変更した内容を反映するにはコンテナを再起動してください（`docker compose restart edcb`。録画中でないことを事前に確認してください）。
- `.ini` 以外のファイル（`.lua`、`.txt` など）は無視され、警告が出力されます。
- 環境変数と同じキーを指定した場合は、環境変数が優先されます（警告が出力されます）。

> [!NOTE]
> **WebUI での設定との関係**: 環境変数や上書き用 ini で指定したキーは、WebUI 上で変更しても次回のコンテナ起動時に指定値へ戻ります。録画マージンや録画プリセットなど WebUI で運用したい項目は、ここには書かないでください。

---

## アクセス制御

WebUI（HTTP）と TCP の接続元は、初回起動時に「localhost とプライベートアドレス帯」へ限定されます。変更する場合は `EDCB_HTTP_ACL` / `EDCB_TCP_ACL` を指定するか、`EpgTimerSrv.ini` を直接編集してください（直接編集した場合の反映には `docker compose restart edcb` が必要です）。

書式は `+`（許可）/ `-`（拒否）と IP アドレス（CIDR 記法可）をカンマ区切りで並べたもので、**最後に一致したルールが適用**されます。

- **HTTP（`HttpAccessControlList`）**: IPv4 の接続元が IPv4 射影アドレスとして見える場合があるため、`+::ffff:192.168.0.0/112` のような記述も必要です（デフォルト値には含まれています）。
- **TCP（`TCPAccessControlList`）**: IPv4 と IPv6 のルールを混在させると、EDCB の仕様によりすべての接続が拒否されます。
- **ホスト自身からの接続**: ホスト上から公開ポート（`http://127.0.0.1:5510/` など）へアクセスすると、EDCB からは Docker ネットワークのゲートウェイ IP（`172.16.0.0/12` の範囲など）に見えます。ACL を厳しく絞る場合、この範囲を許可しないとホスト自身から接続できなくなります（許可されていない場合は応答なく即座に切断されます。LAN 内の他端末からはその端末の IP アドレスに見えます）。

---

## 接続先（バックエンド）の設定

### 同梱の mirakc のみを使う（デフォルト）

接続先の環境変数を何も指定しない場合、同梱の mirakc（`http://mirakc:40772`）へ自動接続します。生成される BonDriver は次の 3 種類です。

| BonDriver | 用途 |
|---|---|
| `BonDriver_LinuxMirakc.so` | 地上波・衛星の両対応チューナー（`M`） |
| `BonDriver_LinuxMirakc_T.so` | 地上波専用チューナー（`T`） |
| `BonDriver_LinuxMirakc_S.so` | 衛星専用チューナー（`S`） |

チューナーが 0 本の種別は、EDCB から認識されないよう自動的に非表示にします。

### 外部の mirakc / Mirakurun を使う

同梱の mirakc を使わない場合は、`compose.override.yml` で `mirakc` サービスを無効化し、`edcb.env` で接続先を指定します。

```yaml
# compose.override.yml
services:
  mirakc:
    profiles: [disabled]
```

```sh
# edcb.env
EDCB_BACKEND_DEFAULT_URL=http://192.168.0.10:40772
```

接続先にはホスト名も指定できます。接続のたびに名前解決を行うため、相手コンテナの再作成で IP アドレスが変わってもそのまま接続できます（IPv6 アドレスは非対応です）。

### 複数の接続先を使う

接続先ごとに `EDCB_BACKEND_<名前>_URL` を定義します。`DEFAULT` 以外の接続先では、BonDriver 名が `BonDriver_LinuxMirakc_<名前>[_T|_S].so` になります。

**別の接続先を 1 つでも指定すると、`DEFAULT` は自動生成されなくなります。** 同梱の mirakc も併用する場合は、`DEFAULT` も明示的に記載してください。

```sh
# edcb.env
EDCB_BACKEND_DEFAULT_URL=http://mirakc:40772
EDCB_BACKEND_VM_URL=http://192.168.0.20:40772
EDCB_BACKEND_VM_TUNERS=M:0,T:1,S:1
```

接続先を追加したあとは、`docker compose up -d` でコンテナを再作成し、`docker compose exec edcb edcbctl chscan VM` で新しい接続先をスキャンしてください（[チャンネル定義とスキャン](#チャンネル定義とスキャン)）。

起動時に接続先へ到達できない場合でも、EDCB 本体は停止せず、前回取得したキャッシュ情報で起動して警告を出します。

### チューナー数の管理

- **`TUNERS=auto`（デフォルト）**: 接続先の `/api/tuners` から種別ごとの本数を取得し、`EpgTimerSrv.ini` に `[BonDriver_*.so]` セクションが無い場合のみ書き込みます。以降は WebUI での変更を優先し、実機の本数と差異がある場合は警告のみ出力します。
- **明示指定（例: `M:2,T:2,S:0`）**: 起動のたびに指定した本数で上書きします（`M` は両対応）。

運用上の注意点:
- **他ソフトと共有しているバックエンド**: 実際の本数より少なめに明示指定してください。EDCB は設定された本数まで同時録画を試みるため、他ソフトがチューナーを占有していると録画に失敗します。
- **優先順位（`Priority`）**: 新規作成するセクションでは、地上波専用・衛星専用を先、両対応を後に割り当てます。これにより、両対応チューナーが片方の放送で埋まるのを防ぎます。
- EDCB と mirakc は別個にチューナーを割り当てるため、mirakc 側の `config.yml` でも専用チューナーを先に記述してください。

### 視聴に使用する BonDriver

EMWUI や KonomiTV でのリアルタイム視聴には、EDCB の「設定メニュー → その他 → 視聴に使用するBonDriver」に登録されている BonDriver が使われます。

初回起動時にはチューナーのある全 BonDriver を自動登録しますが、**後から追加した接続先は自動追加されません**。必要に応じて Legacy WebUI から追加してください（現在の状態は `edcbctl backends` の `view` 列で確認できます）。

### 接続先を削除したときの片付け

環境変数から接続先を外した場合、その接続先のチャンネル定義（`ChSet4`）・`EpgTimerSrv.ini` の `[BonDriver_*.so]` セクション・`[TVTEST]` の行・`.provision/` の記録は自動削除されません。また、ある種別のチューナーが 0 本になった場合は、プロビジョニングが生成した `ChSet4` だけは起動時にバックアップを取ってから自動削除されますが、`[BonDriver_*.so]` セクションと `[TVTEST]` の行は残ります。

起動時に不要な設定が残っている旨の警告が表示されたら、以下のコマンドで片付けてください。

```sh
docker compose exec edcb edcbctl prune --diff   # 削除対象をプレビュー
docker compose exec edcb edcbctl prune          # バックアップを取ってから削除
docker compose restart edcb                     # 録画中でないことを確認してから再起動
```

不要な設定を残したままにすると、EDCB が存在しない BonDriver に予約を割り当てて録画に失敗する可能性があります。

- 自分で配置・編集したチャンネル定義は削除しません（警告のみ出力）。
- `ChSet5.txt` 内のサービスは他バックエンドと共有している場合があるため削除しません。作り直したい場合は `edcbctl chscan --all --rebuild` を使用してください。
- 削除対象の BonDriver にチューナー固定された予約は自動変更せず件数を表示します。WebUI 上で修正してください。

---

## チャンネル定義とスキャン

EDCB のチャンネル定義は、`edcb/ini/Setting/` 配下の `ChSet5.txt`（全サービス共通）と、BonDriver ごとの `<BonDriver 名>(LinuxMirakc).ChSet4.txt` で構成されます。

### 初回の自動スキャン

`Setting/ChSet5.txt` が無い状態で起動すると、すべての接続先を自動でスキャンしてチャンネル定義を生成します（`EDCB_CHSCAN=first`、デフォルト）。結果は地上波専用（`_T`）・衛星専用（`_S`）・両対応（接尾辞なし）へ自動分割されます。

- 1 チャンネルあたり約 8 秒かかります。完了するまで EDCB 本体は起動を待機します。
- スキャン完了後、自動で EPG 取得が実行されます。
- 録画中などでチューナーに空きが無かったチャンネルは取りこぼす場合があります。警告が出た際は、チューナーが空いている時間帯に `edcbctl chscan <名前>` で再実行してください。
- 自動スキャンが行われるのは `ChSet5.txt` が存在しない初回のみです。

### 手動で再スキャンする

接続先を追加したときや mirakc 側のチャンネル構成を変更したときは、手動で再スキャンを実行します。

```sh
docker compose exec edcb edcbctl chscan DEFAULT          # 特定の接続先のみ
docker compose exec edcb edcbctl chscan --all            # すべての接続先
docker compose exec edcb edcbctl chscan --all --rebuild  # ChSet5.txt も作り直す
docker compose restart edcb                              # 反映には再起動が必要
```

- `ChSet5.txt` で変更したサービスごとの設定（EPG 取得対象・検索対象など）は自動的に引き継がれます。
- スキャンに失敗した場合は、元のチャンネル定義をそのまま保持します。
- コマンド終了時に `edcbctl status` の結果が表示されるので、録画中でないことを確認してから再起動してください。

### チャンネル構成ずれの警告が出たとき

コンテナ起動のたびに、接続先のチャンネル構成がスキャン時点から変わっていないかをチェックしています。変化があると次のような警告が出力されます。

```text
provision: WARNING: backend DEFAULT: the channel list of the backend changed since the scan on ... EDCB may tune to the wrong channels; scan again with: edcbctl chscan DEFAULT
```

チャンネル定義の番号は mirakc / Mirakurun のチャンネル並び順に依存しているため、**そのまま運用すると意図しない別チャンネルを選局する恐れがあります**。警告が出たら速やかに `edcbctl chscan <名前>` で再スキャンしてください。

### 自前のチャンネル定義を使う

[ISDBScanner](https://github.com/tsukumijima/ISDBScanner) の EDCB-Wine 用出力など、自分で用意したチャンネル定義を使う場合は `edcb/ini/Setting/` に配置します。ファイル名は BonDriver 名に合わせてください。

- `BonDriver_LinuxMirakc(LinuxMirakc).ChSet4.txt`
- `BonDriver_LinuxMirakc_T(LinuxMirakc).ChSet4.txt`
- `BonDriver_LinuxMirakc_S(LinuxMirakc).ChSet4.txt`
- `ChSet5.txt`

初回自動スキャンを抑止したい場合は `EDCB_CHSCAN=never` を指定してください。

自分で配置した ChSet4 は、プロビジョニングによる上書き・削除の対象外となり、`edcbctl chscan` でもスキャンされません。自動管理（自動分割）へ切り替えたい場合は `--force` オプションを付けて実行します（元のファイルは `edcb/ini/.provision/backup/` にバックアップされます）。

```sh
docker compose exec edcb edcbctl chscan DEFAULT --force
```
