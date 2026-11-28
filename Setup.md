# セットアップガイド

このページでは、初回導入から起動・動作確認までの基本手順を簡潔にまとめています。  
v1 から移行する場合は、先に [v1 から v2 への移行手順](docs/migration-v1-to-v2.md) をご覧ください。

> [!NOTE]
> コマンドはすべてこのリポジトリのディレクトリ直下で実行してください。Docker コマンドに root 権限が必要な環境では、適宜 `sudo` を付けてください。

---

## 1. 最短のセットアップ手順

同梱の mirakc を使い、チューナーとカードリーダーがホストに接続されている標準構成の手順です。

```sh
git clone https://github.com/yuta2k/docker-mirakc-edcb.git
cd docker-mirakc-edcb
git checkout v2.0.0                                  # 利用するリリースタグを指定
cp mirakc/config-sample.yml mirakc/config.yml        # チャンネル・チューナーを編集
cp compose.override-sample.yml compose.override.yml  # デバイス・録画保存先を編集
docker compose up -d
docker compose logs -f edcb                          # 初回はチャンネルスキャンに数分かかります
```

起動が完了したら、ブラウザで `http://<ホストのアドレス>:5510/E3/` にアクセスします。

---

## 2. 事前準備

1. **Docker Engine** と **Docker Compose 2.24.4 以降**をインストールしてください。
2. **カードリーダー（pcscd）の扱い**を決めてください。
   - デフォルト（コンテナ内の `pcscd` を使用）の場合は、ホスト側の `pcscd` を停止・無効化してください（例: `sudo systemctl disable --now pcscd.socket pcscd.service`）。
   - ホスト側の `pcscd` を他ソフトと共有したい場合は、[pcscd の構成選択](docs/guides.md#pcscd-の構成選択) を参照してください。
3. 同じホスト上でこの構成を 2 つ以上動かす場合は、先に [同じホストで複数の構成を動かす](docs/guides.md#同じホストで複数の構成を動かす) をご確認ください。

---

## 3. 設定ファイルの準備

### `mirakc/config.yml`（同梱 mirakc を使う場合）

`mirakc/config-sample.yml` を `mirakc/config.yml`（git 管理外）にコピーし、チャンネルとチューナーを定義します。  
[ISDBScanner](https://github.com/tsukumijima/ISDBScanner) で自動生成することもできます。書式の詳細は [mirakc 公式ドキュメント](https://mirakc.github.io/dekiru-mirakc/stable/config/) を参照してください。

- **専用チューナーを先に記載する**: 地上波専用・衛星専用のチューナーと両対応チューナーが混在する場合は、`tuners` で**専用チューナーを両対応チューナーより先**に書いてください。mirakc は記述順に空きチューナーを使うため、両対応チューナーが先に消費されるのを防げます。
- **チャンネルの並び順**: `channels` の順番が EDCB 側のチャンネル番号になります。後から途中に追加・削除した場合は、`edcbctl chscan` で再スキャンしてください。

> 外部の mirakc / Mirakurun のみを使う場合、`mirakc/config.yml` は不要です（[外部の mirakc / Mirakurun を使う](docs/configuration.md#外部の-mirakc--mirakurun-を使う)）。

### `compose.override.yml`（必須）

`compose.yml` は共通定義であり `git pull` で更新されるため、**直接編集しないでください**。  
環境固有の設定は、`compose.override-sample.yml` を `compose.override.yml`（git 管理外）へコピーし、必要な箇所のコメントを外して記述します。

最低限、次の 2 点を設定してください。

- **`mirakc` の `devices`**: チューナーデバイスと、カードリーダー用の USB（`/dev/bus/usb:/dev/bus/usb`）
- **`edcb` の `volumes`**: 録画ファイルの保存先（例: `/mnt/recorded:/recorded`）

**マージのルール**（確認は `docker compose config` で行えます）:
- `devices` / `volumes` は `compose.yml` の定義に追加されます。
- `environment` は同名なら上書き、無ければ追加されます。
- `ports` は追加されます。丸ごと置き換えたい場合は `ports: !override` と書きます。

### `edcb.env`（任意）

EDCB の各種設定を環境変数で指定したい場合は、`edcb.env-sample` を `edcb.env`（git 管理外）にコピーして必要な行だけ有効にしてください。**ファイルが無くてもそのまま起動します。**

```sh
cp edcb.env-sample edcb.env
```

- 環境変数で指定した項目は、コンテナ起動のたびにその値で上書きされます。
- 未指定の項目は初回のみデフォルト値が書き込まれるため、WebUI で変更した設定は維持されます。
- 全変数の一覧は [環境変数一覧](docs/configuration.md#環境変数一覧) を参照してください（`compose.override.yml` の `environment` に書いても同じです）。

### 実行ユーザー（`PUID` / `PGID`）

EDCB は環境変数 `PUID` / `PGID`（デフォルト: `1000` / `1000`）のユーザーで実行されます。`compose.override.yml` の `user:` 指定は使用できません（指定するとエラー終了します）。

- `edcb/ini` は初回起動時（`edcb/ini/Setting/` が空のとき）のみ自動的にこのユーザーの所有権へ変更されます。2 回目以降は所有者を変更せず、書き込めない場合に警告を出します。
- 録画保存先ディレクトリは、このユーザーが書き込める権限にしておいてください。共有グループを使う場合は `compose.override.yml` の `group_add`、ファイル権限を変える場合は `UMASK`（例: `002`）を使用します。

### ポート公開とファイアウォールに関する注意

デフォルトでは TCP `4510`（EpgTimerNW 等）と HTTP `5510`（WebUI）を公開します。

> [!WARNING]
> **Docker が公開したポートは、ホストのファイアウォール（ufw、firewalld など）のルールをバイパスします。**  
> インターネットに直接接続されているホストでは、`.env` ファイル（git 管理外）を作成し、LAN 側の IP アドレスにバインド先を限定してください。

```sh
# .env
EDCB_HOST_TCP_PORT=192.168.0.10:4510
EDCB_HOST_HTTP_PORT=192.168.0.10:5510
```

ホスト側のポート番号だけを変えたい場合は `EDCB_HOST_HTTP_PORT=15510` のように指定します。`compose.override.yml` で HTTPS などのポートを追加する場合も、`- 192.168.0.10:5511:5511` のように IP アドレスを付けて公開先を限定できます。EDCB 自身もデフォルトで接続元をプライベートアドレス帯に制限しています（[アクセス制御](docs/configuration.md#アクセス制御)）。

---

## 4. 起動と動作確認

```sh
docker compose up -d
```

初回はイメージのビルドに数分かかります。進捗は `docker compose logs -f edcb` で確認できます。

初回起動時は次の処理が自動で実行されます。

1. EDCB の設定ファイルを生成し、推奨のデフォルト値を書き込む（[初回起動時に自動で設定される項目](docs/configuration.md#初回起動時に自動で設定される項目)）。
2. 接続先（デフォルトは同梱の mirakc）からチューナー構成を取得し、BonDriver とチューナー数を設定する。
3. チャンネルを自動スキャンしてチャンネル定義を作成する（**完了するまで EDCB 本体は起動を待機します**。49 チャンネルで約 6 分半が目安です）。
4. EDCB を起動し、直後に EPG 取得を開始する。

ログに `WARNING` が出ていないか確認したあと、以下のコマンドで接続先とチューナーの状態を確認できます。

```sh
docker compose exec edcb edcbctl backends
```

```text
DEFAULT: http://mirakc:40772 (reachable)
  kind  BonDriver                   tuners  Count  ChSet4  view
  M     BonDriver_LinuxMirakc.so    4       4      yes     yes
  T     BonDriver_LinuxMirakc_T.so  0       -      no      no
  S     BonDriver_LinuxMirakc_S.so  0       -      no      no
  channels: 49 (GR 11, BS 26, CS 12)
  channel scan: 2026-10-06T12:00:00+0900; the channels are unchanged
tuners: from the backend; Count: EpgTimerSrv.ini; ChSet4: without it, EDCB does not use the BonDriver
view: in the BonDrivers used for viewing (WebUI: 視聴に使用するBonDriver; - = no list)
```

`ChSet4` が `no` の BonDriver は EDCB から使われません（チューナーが 0 本の種別は、意図的に `ChSet4` を作成しないようにしています）。

---

## 5. WebUI での初期設定

起動後、ブラウザから **Legacy WebUI**（`http://<ホストのアドレス>:5510/legacy/`）または **EMWUI**（`http://<ホストのアドレス>:5510/E3/`）で日常の設定を行います。ini ファイルを直接編集することもできます（反映には `docker compose restart edcb` が必要です）。

安全のため、**Legacy WebUI からの設定変更はデフォルトで禁止**されています。設定を行うときだけ以下のコマンドで一時的に許可してください（コンテナの再起動は不要です）。

```sh
docker compose exec edcb edcbctl allow-setting on      # 許可する
docker compose exec edcb edcbctl allow-setting off     # 禁止に戻す
docker compose exec edcb edcbctl allow-setting status  # 現在の状態を確認
```

※ コンテナを再起動すると自動的に禁止に戻ります。設定を終えたら `off` で禁止に戻しておくと安心です。常時許可したい場合は `EDCB_LEGACY_ALLOW_SETTING=true` を指定してください。

**最初に設定しておくとよい項目**:
- **録画保存フォルダ**: Legacy WebUI の「設定メニュー → 基本設定 → 録画保存フォルダ」に、`compose.override.yml` でマウントしたパス（例: `/recorded`）を登録します（環境変数 `EDCB_REC_FOLDERS` でも指定できます）。

※ チューナー数、視聴用 BonDriver、ロゴ保存、リモート視聴用の送信先は初回起動時に自動設定済みです。  
※ EMWUI 側の設定ページは別管理（デフォルトは localhost のみ許可）となっており、`EDCB_EMWUI_ALLOW_SETTING_LIST` で許可元を追加できます。

---

## 6. 詳細リファレンス・応用ガイド

環境に合わせた詳細なカスタマイズは、以下のドキュメントを参照してください。

| やりたいこと | 参照先 |
|---|---|
| 環境変数の一覧・上書き用 ini・アクセス制御を確認したい | [docs/configuration.md](docs/configuration.md) |
| 外部の mirakc / Mirakurun を使う・複数接続先を追加したい | [docs/configuration.md（接続先の設定）](docs/configuration.md#接続先バックエンドの設定) |
| チャンネルの再スキャン・自前の ChSet4/ChSet5 を使いたい | [docs/configuration.md（チャンネル定義とスキャン）](docs/configuration.md#チャンネル定義とスキャン) |
| HTTPS を有効にして EMWUI でライブ視聴（TS-Live!）したい | [docs/guides.md（HTTPS の有効化）](docs/guides.md#https-の有効化) |
| ホスト側の pcscd を使いたい・Intel GPU でハードウェアエンコードしたい | [docs/guides.md](docs/guides.md) |
| 同じホストに複数構成を置きたい・KonomiTV 連携・btrfs 対策・動作確認 | [docs/guides.md](docs/guides.md) |
