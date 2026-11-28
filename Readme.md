# docker-mirakc-edcb

Linux 版 EDCB（EpgTimerSrv / EpgDataCap_Bon）を、`BonDriver_LinuxMirakc` 経由で mirakc / Mirakurun に接続して運用するための Docker Compose 構成です。

- [xtne6f 版 EDCB](https://github.com/xtne6f/EDCB)
- [EDCB_Material_WebUI](https://github.com/EMWUI/EDCB_Material_WebUI)（EMWUI）
- [BonDriver_LinuxMirakc](https://github.com/matching/BonDriver_LinuxMirakc)
- [mirakc](https://github.com/mirakc/mirakc)

> [!IMPORTANT]
> **v1（2025 年までのバージョン）からアップデートする方へ**  
> v2 から `compose.yml` をこのリポジトリで管理するようになりました。手元に自作の `compose.yml` がある状態で `git pull` を実行すると、  
> `untracked working tree files would be overwritten by merge: compose.yml` で停止します。  
> **`git pull` を実行する前に、[v1 から v2 への移行手順](docs/migration-v1-to-v2.md) を必ずご確認ください。**

## 主な特徴

- **起動時の自動プロビジョニング**: チューナー数の反映、初回のチャンネル自動スキャンと地上波用 / 衛星用への分割、WebUI のアクセス制御、EMWUI 視聴用の初期設定などをコンテナ起動時に自動で整えます。WebUI から変更した設定は、環境変数や上書き用 ini で明示しない限り維持されます。
- **複数バックエンドに対応**: 同梱の mirakc だけでなく、コンテナ外や別ホストにある複数の mirakc / Mirakurun へ同時に接続できます。
- **ビルドの再現性**: EDCB・EMWUI・BonDriver・mirakc などの上流バージョンをコミットやダイジェストで固定し、独自パッチを含めたビルドを CI で継続的に検証しています。
- **安全なメンテナンス**: 録画中の再起動・更新による録画中断を防ぐための確認コマンド（`edcbctl status`）を備えています。

## コンテナ構成

| サービス | 内容 |
|---|---|
| `edcb` | EDCB（EpgTimerSrv / EpgDataCap_Bon）、EMWUI および Legacy WebUI、BonDriver_LinuxMirakc、起動時プロビジョニング機能、`edcbctl` |
| `mirakc` | mirakc、スクランブル解除用の `libaribb25`、内蔵 `pcscd`（外部の mirakc / Mirakurun のみを使う場合は無効化可能） |

### 同梱しないもの

- **リバースプロキシ**: HTTPS は EDCB 自身の機能を利用します。証明書を配置するだけで有効化できます。
- **KonomiTV などの外部視聴アプリ**: 接続設定の例は [環境別・応用ガイド（KonomiTV との連携）](docs/guides.md#konomitv-との連携) に記載しています（動作は保証しません）。
- **ハードウェアエンコード用ドライバ**: 配布・標準イメージには含めず、Intel GPU 向けの拡張用サンプル（`edcb/hwaccel/intel/`）を用意しています。

### 対応する接続先（バックエンド）

- **mirakc**: 対応（同梱コンテナ・外部ホストの両方）
- **Mirakurun**: 対応（この構成が利用する `/api/channels` と `/api/tuners` の API 仕様が mirakc と互換であることを Mirakurun のソースコード上で確認しています。ただし、Mirakurun 実機での動作検証は行っていません）

## 動作要件

- **Docker Engine** および **Docker Compose 2.24.4 以降**（`compose.yml` で `required: false`、サンプルで `!override` を使用するため。`docker compose version` で確認できます）
- **amd64 または arm64** のホスト（Intel ハードウェアエンコードのサンプルは amd64 のみ）
- 同梱の mirakc を利用する場合: チューナー、B-CAS カードリーダー、`mirakc/config.yml`

## ドキュメント

- **[Setup.md](Setup.md)** — はじめてのセットアップ手順（最短構成から起動確認まで）
- **[docs/configuration.md](docs/configuration.md)** — 環境変数一覧、上書き用 ini、複数接続先、チャンネルスキャンなどの設定・運用リファレンス
- **[docs/guides.md](docs/guides.md)** — HTTPS、pcscd、Intel ハードウェアエンコード、複数構成、KonomiTV、btrfs 対策などの応用ガイド
- **[docs/migration-v1-to-v2.md](docs/migration-v1-to-v2.md)** — v1 から v2 への移行手順

## EDCB へのアクセス

デフォルトのポート設定では、以下の URL / ポートからアクセスできます。

- **EMWUI（録画予約・管理・視聴など）**:  
  `http://<ホストのアドレス>:5510/E3/`  
  ※ EMWUI 3 のパスです。旧 `/EMWUI/` は上流で削除されました。  
  ※ ライブ視聴（TS-Live!）や PWA を利用するには HTTPS が必要です（[HTTPS の有効化](docs/guides.md#https-の有効化)）。
- **Legacy WebUI（EDCB の詳細設定・管理）**:  
  `http://<ホストのアドレス>:5510/legacy/`
- **EpgTimerNW（Windows クライアント）**:  
  TCP ポート `4510` に接続します（tkntrec 版との互換性のため、初回起動時に `CompatFlags=4095` を設定します）。

## 管理コマンド（`edcbctl`）

コンテナ内の管理コマンドは `docker compose exec edcb edcbctl <サブコマンド>` で実行します。

| サブコマンド | 内容 |
|---|---|
| `status` | 録画中かどうか、実行中の録画、次の予約を表示します。再起動や更新前の確認に使用します |
| `backends` | 接続先ごとの疎通状態、チューナー数、チャンネル定義の状態を表示します |
| `chscan <名前>…` / `chscan --all [--rebuild]` | チャンネルを手動で再スキャンします（[チャンネル定義とスキャン](docs/configuration.md#チャンネル定義とスキャン)） |
| `prune [--diff]` | 削除した接続先などの不要な設定・ファイルを片付けます（[接続先を削除したときの片付け](docs/configuration.md#接続先を削除したときの片付け)） |
| `allow-setting on\|off\|status` | Legacy WebUI からの設定変更の許可を、コンテナを再起動せずに切り替えます |
| `provision --diff` | 起動時のプロビジョニングによる変更内容を、実際に書き換えずにプレビューします |

## 更新手順

更新時はコンテナが再作成されるため、**録画中に実行すると録画が中断されます**。事前に録画中でないこと・直近の予約が無いことを確認してください。

```sh
docker compose exec edcb edcbctl status
```

```text
recording: no
next reservation: 2026-10-07 21:00 (in 5h 12m) 番組名 (放送局)
reservations: 12 enabled, 0 disabled
```

このリポジトリではリリースごとにタグ（`v2.0.0` など）を付与します。**安定した運用のため、タグを指定して更新することを推奨します。**

```sh
git fetch --tags
git checkout v2.0.1          # 更新先のタグを指定
docker compose build
docker compose up -d
```

- `main` ブランチを直接追従する（`git pull`）こともできますが、リリース前の変更が含まれる場合があります。
- **Watchtower などの自動更新ツールは使用しないでください。** 録画中でもコンテナを再作成してしまい、録画が失敗する原因になります。
- `docker compose up -d` で再作成されるのは定義やイメージに変更があったコンテナのみです。コンテナ停止中の予約は録画されません。
- 停止シグナルを受けた EDCB は、録画中のファイルを安全に閉じてから終了します（最大 2 分間待機します）。

更新後は `docker compose logs edcb` を確認し、起動時の警告（`WARNING`）が出ていないかチェックしてください。

## 上流バージョンと独自パッチ

上流ソフトウェアのバージョンは、`edcb/Dockerfile` と `mirakc/Dockerfile` の `ARG` デフォルト値で固定しています（タグとコミット、mirakc はバージョンとダイジェスト）。CI が週 1 回上流の更新をチェックし、パッチ込みでビルドが通る場合に更新 PR を自動作成します。

| 対象 | 固定方法 |
|---|---|
| EDCB（`xtne6f/EDCB`） | `EDCB_REF`（`work-plus-s-*` タグ）と `EDCB_COMMIT`。ビルド時にタグとコミットの一致を検証します |
| BonDriver_LinuxMirakc | `BON_DRIVER_COMMIT` |
| EMWUI | `EMWUI_COMMIT` |
| Lua / lua-zlib | `LUA_COMMIT`、`LUA_ZLIB_COMMIT` |
| mirakc | `MIRAKC_VERSION` と `MIRAKC_DIGEST`（`mirakc/mirakc:<バージョン>-debian`） |
| libaribb25 | `LIBARIBB25_COMMIT` |

別バージョンでビルドしたい場合は、`compose.override.yml` の `build: args:` でこれらの引数を上書きしてください（パッチ適用に失敗した場合はビルドが中断されます）。

### EDCB への独自パッチ（`edcb/patches/edcb/`）

- `0001-write-default-prealloc-option.patch`  
  録画開始時の領域事前確保（`fallocate`）を設定で制御できるようにします。このイメージでは btrfs 上で事前確保を無効化するのがデフォルトです。
- `0002-free-folder-min-mb-option.patch`  
  別の録画フォルダへ切り替える空き容量のしきい値（上流では 200MB 固定）を設定可能にします。

詳細な設定方法は [録画保存先が btrfs の場合](docs/guides.md#録画保存先が-btrfs-の場合) を参照してください。

### BonDriver_LinuxMirakc への独自パッチ（`edcb/patches/bondriver/`）

- `0001-Resolve-SERVER_HOST-on-every-connect.patch`  
  接続先にホスト名を指定可能にし、接続のたびに名前解決を行います。接続先コンテナの IP アドレスが変わってもそのまま再接続できます。あわせて、上流で追加された Host ヘッダーのポート番号が負の値になる不具合と、長いホスト名が切り詰められる問題を修正します。
- `0002-Bound-the-copies-into-the-response-buffers.patch`  
  API 応答を固定長バッファへ境界チェックなしでコピーしていた不具合を修正します（チャンネル数が多い構成での破損を防止）。
- `0003-Reconnect-when-the-stream-is-closed-while-receiving.patch`  
  受信中にストリーム接続が切断された際、同じチャンネルへ自動で再接続します。EDCB 本体は受信途絶時に再選局しないため、このパッチにより mirakc 再起動時などの録画欠損を防ぎます。

## 開発者向け

- **検証ツール**: `scripts/check.sh`（Docker デーモン不要の静的・単体チェック）および `tests/integration/run.sh`（Docker を用いた結合テスト。詳細は [tests/integration/README.md](tests/integration/README.md)）
- **外部ソフトウェアの仕様と設計メモ**: [docs/upstream-notes.md](docs/upstream-notes.md)
