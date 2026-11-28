# 結合テスト（Docker）

イメージを実際にビルドしてコンテナを起動し、起動時のプロビジョニング、権限切り替え、ヘルスチェック、ドキュメント手順などを検証する結合テストスイートです。各機能追加時に作成したテストを回帰テストとして繰り返し実行します。

## 実行方法

別 UID が所有する一時ファイルを後片付けで削除するため、root 権限で実行します。

```sh
sudo tests/integration/run.sh
```

各テストの結果は `RESULT <id>: PASS|FAIL|SKIP <詳細>`、全体の集計は末尾の `SUMMARY: pass=N fail=N skip=N` で出力されます。`FAIL` が 1 件以上ある場合の終了コードは `1`、すべて成功なら `0`、前提条件不足（非 root や必要コマンド不足など）で開始できない場合は `2` です。

出力は標準出力とログファイルの両方に保存されます。ログファイルの所有者は終了時に `sudo` 実行元ユーザー（`SUDO_UID:SUDO_GID`）へ戻されます（`sudo` なしの root 実行時はリポジトリディレクトリの所有者に合わせます）。

GitHub Actions など、事前にビルド済みのイメージを使う場合は次のように実行します。

```sh
sudo EDCBTEST_IMAGE=edcb:ci EDCBTEST_SKIP_BUILD=1 tests/integration/run.sh
```

## 環境変数（すべて省略可能）

| 変数名 | デフォルト値 | 内容 |
|---|---|---|
| `EDCBTEST_IMAGE` | `edcb:integration-test` | ビルドおよびテスト対象とする EDCB イメージのタグ |
| `EDCBTEST_SKIP_BUILD` | （なし） | `1` を指定するとビルドをスキップ（T0・T0b は SKIP）。対象イメージが無い場合は終了 |
| `EDCBTEST_PREFIX` | `edcbtest` | テスト用コンテナ・ネットワーク名のプレフィックス |
| `EDCBTEST_PORT_BASE` | `15510` | ホスト側のテスト用ポート基準値。この番号から 3 つ（`+0`〜`+2`）を `127.0.0.1` に公開 |
| `EDCBTEST_LOG` | `tests/integration/logs/run-<日時>.log` | ログの出力先ファイル |
| `EDCBTEST_MIRAKC_IMAGE` | `mirakc:integration-test` | mirakc テスト用イメージのタグ（`EDCBTEST_SKIP_BUILD=1` でも未存在時はビルド） |
| `EDCBTEST_QSVENCC_VERSION` | （GitHub の最新リリース） | T57 でインストールする QSVEncC のバージョン |
| `EDCBTEST_REAL_INI` | `edcb/ini`（`*.ini` が存在する場合） | T3・T46・T61 で利用する実データの ini ディレクトリ（一時ディレクトリへコピーして使用し、元ファイルは変更しない）。未存在時は T3 を SKIP、T46・T61 は合成データを使用 |

## ホスト上で操作するリソース

- このスクリプトが作成する `${EDCBTEST_PREFIX}-*` コンテナ（終了時に削除）
- テスト用ネットワーク `${EDCBTEST_PREFIX}-net`（終了時に削除）
- イメージタグ `$EDCBTEST_IMAGE`、ビルド失敗テスト用 `$EDCBTEST_IMAGE-shouldfail`、ハードウェアエンコード検証用 `$EDCBTEST_IMAGE-hwaccel` / `$EDCBTEST_IMAGE-hwaccel-qsvencc`、mirakc 用 `$EDCBTEST_MIRAKC_IMAGE`
- Compose テスト用プロジェクト `${EDCBTEST_PREFIX}-p6setup` / `${EDCBTEST_PREFIX}-p6migrate`（コンテナ・ネットワーク・ボリューム）、v1 再現用コンテナ `${EDCBTEST_PREFIX}-v1-edcb` / `${EDCBTEST_PREFIX}-v1-mirakc` およびボリューム `${EDCBTEST_PREFIX}-v1_mirakc_epg`（終了時に削除）
- `mktemp -d` で作成する一時ディレクトリ（終了時に削除）
- `127.0.0.1` のポート `EDCBTEST_PORT_BASE` から 3 ポート
- ログファイル

稼働中のコンテナや `edcb/ini/`、`mirakc/config.yml`、`compose.yml` には一切触れません。`docker system prune` のようにホスト全体へ影響するコマンドも使用しません。

`${EDCBTEST_PREFIX}-*` に該当するコンテナ・ネットワーク・ボリュームが既に残っている場合は、誤削除を防ぐため何も消さずに終了します（前回実行の残留物であれば手動削除するか、`EDCBTEST_PREFIX` を変更してください）。

ホストに `/dev/dri/renderD*` が存在しない環境では、T6 のうち render グループの検証のみスキップされます（`--group-add` の検証は実行します）。

## ファイル構成

