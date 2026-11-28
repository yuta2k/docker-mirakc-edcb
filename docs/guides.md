# 環境別・応用ガイド

HTTPS の有効化、pcscd の共有、Intel GPU ハードウェアエンコード、複数インスタンス構成、KonomiTV 連携、btrfs 環境での運用、トラブルシューティングをまとめています。

## 目次

- [HTTPS の有効化](#https-の有効化)
- [pcscd の構成選択](#pcscd-の構成選択)
- [ハードウェアエンコード（Intel）](#ハードウェアエンコードintel)
- [同じホストで複数の構成を動かす](#同じホストで複数の構成を動かす)
- [KonomiTV との連携](#konomitv-との連携)
- [録画保存先が btrfs の場合](#録画保存先が-btrfs-の場合)
- [EPG 取得と動作確認](#epg-取得と動作確認)

---

## HTTPS の有効化

EMWUI のライブ視聴（TS-Live!）や PWA は、ブラウザのセキュリティ制約により HTTPS 接続が必須です（localhost を除く）。EDCB は証明書ファイルを配置するだけで HTTPS に対応します。

1. **証明書と秘密鍵を 1 つのファイルに結合し、`edcb/ini/ssl_cert.pem` に配置する**（EDCB の実行ユーザー `PUID` / `PGID` から読み取れる権限にしてください）。

   ```sh
   # 自己署名証明書の作成例（subjectAltName はアクセスするアドレスに合わせてください）
   openssl req -new -newkey rsa:2048 -nodes -x509 -days 3650 -sha256 \
     -subj /CN=edcb -addext "subjectAltName = IP:192.168.0.10" \
     -keyout key.pem -out cert.pem
   cat cert.pem key.pem > edcb/ini/ssl_cert.pem && rm key.pem cert.pem
   ```

2. **`compose.override.yml` で HTTPS（5511）と EMWUI 通知用ポート（5520 / 5521）を公開する**。

   ```yaml
   services:
     edcb:
       ports:
         - 5520:5520
         - 5511:5511
         - 5521:5521
   ```

   ※ インターネットに直接接続されているホストでは、`- 192.168.0.10:5511:5511` のように LAN 側の IP アドレスを付けて公開範囲を限定してください（Docker が公開したポートはホストのファイアウォール設定をバイパスします）。  
   ※ EMWUI は通知（SSE）に「ブラウザで開いたポート番号 + 10」を使用します。ホスト側のポート番号を変える場合も 10 違いにしてください（例: `15511:5511` と `15521:5521`）。

3. **`docker compose up -d` でコンテナを再作成する**。
4. ブラウザで `https://<ホストのアドレス>:5511/E3/` を開く。

- `EpgTimerSrv.ini` に `HttpPort` が未設定の場合、`ssl_cert.pem` が存在すれば自動で `5510,5520,5511s,5521s` が書き込まれます。
- v1 からの移行などで既に `HttpPort` が書かれている場合は、`EDCB_HTTP_PORT=5510,5520,5511s,5521s` を指定するか、`HttpPort` を直接編集してください。

> [!CAUTION]
> **`HttpPort` に `s` 付きのポート（例: `5511s`）が指定されているにもかかわらず `ssl_cert.pem` が存在しない場合、EDCB は HTTP ポートも含めて一切待ち受けず、WebUI に接続できなくなります**（ヘルスチェックも `unhealthy` になります）。証明書を削除する際は、`HttpPort` から `s` 付きのポートも必ず取り除いてください。

---

## pcscd の構成選択

B-CAS カードリーダーは `mirakc` コンテナから `pcscd` 経由で利用します。環境に応じて次の 2 通りから選択できます。

| 構成 | 設定方法 | 向いているケース |
|---|---|---|
| **コンテナ内蔵の pcscd（デフォルト）** | `mirakc` の `devices` に `/dev/bus/usb:/dev/bus/usb` を指定し、ホスト側の `pcscd` は停止する | ホスト上で他にカードリーダーを使わない場合 |
| **ホスト側の pcscd を共有** | `mirakc` の `volumes` に `/run/pcscd/pcscd.comm` をマウント（[compose.override-sample.yml](../compose.override-sample.yml) 参照）。USB デバイスは渡さない | ホスト上の他ソフトウェアとカードリーダーを共有したい場合 |

- `/run/pcscd/pcscd.comm` がマウントされている場合、コンテナ内蔵の `pcscd` は自動的に起動しません。環境変数 `DISABLE_PCSCD=1` でも明示的に無効化できます。
- どちらの `pcscd` が使われているかとコンテナ内の `pcsc-lite` バージョンは `docker compose logs mirakc` に出力されます。内蔵 `pcscd` を使用する構成で USB が渡されていない場合は警告が出ます。
- ホストの `pcscd` を共有する場合、ホストとコンテナで `pcsc-lite` のバージョンが離れていると通信できない場合があります。ホスト側が 2.4.1 以降であれば古いクライアントとの後方互換があります（ホスト 2.5.1 とコンテナ 2.3.3 の組み合わせで動作確認済み）。

---

## ハードウェアエンコード（Intel）

EMWUI での視聴トランスコードに Intel GPU を使用する場合は、拡張用サンプル `edcb/hwaccel/intel/Dockerfile` からイメージをビルドします（**amd64 のみ対応**）。標準イメージには GPU ドライバを同梱していません。

まずベースとなる EDCB イメージをローカルでビルドし、`BASE_IMAGE` 引数で指定します。

```sh
docker build -t edcb-base:local edcb/
```

```yaml
# compose.override.yml
services:
  edcb:
    build:
      context: edcb/hwaccel/intel
      args:
        - BASE_IMAGE=edcb-base:local
        # QSVEncC も同梱する場合はバージョンを指定（https://github.com/rigaya/QSVEnc/releases）
        # - QSVENCC_VERSION=8.32
    devices:
      - /dev/dri
```

```sh
docker compose build edcb
docker compose up -d
docker compose exec edcb vainfo   # ドライバが読み込まれ、Enc 項目が表示されれば利用可能
```

- EDCB を更新する際は、先に `edcb-base:local` を再ビルドしてから `docker compose build edcb` を実行してください。
- `/dev/dri/renderD*` の所有グループは起動時に自動で引き継がれるため、`group_add` の指定は不要です。
- 利用可能になる EMWUI の視聴プリセット（`Setting/XCODE_OPTIONS.lua`）:
  - `720p/h264/ffmpeg-qsv`: QSV によるエンコード（Gen12 GPU（Tiger Lake）以降の GPU が必要）
  - `QSVENCC_VERSION` を指定した場合: `720p/h264/QSVEncC` および `720p/hevc/QSVEncC`（Gen11 以前の GPU では `--backend vaapi` の追加が必要）
  - Gen11 以前の GPU では QSV が使えず VA-API のみとなります。`ffmpeg` の `h264_vaapi` 用プリセットは既定に含まれないため、`Setting/XCODE_OPTIONS.lua` に追記してください。

---

## 同じホストで複数の構成を動かす

本番環境と検証環境など、同一ホスト上でこの構成を 2 つ以上並べて動かす際の注意点です。

- **プロジェクト名を変える**: フォルダ名が同じだと Compose のプロジェクト名が衝突し、片方での `up` / `down` がもう片方のコンテナへ影響します。片方の `.env` に `COMPOSE_PROJECT_NAME=<別の名前>` を指定してください（`docker compose config` 先頭の `name:` で確認できます）。
- **ホスト側ポートをずらす**: `.env` の `EDCB_HOST_TCP_PORT` / `EDCB_HOST_HTTP_PORT` や、`compose.override.yml` で追加したポートが重複しないようにしてください。
- **チューナーとカードリーダーの共有**: 同じチューナー・カードリーダーを 2 つの mirakc で同時使用はできません。2 つ目の構成では同梱の mirakc を無効化し、1 つ目の mirakc へ外部接続先（`EDCB_BACKEND_DEFAULT_URL`）として接続するのが簡単です。

---

## KonomiTV との連携

[KonomiTV](https://github.com/tsukumijima/KonomiTV) は同梱していませんが、このコンテナの EDCB をバックエンドとして利用できます（**動作保証対象外**）。

- **EDCB 側**: TCP サーバ（4510）はデフォルトで有効です。KonomiTV からの接続元 IP が `TCPAccessControlList` で許可されていることを確認してください（プライベートアドレス帯および同一ホストの Docker ネットワークはデフォルトで許可済み）。
- **KonomiTV 側**: `config.yaml` でバックエンドに EDCB と TCP アドレスを指定します。

  ```yaml
  general:
    backend: EDCB
    edcb_url: tcp://192.168.0.10:4510/
  ```

- KonomiTV の視聴は EDCB の「視聴に使用するBonDriver」の一覧にある BonDriver を使用します（[視聴に使用する BonDriver](configuration.md#視聴に使用する-bondriver)）。録画とチューナーを共有するため、必要に応じてチューナー数を調整してください。

詳細は KonomiTV の公式ドキュメントを参照してください。

---

## 録画保存先が btrfs の場合

このイメージの EDCB には `edcb/patches/edcb/` のパッチを適用しており、btrfs 上に録画する際の既定動作を改善しています。

### 録画開始時の容量確保（Prealloc）

標準の EDCB は録画開始時に、番組全体の予定サイズ分の領域を事前に確保します（`EpgTimerSrv.ini` の `KeepDisk=1`、既定で有効）。  
btrfs では空き容量が少なくなるとこの確保処理（`fallocate`）が数十秒〜数分停止することがあり、40 秒を超えると EpgTimerSrv が `EpgDataCap_Bon` を強制終了して「録画開始処理に失敗しました」となります。このときサイズ 0 のファイルが残り、別の空きフォルダへの切り替えも行われません。

このイメージではデフォルトで、**btrfs 上では事前確保を行わない**ようにしています。動作を変更したい場合は `edcb/ini/Write_Default.so.ini` を作成してください（録画開始ごとに読み込まれるため再起動不要）。

```ini
[SET]
Prealloc=2
```

| 値 | 動作 |
|---|---|
| `0` | 事前確保しない |
| `1` | 事前確保する（上流の EDCB と同じ動作） |
| `2` | btrfs 上では事前確保しない（このイメージの既定。ビルド引数 `EDCB_PREALLOC_DEFAULT` で変更可能） |

> [!NOTE]
> 事前確保を無効にする場合でも、**`KeepDisk=1` は有効のまま**にしてください。録画開始時にどの保存先フォルダを選ぶかの判定には、引き続き番組の予定サイズが使われます。

### 別フォルダへ切り替える空き容量の基準

複数の録画保存フォルダを登録している場合、EDCB は空き容量が「予定サイズ + 200MB」以下のフォルダを避けて録画を開始し、録画中の書き込み失敗時は空きが 200MB を超えるフォルダへ切り替えます。  
このしきい値（既定 200MB）は `edcb/ini/EpgDataCap_Bon.ini` で変更できます（MB 単位。録画アプリの次回起動時から反映）。

```ini
[SET]
FreeFolderMinMB=40960
```

数十 GB 程度に設定しておくと、同時開始する複数録画が同じフォルダの空き容量を取り合ったり、録画途中で別フォルダへファイルが分割されたりするのを抑えられます。

### btrfs の運用上の注意

- 空き容量には余裕を持たせてください。`btrfs filesystem usage` の `Device unallocated` が枯渇するとメタデータ領域を拡張できなくなり、書き込み遅延や `ENOSPC` エラーが発生しやすくなります（`btrfs balance start -dusage=N` で使用率の低いチャンクを整理すると回復できます）。
- 録画保存先をスナップショット対象にしている場合、録画ファイルを削除してもスナップショットが残っている間は空き容量が解放されません。

---

## EPG 取得と動作確認

### EPG 取得

初回の自動スキャン後は自動で EPG が取得されます。以降は EDCB の設定（既定では毎日 23:00）に従って定期取得されます。手動ですぐ取得したい場合は、Legacy WebUI などの「EPG取得」ボタンを押してください。

取得に失敗する場合は、録画中でない時間帯に次のコマンドで手動実行してログを確認できます。

```sh
docker compose exec edcb EpgDataCap_Bon -d BonDriver_LinuxMirakc.so -epgcap
```

### コマンドラインからの動作確認

`EpgDataCap_Bon` はコンテナ内から直接実行できます。オプション一覧は `-h` で確認できます。

```sh
docker compose exec edcb EpgDataCap_Bon -h
```

たとえば次のコマンドを実行すると、`Ctrl+C` で止めるまで BS11 の Signal・Drop・Scramble カウント等が表示されます。`BonDriver_LinuxMirakc` から mirakc への接続エラーもここで確認できます。

```sh
docker compose exec edcb EpgDataCap_Bon -d BonDriver_LinuxMirakc.so -nid 4 -tsid 16528 -sid 211
```

EDCB のデバッグログは `docker compose logs edcb` に `[EpgTimerSrv]` プレフィックス付きで出力されます。ログファイル本体は `edcb/ini/EpgTimerSrvDebug.log`、`edcb/ini/EpgDataCap_Bon_Debug-<番号>.log` に保存されています。
