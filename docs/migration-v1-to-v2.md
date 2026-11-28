# v1 から v2 への移行手順

v1（`compose-sample.yml` をコピーして自作の `compose.yml` を運用していたバージョン）から、v2 へ移行するための手順です。

**既存の EDCB 設定（`edcb/ini/`）とチャンネル定義はそのまま引き継げます。** 録画予約や WebUI で行った設定も失われません。v2 の初回起動では、不足していた推奨設定だけが自動で追加されます（[初回起動時に追加される設定](#初回起動時に追加される設定)）。

> [!WARNING]
> 移行作業の途中（手順 6 のコンテナ停止〜手順 8 の起動完了まで）は録画が停止します。必ず予約の無い時間帯に実施してください。

---

## v2 での主な変更点

- **`compose.yml` のリポジトリ管理化**: 共通定義を `compose.yml` で管理し、環境固有の設定は `compose.override.yml` と `edcb.env` に分離しました。手元に自作の `compose.yml` がある状態で `git pull` すると以下のエラーで停止するため、**削除せず手順どおりに退避してください**。

  ```text
  error: The following untracked working tree files would be overwritten by merge:
          compose.yml
  ```

- **コンテナ名・ボリューム名の非固定化**: コンテナ名は `edcb` から `<プロジェクト名>-edcb-1`（プロジェクト名は既定でディレクトリ名）に変わります。mirakc の EPG キャッシュも新しいボリュームへ再作成されます。
- **実行ユーザーの指定方法変更**: EDCB は root ではなく、環境変数 `PUID` / `PGID`（既定 `1000` / `1000`）で実行します。Compose の `user:` 指定は廃止されました。
- **EDCB の上流変更**: 取得元を tkntrec 版から xtne6f 版へ変更しました。tkntrec 版の EpgTimerNW との互換性維持のため、自動で `CompatFlags=4095` を書き込みます。
- **起動時プロビジョニングの導入**: チューナー数、チャンネル定義、アクセス制御などの初期設定を自動で整えます。既存のキーは上書きしません。

---

## v1 → v2 設定対応表

| v1 の設定 | v2 での書き方・扱い |
|---|---|
| `compose.yml`（自作） | `compose.yml`（リポジトリ管理・編集禁止）＋ `compose.override.yml`（環境差分のみ） |
| `container_name: edcb` / `mirakc` | 書かない（`<プロジェクト名>-edcb-1` 等になる）。操作は `docker compose exec edcb ...` |
| ボリューム `mirakc_epg` | `<プロジェクト名>_mirakc-epg`（自動作成） |
| `user: 1000:1000` | `PUID=1000` / `PGID=1000`（`edcb.env` または `environment`。未指定時は `1000` / `1000`） |
| `group_add` | そのまま利用可能（`/dev/dri` 用の `video` 等は自動引き継ぎのため不要） |
| `environment: UMASK=002` | そのまま利用可能 |
| `environment: MIRAKC_ADDRESS` / `MIRAKC_PORT` | `EDCB_BACKEND_DEFAULT_URL=http://<アドレス>:<ポート>`（v1 の変数も互換維持。同梱 mirakc なら指定不要） |
| `environment: TZ=Asia/Tokyo` | 既定値のため指定不要（変更時のみ `TZ` を指定） |
| mirakc の `devices: /dev/bus:/dev/bus` | **`/dev/bus/usb:/dev/bus/usb` を `compose.override.yml` に記載**（`compose.yml` には含まれないため、書き忘れるとスクランブル解除できません） |
| ビルド引数 `EDCB_CHECKOUT` | `EDCB_REF`（タグ）と `EDCB_COMMIT`（コミット）。通常は指定不要 |
| ビルド引数 `BON_DRIVER_CHECKOUT`、`EMWUI_CHECKOUT` | `BON_DRIVER_COMMIT`、`EMWUI_COMMIT`。通常は指定不要 |
| ビルド引数 `EDCB_PREALLOC_DEFAULT` | そのまま利用可能 |
| `chlegacyset.sh true` / `false` | `docker compose exec edcb edcbctl allow-setting on` / `off`（常時許可は `EDCB_LEGACY_ALLOW_SETTING=true`） |
| tkntrec 版 EDCB | xtne6f 版 EDCB。`CompatFlags=4095`（`EDCB_COMPAT_FLAGS` で変更可能） |
| ポート `4510:4510`、`5510:5510` | `compose.yml` で公開済み。ホスト側番号を変える場合は `.env` の `EDCB_HOST_TCP_PORT` / `EDCB_HOST_HTTP_PORT` |
| EMWUI の `/EMWUI/` | `/E3/`（上流で変更） |

---

## 移行手順

コマンドはすべてこのリポジトリのディレクトリ直下で実行します。`edcb/ini` が root 所有になっていることが多いため、ファイル操作には適宜 `sudo` を付けてください（Docker コマンドに root 権限が必要な環境でも同様に `sudo` を付けてください）。

### 1. 現在の状態を控える

```sh
git rev-parse HEAD > v1-commit.txt     # ロールバック用に現在のコミットを保存
docker compose config > v1-config.txt  # 現在の構成を保存（書き写し用）
ls -ln edcb/ini                        # 所有者の UID / GID を確認
```

`ls -ln edcb/ini` の出力で所有者を確認します。

- `0 0`（root）: v1 で `user:` を指定していなかった状態です。手順 7 で所有者を変更します。
- `1000 1000` など: v1 で `user:` を指定していた状態です。その UID / GID を手順 4 の `PUID` / `PGID` に設定してください。

### 2. ファイルとイメージをバックアップする

```sh
mv compose.yml compose.yml.v1
sudo cp -a edcb/ini edcb/ini.v1-backup
```

`edcb/ini.v1-backup` は元に戻す際のバックアップです（録画ファイルは含まれません）。  
ロールバックに備え、現在使っている v1 の Docker イメージにも別名タグを付けておきます。

```sh
docker compose -f compose.yml.v1 images   # IMAGE 列の名前を確認（例: docker-mirakc-edcb-edcb）
docker tag docker-mirakc-edcb-edcb edcb:v1-backup
docker tag docker-mirakc-edcb-mirakc mirakc:v1-backup
```

### 3. リポジトリを v2 へ更新する

```sh
git status            # ローカル変更が無いか確認
git pull
git checkout v2.0.0   # 利用するリリースタグを指定
```

`git status` に自分で編集したファイル（`edcb/Dockerfile` のハードウェアエンコード設定など）が表示された場合は、`git stash` で退避してから `git pull` を実行してください。v2 では Dockerfile を直接編集せずに拡張できます（[ハードウェアエンコード（Intel）](guides.md#ハードウェアエンコードintel)）。

### 4. `compose.override.yml` と `edcb.env` を作成する

```sh
cp compose.override-sample.yml compose.override.yml
cp edcb.env-sample edcb.env
```

`compose.yml.v1` を参照しながら、[v1 → v2 設定対応表](#v1--v2-設定対応表) に沿って環境固有の差分だけを書き写します。

```yaml
# compose.override.yml の記入例
services:
  mirakc:
    devices:
      - /dev/bus/usb:/dev/bus/usb   # カードリーダー（v1 の /dev/bus の代わり）
      - /dev/px4video0              # v1 で指定していたチューナー
      - /dev/px4video1
  edcb:
    volumes:
      - /mnt/recorded:/recorded     # v1 で指定していた録画保存先
```

```sh
# edcb.env の記入例（v1 の user: や environment から移行）
PUID=1000
PGID=1000
```

- `container_name`、ボリュームの `name: mirakc_epg`、`user:` は書き写さないでください。
- ホスト側の `pcscd` を共有する構成にする場合は [pcscd の構成選択](guides.md#pcscd-の構成選択) を参照してください。

記述できたら設定を検証し、`v1-config.txt` と比較してチューナー・録画先・ポートが一致していることを確認します。

```sh
docker compose config
```

### 5. v2 イメージをビルドする

```sh
docker compose build
```

ビルド中も v1 コンテナはそのまま稼働し続けます。

### 6. v1 コンテナを停止・削除する

WebUI で録画中でないことを確認してから、v1 コンテナを停止・削除します。

```sh
docker compose -f compose.yml.v1 down
```

> [!IMPORTANT]
> **v2 を起動する前に必ず実行してください。** v1 コンテナ（`edcb`、`mirakc`）は名前が異なるため v2 起動時に自動削除されず、残ったままだとポートやチューナーが競合します。

### 7. 所有者を合わせる（v1 を root で動かしていた場合）

手順 1 で `edcb/ini` の所有者が root だった場合は、`PUID` / `PGID` で指定したユーザーへ所有権を変更します。

```sh
sudo chown -R 1000:1000 edcb/ini
sudo chown -R 1000:1000 /mnt/recorded   # 録画保存先（compose.override.yml の volumes）
```

録画保存先を他ソフトと共有しており所有者を変えたくない場合は、グループ書き込み権限を付与し、そのグループを `PGID` または `group_add` で指定してください。

### 8. v2 コンテナを起動する

```sh
docker compose up -d
docker compose logs edcb | grep -E 'provision|entrypoint'
```

ログで以下の点を確認してください。

- `WARNING: not writable by PUID=...` が出ていないこと（出た場合は手順 7 を確認）。
- `provision:` の行で意図しない変更が行われていないこと（[初回起動時に追加される設定](#初回起動時に追加される設定)）。
- `docker compose logs mirakc` にカードリーダー（`/dev/bus/usb`）に関する警告が出ていないこと。

### 9. 動作を確認する

- ブラウザで `http://<ホストのアドレス>:5510/E3/` と `/legacy/` が開けること。
- 番組表と録画予約がそのまま残っていること。
- `docker compose exec edcb edcbctl backends` でチューナー数とチャンネル定義の状態を確認すること。
- `docker compose exec edcb edcbctl status` で予約が表示されること。

### 10. バックアップ・不要ファイルを片付ける

問題なく動作することを確認できたら、移行時に作成した一時ファイルや旧ボリュームを片付けます。

```sh
docker volume rm mirakc_epg                 # v1 で使っていた mirakc の EPG キャッシュ
docker image rm edcb:v1-backup mirakc:v1-backup
rm compose.yml.v1 v1-config.txt v1-commit.txt
sudo rm -rf edcb/ini.v1-backup
```

`edcb/ini/` に残っている次のファイルは v2 では不要なため、削除して構いません。

- `HttpPublic/EMWUI/`: 上流で削除された旧 EMWUI（v2 では `HttpPublic/E3/` を使用）
- `*.fifo`: 起動のたびに自動削除されます

---

## 初回起動時に追加される設定

環境変数や上書き用 ini で明示的に指定しない限り、既存の ini キーは変更されず、**未定義のキーのみ**が追加されます（ただし、Legacy WebUI からの設定変更許可は既定で禁止に戻ります）。

- `EpgTimerSrv.ini [SET]`: `HttpNumThreads=50`、`EnableTCPSrv=1`、`TCPAccessControlList`（localhost とプライベートアドレス帯）、`CompatFlags=4095`（`HttpAccessControlList` も未設定なら同範囲で追加）
- `EpgDataCap_Bon.ini [SET_TCP]`: リモート視聴用の送信先（SrvPipe）
- `EpgTimerSrv.ini [TVTEST]`: 視聴用 BonDriver 一覧が未設定の場合、チューナーのある BonDriver を登録
- `[BonDriver_LinuxMirakc*.so]`: セクションが無い種別のみチューナー数を追加

注意点:
- **`EnableTCPSrv` が未設定だった場合、TCP サーバ（4510）が有効になります**（許可範囲は localhost とプライベートアドレス帯のみ）。不要な場合は `EDCB_TCP_ENABLE=false` を指定してください。
- **Legacy WebUI からの設定変更は禁止に戻ります**（v1 で `chlegacyset.sh true` にしていた場合も同様）。必要なときは `edcbctl allow-setting on` で切り替えてください。
- `edcb/ini/HttpPublic/` は v2 イメージに合わせて同期されます。差分のあるファイルおよび変更前の ini ファイルは、`edcb/ini/.provision/backup/` に自動バックアップされます。

### チャンネル定義の扱い

v1 で作成済みのチャンネル定義（`Setting/ChSet5.txt`、`Setting/*.ChSet4.txt`）はそのまま引き継がれます。`ChSet5.txt` が存在するため、初回自動スキャンは実行されません。

また、v1 のチャンネル定義は「利用者が配置したファイル」として扱われ、上書きや地上波用 / 衛星用への自動分割は行われません。v2 の自動管理（自動分割）へ切り替えたい場合は、`--force` を付けて再スキャンしてください（元のファイルはバックアップされます）。

```sh
docker compose exec edcb edcbctl chscan DEFAULT --force
docker compose restart edcb   # 録画中でないことを確認してから
```

`ChSet5.txt` で変更した EPG 取得対象・検索対象の設定は引き継がれます。

---

## コンテナ名でスクリプト等を運用していた場合

`docker exec edcb ...` のように固定コンテナ名を指定していたスクリプトや cron は、コンテナ名が変わるためそのままでは動作しません。サービス名を使う形へ書き換えてください。

```sh
# v1
docker exec edcb EpgDataCap_Bon -h
# v2（リポジトリのディレクトリ内で実行する場合）
docker compose exec edcb EpgDataCap_Bon -h
# v2（別のディレクトリから実行する場合）
docker compose --project-directory /path/to/docker-mirakc-edcb exec edcb EpgDataCap_Bon -h
```

別コンテナからホスト名 `edcb` / `mirakc` で接続していた場合、同一 Compose プロジェクト内であればサービス名でそのまま名前解決できます。別プロジェクトのコンテナから接続していた場合は、ホストのアドレスと公開ポート経由に変更してください。

---

## v1 へロールバックする（元に戻す）

移行後に問題が発生した場合は、以下の手順で v1 の状態へ戻せます。  
**※ 移行後に追加・変更した予約や設定は失われます。**

```sh
docker compose down
mv compose.override.yml compose.override.yml.v2   # v1 の compose.yml に影響しないよう退避
mv edcb.env edcb.env.v2
git checkout "$(cat v1-commit.txt)"
mv compose.yml.v1 compose.yml
sudo mv edcb/ini edcb/ini.v2
sudo cp -a edcb/ini.v1-backup edcb/ini
docker tag edcb:v1-backup docker-mirakc-edcb-edcb       # 手順 2 で控えたイメージ名
docker tag mirakc:v1-backup docker-mirakc-edcb-mirakc
docker compose up -d --no-build
```

手順 7 で録画保存先の所有者を変更した場合は、必要に応じて元に戻してください。v1 の最終リリースタグは `v1.0.4` です。
