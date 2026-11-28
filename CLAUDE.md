# docker-mirakc-edcb

Linux 版 EDCB（EpgTimerSrv / EpgDataCap_Bon）を `BonDriver_LinuxMirakc` 経由で mirakc / Mirakurun へ接続する Docker Compose 構成です。

## リポジトリ構成

- `compose.yml` — 全員共通の定義。環境固有の設定は `compose.override.yml`、`edcb.env`、`.env`（いずれも git 管理外）に記載
- `edcb/Dockerfile` — 上流バージョンは `ARG` のデフォルト値が唯一の定義場所。独自パッチは `edcb/patches/{edcb,bondriver}/`
- `edcb/rootfs/` — entrypoint、起動時プロビジョニング処理（`usr/local/lib/edcb-provision/`、Python 標準ライブラリのみ）、`edcbctl`
- `edcb/tests/` — pytest による単体テストとモック（Mirakurun / EpgDataCap_Bon）
- `edcb/hwaccel/intel/` — Intel GPU ハードウェアエンコード用の拡張 Dockerfile サンプル
- `mirakc/` — mirakc イメージ（バージョンとダイジェストで固定）と pcscd を切り替える entrypoint
- 利用者向けドキュメント: `Readme.md`、`Setup.md`、`docs/configuration.md`、`docs/guides.md`、`docs/migration-v1-to-v2.md`
- 開発・保守向けメモ: `docs/upstream-notes.md`（外部ソフトウェアの仕様・制約と設計背景。挙動を変更する前に確認すること）

## 絶対に守ること

- **`edcb/ini/`、`mirakc/config.yml`、`compose.override.yml`、`edcb.env`、`.env` は利用者の実データです。読み取りは構いませんが、書き換え・削除・移動は行わないでください。** テストは必ず一時ディレクトリで実施すること。
- **稼働中のコンテナを停止しないでください。** リポジトリ直下で `docker compose up/down/restart` をそのまま実行しないこと（録画が中断します）。検証は別ディレクトリ・別プロジェクト名（`-p edcbtest` 等）・別ポートで行うこと。
- 上記 2 点はデフォルトの制約です。ユーザーから「壊してよい」「止めてよい」と明示的に許可されている場合のみ、その範囲で実データや直下の構成を使用して構いません。その場合も、Docker コマンドはこのリポジトリが作成したリソースのみを対象とし、ホスト全体に影響するコマンド（`docker system prune` 等）は使用しないでください。
- **実行していない検証を「通った」と報告しないでください。** Docker を実行できない環境では、実行すべきコマンドをまとめてユーザーへ依頼し、出力を確認してから結果を記載すること。
- **push、PR 作成、タグ作成、GHCR への公開、GitHub 上のリポジトリ作成は、ユーザーの明示的な指示があるときだけ行ってください。**

## 検証

- コミット前に `scripts/check.sh` を通すこと（Docker デーモン不要: pytest、shellcheck、actionlint、compose、ドキュメントリンク検査、環境固有情報の混入チェック）。
- Docker が必要な検証は `tests/integration/run.sh`（root で実行。詳細は `tests/integration/README.md`）。新しい結合テストは一時スクリプトに置かずここへ追加すること。entrypoint・プロビジョニング・Dockerfile・compose・ドキュメント手順を変更したら全項目を実行すること。
- コミット対象ファイルに環境固有の情報（ホームディレクトリパス、ホスト名、プロジェクト名、LAN の実アドレスなど）を書かないこと。`scripts/git-hooks/` のフックで検知できる（`git config core.hooksPath scripts/git-hooks`）。
- ドキュメントに記載する環境変数・コマンド・ファイル名・出力例は、実装と突き合わせて一致を確認すること。

## 慣例

- ドキュメント（`Readme.md`、`Setup.md`、`docs/`）および利用者が触れる設定ファイル・サンプル（`compose.yml`、`compose.override-sample.yml`、`edcb.env-sample`、`mirakc/config-sample.yml`）のコメントは日本語。Dockerfile やスクリプト・Python コード内のコメントは英語。
- コミットメッセージは英語で `feat:` / `fix:` / `docs:` / `ci:` / `refactor:` / `test:` のプレフィックスを付ける。
- 上流ソースコードを調査する場合は、リポジトリ外の一時ディレクトリへ clone する。
