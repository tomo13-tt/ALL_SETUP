# Docker 環境構築 手順まとめ（＋現場対応ガイド）

> 環境構築演習（Docker 編）の振り返り資料です。
> **「何をするか」「なぜするか」「つまずいたポイント」** に加えて、
> **「現場によって必要になる部分・不要になる部分」** もまとめています。
> 前編：`setup-git-guide.md` / `python-uv-guide.md` / `vscode-jupyter-guide.md`

---

## 目次

0. [Docker の基本概念](#0-docker-の基本概念)
1. [Docker Engine・Buildx・Compose plugin のインストール](#1-docker-enginebuildxcompose-plugin-のインストール)
2. [Docker デーモンの起動確認](#2-docker-デーモンの起動確認)
3. [一般ユーザーで Docker を実行できるようにする](#3-一般ユーザーで-docker-を実行できるようにする)
4. [バージョン確認](#4-バージョン確認)
5. [Dockerfile でビルドし、コンテナで sample.py と pytest を実行](#5-dockerfile-でビルドしコンテナで-samplepy-と-pytest-を実行)
6. [docker compose up で sample-web を起動](#6-docker-compose-up-で-sample-web-を起動)
7. [状態確認・Swagger UI・GET /health・停止](#7-状態確認swagger-uiget-health停止)
8. [トラブル事例と対処法（実際に起きたもの）](#8-トラブル事例と対処法実際に起きたもの)
9. [確認テストの手順（本番用）](#9-確認テストの手順本番用)
10. [現場で使うときのガイド（必要・不要の判断）](#10-現場で使うときのガイド必要不要の判断)
11. [よく使うコマンド早見表](#11-よく使うコマンド早見表)
12. [用語・概念の整理](#12-用語概念の整理)
13. [完了チェックリスト・報告用の証拠](#13-完了チェックリスト報告用の証拠)

---

## 0. Docker の基本概念

### Docker とは
**アプリと、それを動かすのに必要なもの（OS のライブラリ、Python、パッケージなど）を 1 つの箱にまとめて動かす仕組み**。

| 用語 | 例え | 今回の演習では |
|---|---|---|
| **Dockerfile** | 料理の **レシピ** | リポジトリの `Dockerfile` |
| **イメージ** | レシピどおりに作った **冷凍食品**（何度でも同じものを取り出せる） | `docker build` で作る |
| **コンテナ** | 冷凍食品を **温めて食べている状態**（実行中のもの） | `docker run` / `docker compose up` で動かす |
| **Docker Compose** | **複数の料理の段取り表** | `docker-compose.yml` |
| **レジストリ** | 冷凍食品の **倉庫**（イメージの置き場） | Docker Hub（`hello-world` を取ってきた場所） |

### uv と Docker の違い
| | uv | Docker |
|---|---|---|
| そろえるもの | **Python のパッケージ** | **OS を含めた環境全体** |
| 記録するファイル | `pyproject.toml` / `uv.lock` | `Dockerfile` / `docker-compose.yml` |
| 再現できる範囲 | 同じ OS 上で同じ Python 環境 | **どの PC・サーバーでも** 同じ環境 |

→ **両方を組み合わせる** のが一般的（Dockerfile の中で `uv sync` する）。

### ML エンジニアとしての実務での意味
- 自分の PC・チームの PC・**GPU サーバー**・本番サーバーで **まったく同じ環境** を動かせる。
- 推論 API（FastAPI など）を本番に出すときは **Docker イメージにして配布** するのが一般的。
- CI（GitHub Actions など）でのテストもコンテナで行うことが多い。

### Docker の構成（クライアントとデーモン）
```
 docker コマンド（依頼する）  →  /var/run/docker.sock  →  Docker デーモン dockerd（実際に動かす）
   （クライアント）                （受付窓口）                 （サーバー）
```
- 例え：`docker` コマンドは **注文するお客さん**、デーモンは **厨房**。
- 厨房が閉まっている（デーモン停止）と、注文しても何も出てこない。

---

## 1. Docker Engine・Buildx・Compose plugin のインストール

### インストールするもの
| パッケージ | 役割 |
|---|---|
| `docker-ce` | **Docker Engine**（デーモン）。コンテナを動かす本体 |
| `docker-ce-cli` | `docker` コマンド |
| `containerd.io` | コンテナを実際に起動・管理する内部部品 |
| `docker-buildx-plugin` | **Buildx**。イメージをビルドする機能 |
| `docker-compose-plugin` | **Compose V2**。`docker compose` コマンド |

### なぜ「Docker 公式の APT リポジトリ」から入れるのか
| | Ubuntu 標準の `docker.io` | **Docker 公式リポジトリ** |
|---|---|---|
| 提供元 | Ubuntu | **Docker 社** |
| バージョン | 古いことが多い | **最新の安定版** |
| Buildx・Compose | 別パッケージ／古い | **公式プラグインがそろう** |
| 公式ドキュメント | 手順が違うことがある | **そのまま使える** |

> **APT リポジトリ**＝`apt install` がパッケージを取ってくる場所。今回は Docker 社の場所を追加する。

### 1-0. 事前確認
```bash
docker --version
```
→ `command not found` なら次へ。表示された場合は出どころを確認：
```bash
which docker
```
> ⚠ **Windows の Docker Desktop と WSL の Docker Engine を両方使わない**。どちらが使われているか分からなくなる（10 章参照）。

systemd が有効か（手順 2 で必要）：
```bash
cat /etc/wsl.conf
```
→ `[boot]` / `systemd=true`

### 1-1. 競合する古いパッケージを削除
```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove -y $pkg; done
```
→ 「インストールされていません」と出ても問題なし。**公式手順で指示されている**（ファイルの競合を防ぐ）。

### 1-2. Docker 公式の GPG キーを追加
```bash
sudo apt-get update
```
```bash
sudo apt-get install -y ca-certificates curl
```
```bash
sudo install -m 0755 -d /etc/apt/keyrings
```
```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
```
```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

**GPG キーが必要な理由**
- Docker 社は配布パッケージに **秘密鍵で署名** している。
- APT は **Docker 社の公開鍵で確認** し、本物で改ざんされていないことを確かめてからインストールする。
- 仕組みは **SSH キーと同じ公開鍵暗号**。今回は Docker 社が秘密鍵を持ち、私たちが公開鍵を受け取る側。
- ⚠ URL が **`download.docker.com`（公式）** であることを必ず確認。

### 1-3. Docker 公式リポジトリを追加（1 行のコマンド）
```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
| 部分 | 意味 |
|---|---|
| `arch=$(dpkg --print-architecture)` | CPU の種類（`amd64` など） |
| `signed-by=...docker.asc` | 1-2 の公開鍵で署名を確認する |
| `$(. /etc/os-release ...)` | Ubuntu のコード名（24.04 なら `noble`） |
| `stable` | 安定版 |

確認：
```bash
cat /etc/apt/sources.list.d/docker.list
```
> 公式ドキュメントでは時期により `docker.sources` という別形式の手順が載っていることがある。**どちらも同じ設定**。

### 1-4. インストール
```bash
sudo apt-get update
```
→ `https://download.docker.com/linux/ubuntu noble InRelease` の行があればリポジトリを読めている。
```bash
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 1-5. 公式リポジトリから入ったことを確認
```bash
apt-cache policy docker-ce
```
→ `Installed:` にバージョン、`https://download.docker.com/...` が出れば OK。
```bash
dpkg -l | grep -E 'docker-ce|containerd.io|docker-buildx-plugin|docker-compose-plugin'
```
→ 5 つのパッケージの行頭が `ii`。

### トラブル
| 表示 | 対処 |
|---|---|
| `NO_PUBKEY` / 署名を確認できない | 1-2 をやり直す |
| `Unable to locate package docker-ce` | 1-3 の内容確認 → `sudo apt-get update` |
| `Malformed entry ... docker.list` | 途中で改行された。`sudo rm /etc/apt/sources.list.d/docker.list` して 1 行で貼り直す |
| `Could not resolve host` | ネットワーク／社内プロキシ（10 章） |

---

## 2. Docker デーモンの起動確認

### 2-1. 状態確認
```bash
systemctl status docker
```
（終了は `q`）

| 部分 | 意味 | 期待 |
|---|---|---|
| `Active:` | 今動いているか | **`active (running)`** |
| `Loaded:` の `enabled` | WSL 起動時に自動起動するか | **`enabled`** |
| `Main PID: ... (dockerd)` | デーモンのプロセス | `dockerd` |

短く：
```bash
systemctl is-active docker
```
```bash
systemctl is-enabled docker
```

### 2-2. 起動していない場合
```bash
sudo systemctl start docker
```
```bash
sudo systemctl enable docker containerd
```
| コマンド | 意味 |
|---|---|
| `start` | **今すぐ** 起動（次回は起動しない） |
| `enable` | **次回から自動で** 起動 |

### 2-3. 実際に接続できるか
```bash
sudo docker info
```
→ **`Server:`** の情報が出れば、デーモンが動いて返事をしている。
（この時点で `sudo` なしだと `permission denied` になるのは正常 → 手順 3 で解決）

### systemd が無効だった場合
```bash
sudo nano /etc/wsl.conf
```
```
[boot]
systemd=true
```
PowerShell で：
```powershell
wsl --shutdown
```

### 補足
- WSL はしばらく使わないと自動停止し、デーモンも止まる。`enabled` なら次回自動起動する。
- 「`Cannot connect to the Docker daemon`」は **ほぼデーモン停止が原因**。まず `systemctl status docker`。
- 起動失敗のログ：`sudo journalctl -u docker --no-pager -n 50`

---

## 3. 一般ユーザーで Docker を実行できるようにする

### なぜ必要か
```bash
ls -l /var/run/docker.sock
```
```
srw-rw---- 1 root docker 0 ... /var/run/docker.sock
```
→ 受付窓口を使えるのは **root と `docker` グループだけ**。自分を `docker` グループに入れる。

**`sudo` なしにする理由**：毎回の入力が手間／`sudo docker` で作ったファイルが root 所有になりトラブルになる／VS Code の拡張機能なども一般ユーザー権限で Docker を使う。

### ⚠ セキュリティ
- **`docker` グループのメンバーは実質 root と同じ権限**（コンテナ経由で PC のあらゆるファイルにアクセスできる）。
- **信頼できる自分のユーザーだけ** を追加する。共有サーバーでは **管理者の許可なく追加しない**。

### 3-1. グループ確認
```bash
getent group docker
```
なければ：
```bash
sudo groupadd docker
```

### 3-2. 自分を追加
```bash
sudo usermod -aG docker $USER
```
| 部分 | 意味 |
|---|---|
| **`-a`** | **追加（append）**。今のグループを残す |
| `-G docker` | docker グループに入れる |
| `$USER` | 自分のユーザー名 |

> ⚠ **`-a` を絶対に忘れない**。忘れると他のグループ（**`sudo` を含む**）から外され、**sudo が使えなくなる**。

### 3-3. 反映（ログインし直しが必要）
**おすすめ**：VS Code を閉じる → PowerShell で
```powershell
wsl --shutdown
```
→ Ubuntu / VS Code を開き直す。

一時的に今のターミナルだけ：
```bash
newgrp docker
```

### 3-4. 確認
```bash
groups
```
→ `docker` があり、`sudo` も残っている。

### 3-5. sudo なしで実行
```bash
docker run hello-world
```
→ `Hello from Docker!`

起きていること：
1. デーモンに `hello-world` の実行を依頼
2. 手元にないので **Docker Hub からイメージをダウンロード**
3. コンテナを作って実行、メッセージ表示
4. 終了

### トラブル
| 表示 | 対処 |
|---|---|
| `permission denied ... docker.sock` | 反映されていない → VS Code も閉じて `wsl --shutdown` |
| `~/.docker/config.json: permission denied` | 以前の `sudo docker` で root 所有になった → 下記 |
| sudo が使えなくなった | `-a` 付け忘れの可能性 → すぐ講師・管理者へ |

```bash
sudo chown "$USER":"$USER" "$HOME/.docker" -R
```
```bash
sudo chmod g+rwx "$HOME/.docker" -R
```

---

## 4. バージョン確認

```bash
docker version
```
→ **Client と Server の両方** が出れば OK。

| コマンド | 表示 | 分かること |
|---|---|---|
| `docker --version` | Client のみ | コマンドがあること（**デーモン停止中でも出る**） |
| **`docker version`** | **Client と Server** | **デーモンに接続できる**ことまで（手順 2・3 の確認も兼ねる） |

```bash
docker buildx version
```
```bash
docker compose version
```

まとめて：
```bash
docker --version && docker buildx version && docker compose version && docker version --format 'Server: {{.Server.Version}}'
```

### ⚠ `docker compose` と `docker-compose`
| コマンド | 種類 | 使うか |
|---|---|---|
| **`docker compose`**（スペース） | **Compose V2**。現在の標準 | ⭕ |
| `docker-compose`（ハイフン） | Compose V1。サポート終了 | ❌（古い記事に注意） |

> 実務：問い合わせや報告では `docker version` の結果をそのまま貼るのが一般的。

---

## 5. Dockerfile でビルドし、コンテナで sample.py と pytest を実行

### この手順の意味
- WSL 上で動いたテストを **自分の PC と切り離されたコンテナ** で実行 → どの環境でも同じ結果になることを示す。
- 実務では CI のテストや本番配布に使われるやり方。

### 5-0. 事前確認
```bash
cd ~/workspace/<リポジトリ名>
```
```bash
git branch
```
```bash
ls -la
```
→ `Dockerfile`（と `.dockerignore`）がある。

### 5-1. Dockerfile を読む（必須）
```bash
cat Dockerfile
```
| 命令 | 意味 | 例 |
|---|---|---|
| `FROM` | 土台のイメージ | `FROM python:3.12-slim` |
| `WORKDIR` | コンテナ内の作業フォルダ | `WORKDIR /app` |
| `COPY` | 手元のファイルをイメージにコピー | `COPY . .` |
| `RUN` | **イメージを作るとき** に実行 | `RUN uv sync --frozen` |
| `ENV` | 環境変数 | `ENV PATH=...` |
| `EXPOSE` | 使うポートの **メモ**（実際の公開は `-p` / `ports:`） | `EXPOSE 8000` |
| `CMD` | **コンテナ起動時** に実行（上書き可能） | `CMD ["uv","run","python","sample.py"]` |

確認ポイント：
1. uv がイメージに入っているか
2. `uv sync` に `--no-dev` があるか（あると pytest が入らない）
3. `COPY` で何をコピーしているか
4. `CMD` が何を実行するか

### 5-2. `.dockerignore`
```bash
cat .dockerignore
```
ない場合：
```bash
cat > .dockerignore << 'EOF'
.venv/
__pycache__/
*.pyc
.pytest_cache/
.git/
*.ipynb
.ipynb_checkpoints/
EOF
```
- イメージを作るときに **Docker に送らないファイル** の設定（`.gitignore` の Docker 版）。
- **`.venv` は絶対に送らない**：WSL 用に作られたものでコンテナでは使えず、中の環境を壊す。サイズも大きい。
- `.git/` も不要（大きい・履歴を含む）。
- 配布された `.dockerignore` は勝手に書き換えない。

### 5-3. ビルド
```bash
docker build -t sample-app .
```
| 部分 | 意味 |
|---|---|
| `-t sample-app` | イメージ名（タグ）。自由 |
| **`.`** | **ビルドコンテキスト**（今いるフォルダを使う）。**忘れやすい** |

- 初回は土台のダウンロードなどで時間がかかる。2 回目以降は **キャッシュ** で速い。
```bash
docker images
```

### 5-4. コンテナで実行
**uv がイメージにある場合**
```bash
docker run --rm sample-app uv run python sample.py
```
```bash
docker run --rm sample-app uv run pytest -v
```
**uv がない場合**
```bash
docker run --rm sample-app python sample.py
```
```bash
docker run --rm sample-app pytest -v
```
| 部分 | 意味 |
|---|---|
| `docker run` | イメージからコンテナを作って実行 |
| `--rm` | 終わったらコンテナを自動削除（ゴミがたまらない） |
| 後ろのコマンド | `CMD` の代わりに実行される |

### 5-5. 本当にコンテナ内か確認
```bash
docker run --rm sample-app cat /etc/os-release
```
→ 土台の OS（Debian など）＝ WSL の Ubuntu とは別環境。
```bash
docker run --rm sample-app pwd
```
→ `WORKDIR`（`/app` など）。

### 重要：ファイルを直したらイメージを作り直す
イメージは **ビルドした時点のファイルのコピー**。手元を直しても、**`docker build` し直すまでコンテナには反映されない**。

### トラブル
| 表示 | 対処 |
|---|---|
| `pytest: not found` | `uv sync --no-dev` で pytest が入っていない |
| `The lockfile at uv.lock needs to be updated` | `pyproject.toml` と `uv.lock` が不一致 → `uv lock` してコミット |
| `Expected a Python module at: src/...` | 8-1 参照（実際に発生） |
| `failed to solve: ... not found` | `COPY` 対象がない／`.dockerignore` で除外している |
| `requires exactly 1 argument` | 最後の `.` を忘れた |

---

## 6. docker compose up で sample-web を起動

### Compose を使う理由
`docker run` だと設定をすべてコマンドに書く必要がある：
```bash
docker run --rm -p 8000:8000 sample-app uv run uvicorn sample_web:app --host 0.0.0.0 --port 8000
```
Compose なら **ファイルに書いて `docker compose up` だけ**。

| | `docker run` | `docker compose up` |
|---|---|---|
| 設定 | 毎回コマンドに書く | **ファイルに書く** |
| 複数コンテナ | 1 つずつ | **まとめて**（API＋DB など） |
| チーム共有 | コマンドを伝える | **ファイルをコミットすれば全員同じ** |

### 6-0. 事前確認
```bash
cd ~/workspace/<リポジトリ名>
```
```bash
ls -la docker-compose.yml
```
ポート 8000 が空いているか（任意）：
```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000
```
→ `000` なら空いている。
```bash
docker ps
```
→ 8000 番を使うコンテナがない。

> `ss -ltnp | grep 8000` は「何も出ない＝空いている」。権限エラーなら `sudo` を付ける。**空いていなければ `docker compose up` 時に `port is already allocated` で分かる** ので、この確認は念のため。

### 6-1. docker-compose.yml を読む（必須）
```bash
cat docker-compose.yml
```
```yaml
services:
  sample-web:                  # サービス名
    build: .                   # 今のフォルダの Dockerfile でビルド
    ports:
      - "8000:8000"            # 「WSL 側 : コンテナ側」
    command: uv run uvicorn sample_web:app --host 0.0.0.0 --port 8000
```

#### ポートの対応
```
 Windows のブラウザ      WSL                    コンテナ
 localhost:8000   →   ポート 8000   ──→   ポート 8000（uvicorn）
                      ↑左の 8000             ↑右の 8000
```
- コンテナは切り離された環境なので、`ports:` で **外からの通り道** を作る。
- WSL の 8000 番は Windows から `localhost:8000` で届く（WSL が自動中継）。

#### `--host 0.0.0.0` が必要な理由（よくはまる）
- uvicorn は指定しないと **`127.0.0.1`（コンテナ内の自分）からしか受け付けない**。
- コンテナの外から受けるには **`0.0.0.0`** が必要。
- ないと「**コンテナは動いているのにブラウザからつながらない**」。

### 6-2. 起動
```bash
docker compose up --build
```
- `--build`：起動前にイメージを必ず作り直す（Compose は既存イメージがあると作り直さないため。**設定を直した後は付ける**）。

成功時：
```
 ✔ Network <リポジトリ名>_default         Created
 ✔ Container <リポジトリ名>-sample-web-1  Created
sample-web-1  | INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
sample-web-1  | INFO:     Application startup complete.
```
- `sample-web-1 |` ＝ sample-web のコンテナのログ。
- このターミナルはログを出し続ける（**閉じない・`Ctrl + C` しない**）。

### トラブル
| 表示 | 対処 |
|---|---|
| `port is already allocated` | 8000 番使用中 → `docker ps` で確認して止める |
| `Expected a Python module at: src/...` | 古いイメージ → `--build` |
| `No module named 'fastapi'` | `pyproject.toml` / `uv.lock` に fastapi が入った状態か確認 |
| `no configuration file provided` | `docker-compose.yml` のフォルダにいない |
| `'compose' is not a docker command` | Compose plugin 未導入 |

---

## 7. 状態確認・Swagger UI・GET /health・停止

### 7-1. 状態確認（2 つ目のターミナルで）
```bash
cd ~/workspace/<リポジトリ名>
```
```bash
docker compose ps
```
```
NAME                             SERVICE      STATUS         PORTS
<リポジトリ名>-sample-web-1      sample-web   Up 2 minutes   0.0.0.0:8000->8000/tcp
```
| 列 | 期待 |
|---|---|
| `SERVICE` | `sample-web` |
| **`STATUS`** | **`Up`** |
| **`PORTS`** | **`0.0.0.0:8000->8000/tcp`** |

| STATUS | 意味 |
|---|---|
| `Up` | 動いている |
| `Exited (1)` | エラーで停止 → ログ確認 |
| `Restarting` | 起動と停止を繰り返している → ログ確認 |

> `cd` が必要な理由：`docker compose` は **今いるフォルダの `docker-compose.yml`** でプロジェクトを判断する。

ログ：
```bash
docker compose logs sample-web
```

### 7-2. Swagger UI を開く（Windows のブラウザ）
```
http://localhost:8000/docs
```
→ API 一覧と `GET /health`。

### 7-3. GET /health を実行
`GET /health` → **Try it out** → **Execute**

| 表示 | 期待 |
|---|---|
| **Code** | **`200`** |
| **Response body** | 例：`{"status": "ok"}` |
| Request URL | `http://localhost:8000/health` |

1 つ目のターミナルのログ：
```
sample-web-1  | INFO:     172.18.0.1:xxxxx - "GET /health HTTP/1.1" 200 OK
```
ターミナルから：
```bash
curl http://localhost:8000/health
```

> **`/health`（ヘルスチェック）**：サービスが正常か確認する URL。本番では監視やロードバランサーが定期的にアクセスし、応答がなければ自動再起動や振り分け変更を行う。推論 API でも用意するのが一般的。

### 7-4. 停止
1 つ目のターミナルで **`Ctrl + C`** → `Stopped`
```bash
docker compose down
```
→ `Removed`（コンテナとネットワーク）

| 操作 | コンテナ | ネットワーク | イメージ |
|---|---|---|---|
| `Ctrl + C` / `docker compose stop` | 停止（**残る**） | 残る | 残る |
| **`docker compose down`** | **停止して削除** | **削除** | 残る |

### 7-5. 停止確認
```bash
docker compose ps
```
→ 見出しだけ。
```bash
docker ps -a
```
→ sample-web のコンテナがない（`-a` は停止中も含めて表示）。
ブラウザで `/docs` を再読み込み →「アクセスできません」。

### トラブル
| 症状 | 対処 |
|---|---|
| ブラウザでつながらない | `PORTS` に `0.0.0.0:8000->8000/tcp` があるか／ログが `0.0.0.0:8000` か（`127.0.0.1` なら `--host 0.0.0.0` がない） |
| `/docs` が 404 | 自動ドキュメントが無効の可能性 → `curl .../health` で確認 |
| `/health` がない | `grep -n "@app\." sample_web.py` |
| Execute で 500 | サーバー側のエラー → ログ確認 |
| `Ctrl + C` で止まらない | もう一度 `Ctrl + C` |

---

## 8. トラブル事例と対処法（実際に起きたもの）

### 8-1. コンテナで `Expected a Python module at: src/<名前>/__init__.py`
```
× Failed to build `<リポジトリ名> @ file:///app`
╰─▶ Call to `uv_build.build_editable` failed
    Error: Expected a Python module at: src/<名前>/__init__.py
```

**原因の流れ**
1. `uv init` で **パッケージ形式**（`src/<名前>/__init__.py`）になっていた。
2. `pyproject.toml` に **プロジェクト自体を src からビルドする設定**（`[build-system]`）がある。
3. `uv run` は実行前に **プロジェクト自体もビルドしようとする**。
4. 配布の Dockerfile は **`src` をコピーしていない**（通常形式を想定）→ ビルド失敗。

確認：
```bash
docker run --rm sample-app ls -la
```
→ コンテナ内に `src` がない。

**直し方の選択肢**
| 方法 | おすすめ |
|---|---|
| **A. `pyproject.toml` に `package = false`**（原因そのものを直す） | ⭕ |
| B. Dockerfile に `src` のコピーを追加 | △（配布物は書き換えない） |
| C. 実行コマンドでビルドを飛ばす | △（その場しのぎ） |

**方法 A の手順**
```bash
printf '\n[tool.uv]\npackage = false\n' >> pyproject.toml
```
> `>>` は末尾に追加。`>` だと **上書きで中身が消える**。既に `[tool.uv]` がある場合は nano でその下に `package = false` だけ追加（見出しの重複はエラー）。

```bash
uv lock
```
```bash
uv sync
```
```bash
uv run python sample.py
```
```bash
uv run pytest -v
```
→ 手元で壊れていないことを確認（`Skipping installation of entry points` の警告は問題なし）。

```bash
docker build -t sample-app .
```
```bash
docker run --rm sample-app uv run python sample.py
```
```bash
docker run --rm sample-app uv run pytest -v
```
```bash
git add pyproject.toml uv.lock
```
```bash
git commit -m "プロジェクトをパッケージとしてビルドしない設定に変更"
```
（任意）使わなくなった src を削除：
```bash
git rm -r src
```
```bash
git commit -m "使用しないsrcディレクトリを削除"
```

**学び（報告書に書く）**
- 前の段階で「影響なし」と判断した設定が、**別の環境（コンテナ）で影響した**。
- **想定と違う状態は早めに直す** ほうが後のトラブルを防げる。
- 想定外の状態を **記録していたから** すぐに原因が分かった。

### 8-2. `ss -ltnp` でエラーが出た
- `ss -ltnp | grep 8000` で **何も出ない＝空いている**（エラーではない）。
- 権限エラーなら `sudo ss -ltnp | grep 8000`。
- 代替：`curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000`（`000`＝空き）、`docker ps`。
- 事前確認は念のため。使用中なら `docker compose up` 時にエラーで分かる。

---

## 9. 確認テストの手順（本番用）

> 課題：docker compose up で sample-web サービスを起動し、サービスの状態を示す。Windows のブラウザで localhost:8000/docs の Swagger UI を開き、GET /health の応答を示す。確認後、サービスを停止する。

**ターミナルは 2 つ**（1：起動とログ、2：確認と片付け）

### 0. 事前確認（見せる前に 1 分）
```bash
cd ~/workspace/<リポジトリ名>
```
```bash
docker compose ps
```
→ 見出しだけ（残っていれば `docker compose down`）
```bash
docker version --format '{{.Server.Version}}'
```
→ 表示されなければ `sudo systemctl start docker`

### 当日の流れ
| 順 | 場所 | 操作 | 見せるもの | 説明のポイント |
|---|---|---|---|---|
| 1 | ターミナル 1 | `docker compose up` | `Uvicorn running on http://0.0.0.0:8000` | 「compose ファイルにビルド・ポート・起動コマンドが書かれているので、これだけで起動できる」 |
| 2 | ターミナル 2 | `cd` → `docker compose ps` | `sample-web` / `Up` / `0.0.0.0:8000->8000/tcp` | 「STATUS が Up で動作中。外の 8000 番がコンテナの 8000 番に転送される」 |
| 3 | ブラウザ | `http://localhost:8000/docs` | Swagger UI と `GET /health` | 「WSL が中継し、Compose のポート設定でコンテナに届く。uvicorn は 0.0.0.0 で外からのアクセスを受け付ける」 |
| 4 | ブラウザ | GET /health → Try it out → Execute | **Code 200**、Response body、ターミナル 1 のログ | 「200 で正常応答。コンテナのログにも記録がある」「/health は監視用のヘルスチェック」 |
| 5 | ターミナル 1 → 2 | `Ctrl + C` → `docker compose down` → `docker compose ps` | Stopped / Removed / 見出しだけ | 「Ctrl+C で停止、down でコンテナとネットワークを削除。イメージは残る」 |

### その場での対処
| 起きたこと | 対処 |
|---|---|
| `port is already allocated` | `docker ps` → `docker compose down` または `docker stop <名前>` |
| `Cannot connect to the Docker daemon` | `sudo systemctl start docker` |
| `no configuration file provided` | `cd` 忘れ |
| ブラウザでつながらない | `docker compose ps` の STATUS / PORTS |
| `Ctrl + C` で止まらない | もう一度 `Ctrl + C` |

> **テスト前日に一度通しでやっておく**。Docker 作業で `pyproject.toml` / `uv.lock` を変えたので、**他の確認テスト項目（pytest、VS Code、Notebook、GitHub との一致）も再確認** し、`git push origin setup-verification` を忘れない。

---

## 10. 現場で使うときのガイド（必要・不要の判断）

### 10-1. 現場の Docker 環境のパターン
| パターン | 今回の手順 1〜3 | 注意点 |
|---|---|---|
| **A. WSL 内に Docker Engine（今回）** | 必要 | 無料で使える。`docker` グループの扱いに注意 |
| **B. Windows の Docker Desktop を使う** | **不要**（Desktop が WSL と連携） | **WSL 内の Docker Engine と併用しない**。下記のライセンスに注意 |
| **C. リモートの開発サーバー・GPU サーバーで Docker** | 自分の PC には不要（サーバー側は管理者が用意していることが多い） | VS Code の Remote-SSH で接続する形が多い。`docker` グループ追加は管理者に依頼 |
| **D. Docker 以外（Podman など）** | 不要 | コマンドはほぼ同じ（`podman run ...`）。現場の手順書に従う |
| **E. クラウドの実行環境のみ（Kubernetes、SageMaker、Vertex AI など）** | 手元では **イメージのビルドだけ** 必要なことが多い | レジストリへの push、Kubernetes の知識が必要になる |

> **最初に現場で確認すること**：「Docker は Desktop か WSL 内の Engine か」「どのレジストリを使うか」「プロキシはあるか」「GPU は使うか」

### 10-2. Docker Desktop のライセンス（重要）
- **Docker Desktop は、一定規模以上の企業（従業員 250 人以上、または年間売上 1,000 万ドル以上）での利用に有料サブスクリプションが必要**。
- 個人利用・教育・小規模企業などは無料。
- **会社 PC に勝手に Docker Desktop を入れない**。会社が契約しているか、使ってよいかを必ず確認する。
- 今回の **WSL 内の Docker Engine（docker-ce）は、このライセンスの対象外**（オープンソース）。

### 10-3. 社内プロキシがある現場
`docker pull` や `docker build` で外に出られないときは、プロキシ設定が必要な場合がある。

**デーモンの設定（イメージのダウンロード用）**
```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
```
```bash
sudo nano /etc/systemd/system/docker.service.d/http-proxy.conf
```
```
[Service]
Environment="HTTP_PROXY=http://<プロキシ>:<ポート>"
Environment="HTTPS_PROXY=http://<プロキシ>:<ポート>"
Environment="NO_PROXY=localhost,127.0.0.1"
```
```bash
sudo systemctl daemon-reload && sudo systemctl restart docker
```
**ビルド中・コンテナ内の通信用**：`~/.docker/config.json` の `proxies` で設定する。
> 値は現場の情報システム部門に確認。**証明書の検証を無効にして回避するのは NG**。

### 10-4. 社内・クラウドのレジストリ
| 現場で使われる例 | ログイン |
|---|---|
| Docker Hub | `docker login` |
| GitHub Container Registry（ghcr.io） | `docker login ghcr.io` |
| AWS ECR / Google Artifact Registry / Azure ACR | 各クラウドの CLI で認証してから `docker login` |

```bash
docker tag sample-app <レジストリ>/<名前>:<バージョン>
```
```bash
docker push <レジストリ>/<名前>:<バージョン>
```
> ⚠ ログイン情報は `~/.docker/config.json` に保存される。**このファイルをコミット・共有しない**。

### 10-5. GPU を使う現場（ML エンジニア向け）
- Windows 側に **NVIDIA ドライバー** を入れる（WSL 内には入れない）。
- WSL 内の Docker Engine の場合、**NVIDIA Container Toolkit** を WSL に入れて設定：
```bash
sudo nvidia-ctk runtime configure --runtime=docker
```
```bash
sudo systemctl restart docker
```
- 動作確認：
```bash
docker run --rm --gpus all nvidia/cuda:<バージョン>-base-ubuntu24.04 nvidia-smi
```
- Compose では `deploy.resources.reservations.devices` で GPU を指定する。
- インストール手順は NVIDIA 公式ドキュメントに従う（バージョンで変わるため）。

### 10-6. セキュリティの必須事項（どの現場でも）
| やること | 理由 |
|---|---|
| **秘密情報をイメージに入れない**（`COPY .env`、`ENV API_KEY=...` をしない） | イメージは配布され、中身は誰でも取り出せる |
| 秘密情報は **実行時に渡す**（`env_file:`、`-e`、シークレット管理サービス） | イメージに残らない |
| **`.dockerignore` で `.env`、`.git`、`.venv`、秘密鍵を除外** | 誤ってイメージに入るのを防ぐ |
| **公式・信頼できるイメージだけを使う** | 改ざん・マルウェア入りのイメージがある |
| **`latest` ではなくバージョンを固定**（`python:3.12-slim` など） | 勝手に中身が変わらない（再現性） |
| コンテナ内は **root 以外のユーザー** で動かす（`USER` 命令） | 侵入されたときの被害を減らす |
| `docker` グループへの追加は慎重に | 実質 root 権限 |

### 10-7. 開発用と本番用の違い
| 項目 | 開発 | 本番 |
|---|---|---|
| 依存関係 | dev も含む（pytest など） | **`uv sync --no-dev`** |
| ソースの反映 | `volumes:` で手元のフォルダをマウントし、**作り直さずに反映**、`--reload` | イメージに **COPY して固定** |
| イメージのサイズ | 気にしない | **slim イメージ・マルチステージビルドで小さく** |
| 起動 | `docker compose up`（ログを見ながら） | `docker compose up -d` やオーケストレーター |
| ヘルスチェック | 手動で確認 | `healthcheck:` で自動監視 |

### 10-8. 今回の演習で、現場によって不要になること
| 演習の内容 | 不要になる現場 |
|---|---|
| 手順 1（公式リポジトリからインストール） | Docker Desktop の現場、リモートサーバーの現場、すでに用意された PC |
| 手順 3（docker グループ追加） | Docker Desktop の現場（不要）、共有サーバー（**管理者が行う**） |
| `hello-world` での確認 | 社内でインターネットに出られない現場（社内レジストリのイメージで確認） |
| `docker build` を手元で行う | CI でビルドする現場（手元ではテスト用だけ） |

### 10-9. どの現場でも必要になること
- **`docker version` で Client と Server を確認** する習慣
- **Dockerfile・compose ファイルを実行前に読む**
- **ファイルを直したらイメージを作り直す**（`--build`）
- **ポートの対応と `--host 0.0.0.0`** の理解
- **ログの確認**（`docker compose logs -f`）
- **後片付け**（`down`、不要イメージの削除）
- **秘密情報をイメージに入れない**

### 10-10. WSL のリソースとディスク容量
- イメージやコンテナは **WSL の仮想ディスク** にたまり、PC の容量を圧迫する。定期的に片付ける：
```bash
docker system df
```
```bash
docker system prune
```
（停止中のコンテナ・未使用のネットワーク・タグのないイメージなどを削除。**`-a` を付けると使っていないイメージも全部消える**ので注意）
- WSL が使うメモリや CPU は、Windows の `%UserProfile%\.wslconfig` で上限を設定できる（大きな学習を回すとき）。

---

## 11. よく使うコマンド早見表

### 基本
| やりたいこと | コマンド |
|---|---|
| バージョン（Client / Server） | `docker version` |
| 詳細情報 | `docker info` |
| デーモンの状態 | `systemctl status docker` |
| デーモンの起動 | `sudo systemctl start docker` |

### イメージ
| やりたいこと | コマンド |
|---|---|
| ビルド | `docker build -t <名前> .` |
| 一覧 | `docker images` |
| ダウンロード | `docker pull <イメージ>` |
| 削除 | `docker rmi <イメージ>` |
| 履歴（各層） | `docker history <イメージ>` |

### コンテナ
| やりたいこと | コマンド |
|---|---|
| 実行して終わったら削除 | `docker run --rm <イメージ> <コマンド>` |
| ポートを公開して実行 | `docker run --rm -p 8000:8000 <イメージ>` |
| バックグラウンドで実行 | `docker run -d --name <名前> <イメージ>` |
| 動いているもの | `docker ps` |
| 停止中も含む | `docker ps -a` |
| ログ | `docker logs -f <コンテナ>` |
| 中に入る | `docker exec -it <コンテナ> bash`（slim では `sh`） |
| 停止 / 削除 | `docker stop <コンテナ>` / `docker rm <コンテナ>` |

### Compose
| やりたいこと | コマンド |
|---|---|
| 起動（ログ表示） | `docker compose up` |
| 作り直して起動 | `docker compose up --build` |
| バックグラウンド起動 | `docker compose up -d` |
| 状態 | `docker compose ps` |
| ログ | `docker compose logs -f <サービス>` |
| サービス内でコマンド | `docker compose exec <サービス> <コマンド>` |
| 停止（残す） | `docker compose stop` |
| 停止して削除 | `docker compose down` |
| 設定の確認（変数展開後） | `docker compose config` |

### 片付け
| やりたいこと | コマンド |
|---|---|
| 使用容量 | `docker system df` |
| 不要なものを削除 | `docker system prune` |

---

## 12. 用語・概念の整理

| 用語 | 意味 |
|---|---|
| Docker Engine / デーモン（dockerd） | コンテナを動かす本体。バックグラウンドで動く |
| クライアント（docker コマンド） | デーモンに依頼を送る |
| docker.sock | クライアントとデーモンの受付窓口 |
| systemd / systemctl | Ubuntu のサービス管理の仕組み／コマンド |
| イメージ | 環境の設計図から作った、変更されないひな形 |
| コンテナ | イメージから作った、実行中（または停止中）の環境 |
| Dockerfile | イメージの作り方を書いたファイル |
| ビルドコンテキスト | `docker build` に渡すフォルダ（最後の `.`） |
| `.dockerignore` | ビルドコンテキストから除外するファイルの設定 |
| レイヤー / キャッシュ | Dockerfile の命令ごとの結果。変更がなければ再利用される |
| タグ | イメージの名前とバージョン（`sample-app:latest`） |
| レジストリ | イメージの保管場所（Docker Hub、ghcr.io、ECR など） |
| Compose | 複数コンテナの設定をファイルで管理する仕組み |
| サービス | Compose の中の 1 つのコンテナの定義（`sample-web`） |
| ポートの対応（`-p` / `ports:`） | 外のポートとコンテナのポートをつなぐ |
| `0.0.0.0` | すべてのアドレスからの接続を受け付ける指定 |
| ヘルスチェック | サービスが正常か確認する仕組み（`/health`） |
| Buildx | イメージをビルドする機能 |
| GPG キー | パッケージの署名を確認する公開鍵 |
| APT リポジトリ | `apt` がパッケージを取ってくる場所 |
| docker グループ | sudo なしで Docker を使えるグループ（実質 root 権限） |

---

## 13. 完了チェックリスト・報告用の証拠

### チェックリスト
- [ ] `apt-cache policy docker-ce` が `download.docker.com` から
- [ ] `dpkg -l` で 5 パッケージが `ii`
- [ ] `systemctl status docker` が `active (running)`、`is-enabled` が `enabled`
- [ ] `groups` に `docker`（`sudo` も残っている）
- [ ] `docker run hello-world`（sudo なし）が成功
- [ ] `docker version` で Client と Server、`docker buildx version`、`docker compose version`
- [ ] `.dockerignore` に `.venv` がある
- [ ] `docker build -t sample-app .` が成功
- [ ] コンテナで `sample.py` と `pytest -v` が成功
- [ ] `docker compose up` で `Uvicorn running on http://0.0.0.0:8000`
- [ ] `docker compose ps` で `sample-web` / `Up` / `0.0.0.0:8000->8000/tcp`
- [ ] Swagger UI の GET /health が Code 200
- [ ] `Ctrl + C` → `docker compose down` → `docker compose ps` が空
- [ ] 変更をコミットし `git push origin setup-verification`

### 報告用スクリーンショット
- `apt-cache policy docker-ce`、`systemctl status docker`
- `groups`、`docker run hello-world`
- `docker version`、`docker buildx version`、`docker compose version`
- `docker build` の完了、コンテナでの `sample.py` と `pytest -v`
- `docker compose up` のログ、`docker compose ps`
- Swagger UI の GET /health（Code 200 と Response body）、ログの `GET /health ... 200 OK`
- 停止後の `docker compose ps`

### 報告書に書くトラブル（例）
| 事象 | 原因 | 対処 | 学び |
|---|---|---|---|
| コンテナで `src/.../__init__.py` がないとビルド失敗 | パッケージ形式のプロジェクトで、Dockerfile が src をコピーしていない | `[tool.uv] package = false` を追加、`uv lock`、手元とコンテナで確認、イメージ再ビルド | 「影響なし」と判断した設定が別環境で影響した。想定外の状態は早めに直す |
| ポート確認の `ss` でエラー表示 | 出力なし／権限 | `sudo` 付き、または `curl` / `docker ps` で確認 | 確認方法を複数持っておく |

### 実務で身に付けたい習慣（この章で追加されたもの）
| 習慣 | 理由 |
|---|---|
| **公式の手順・公式のリポジトリ・公式のイメージを使う** | 署名で本物を確認でき、サポートもある |
| **Dockerfile・compose ファイルを実行前に読む** | 何を作り何を実行するか把握する |
| **ファイルを直したらイメージを作り直す** | イメージはビルド時点のコピー |
| **`.dockerignore` で `.venv`・秘密情報を除外** | 環境の破損と情報漏えいを防ぐ |
| **秘密情報はイメージに入れず、実行時に渡す** | イメージは配布される |
| **使い終わったら `docker compose down`** | 容量と古い状態の問題を防ぐ |
| **つながらないときは STATUS → PORTS → ログ → host の順に確認** | 原因を素早く切り分ける |
| **Docker Desktop を勝手に入れない** | ライセンスと環境の混在 |
| **`docker` グループは信頼できるユーザーだけ** | 実質 root 権限 |