- `run.sh` — エントリポイント。設定・前提チェック、後片付け、集計
- `lib.sh` — 共通ヘルパー関数（`result`、`section`、`run`、`wait_log`、`wait_health` など）
- `phase2.sh` — プロビジョニング基盤・実行ユーザー・WebUI・ヘルスチェック・同梱ソースのライセンス文の検証（T0〜T15）
- `phase3.sh` — 複数バックエンド・BonDriver パッチ・チューナー数設定の検証（T30〜T39）。テスト用イメージの python3 でモック Mirakurun（`edcb/tests/fake_mirakurun.py`）をテスト用ネットワークに起動し、ホスト名接続を検証する（到達不能テスト T35 には文書用 IP `192.0.2.1` を使用）。T37 は `EpgDataCap_Bon.ini` に `SaveDebugLog=1` を一時的に追加し、`EpgDataCap_Bon` のデバッグログがコンテナのログに出力されることを確認する
- `phase4.sh` — チャンネルスキャン・種別分割・`edcbctl` の検証（T40〜T49）。`phase3.sh` のネットワークと `fake` を使用する。モック Mirakurun は空パケットしか返さず本物の `EpgDataCap_Bon` ではサービスが見つからないため、スキャンはモックの `EpgDataCap_Bon`（`edcb/tests/fake_epgdatacap.py`、環境変数 `EDCB_PROVISION_EPGDATACAP` で差し替え）で行う。T47 のみ本物の `EpgDataCap_Bon` を実行し、全チャンネルを選局すること・何も見つからない場合にファイルを変更しないことを検証する。T46 は `EDCBTEST_REAL_INI` の `Setting/` に ChSet4 と ChSet5 があれば一時ディレクトリへコピーして使用する（無ければ合成データを使用）
- `phase5.sh` — mirakc コンテナと周辺機能の検証（T50〜T58）。mirakc イメージをビルドして `mirakc/config-sample.yml` で起動し、内蔵 `pcscd` の起動・停止切り替え（ダミーソケットのマウント、`DISABLE_PCSCD=1`）、`docker stop` の所要時間、`docker restart` 後の再起動を検証する（チューナー・カードリーダー不要）。T56 は mirakc を無効化した `compose.override.yml` で `docker compose config` を検証する。T57 は Intel ハードウェアエンコード用 Dockerfile をテスト用イメージの上にビルドする（amd64 のみ・GPU 不要。`EDCBTEST_QSVENCC_VERSION` が未指定なら GitHub API で QSVEncC の最新版を取得する。認証なしの API 呼び出しは GitHub Actions では 403 で拒否されることがあるため、`build.yml` ではトークン付きで取得した版を渡す）。T58 は `phase3.sh` のネットワークと `fake`、`phase4.sh` の `FAKESCAN` を使い、接続先を外したときの起動時警告と `edcbctl prune` を検証する
- `phase6.sh` — ドキュメント手順の通貫検証（T60・T61）。T60 は `Setup.md` の導入手順から、`docs/configuration.md`（初回自動設定・`provision --diff`）、`Readme.md`（`edcbctl status`）、`docs/guides.md`（HTTPS 有効化）までを Compose で順に実行する。T61 は `docs/migration-v1-to-v2.md` の v1→v2 移行手順を実行する。いずれも作業ツリーの追跡ファイルを一時ディレクトリへコピーして使うため、未コミットの変更も検証対象になる。イメージは Compose でビルドせず、T0 と T50 でビルドしたイメージを `compose.test.yml`（`.env` の `COMPOSE_FILE` で重ねる）で指定する。T61 は v1 と v2 の 2 コミットを持つ一時的な git リポジトリを作成して `git pull` の挙動（未追跡の `compose.yml` で停止すること）を検証し、v1 コンテナは `sleep` で代用する（`docker compose` または `git` が無ければ SKIP）
- `fixtures/` — テスト用フィクスチャ（`v1-compose-sample.yml` は v1.0.4 の `compose-sample.yml` で、T61 の v1 構成作成元）

## テストを追加する際のルール

- 新規ファイルは `phaseN.sh` として作成してください（`run.sh` が番号順に自動読み込みします）。
- モック Mirakurun が必要な場合は `phase3.sh` の `fake <コンテナ名> <ホスト名> <シナリオ>` を使用してください（シナリオは `edcb/tests/fake_mirakurun.py` の `SCENARIOS` に定義）。
- コンテナ名は `cname <番号>` で生成し、`run <名前> <ディレクトリ> [docker run オプション...]` で起動してください（自動後片付け対象になります）。`docker run` を直接呼ぶ場合は先に `track <名前>` を呼び出してください。
- テストデータは `$TMP` 配下に作成し、ポートは `$PORT_HTTP` などの変数を使ってください（ハードコード禁止）。
- 結果は `result <id> "PASS ..."` / `"FAIL ..."` / `"SKIP 理由"` で出力してください。ホスト環境に無い機能に依存するテストは `FAIL` ではなく `SKIP` にしてください。
