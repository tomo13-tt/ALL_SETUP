# Python & uv 環境構築 手順まとめ

> 環境構築演習（Python と uv 編）の振り返り資料です。
> **「何をするか」だけでなく「なぜするか（実務での理由）」と「つまずいたポイント」** をまとめています。
> 前編「開発環境構築 & Git / GitHub 基本 手順まとめ（setup-git-guide.md）」の続きです。

---

## 目次

0. [演習の手順と全体像](#0-演習の手順と全体像)
1. [uv の導入とバージョン確認](#1-uv-の導入とバージョン確認)
2. [実行ファイルのパスと PATH の確認](#2-実行ファイルのパスと-path-の確認)
3. [リポジトリを uv プロジェクトとして初期化](#3-リポジトリを-uv-プロジェクトとして初期化)
4. [uv で Python 3.12 を導入](#4-uv-で-python-312-を導入)
5. [NumPy を依存関係に追加](#5-numpy-を依存関係に追加)
6. [uv run で sample.py を実行](#6-uv-run-で-samplepy-を実行)
7. [pytest を開発用依存関係に追加してテスト実行](#7-pytest-を開発用依存関係に追加してテスト実行)
8. [FastAPI と Uvicorn を追加して sample_web.py を実行](#8-fastapi-と-uvicorn-を追加して-sample_webpy-を実行)
9. [トラブル事例と対処法（実際に起きたもの）](#9-トラブル事例と対処法実際に起きたもの)
10. [用語・概念の整理](#10-用語概念の整理)
11. [よく使う uv コマンド早見表](#11-よく使う-uv-コマンド早見表)
12. [完了チェックリスト・報告用の証拠](#12-完了チェックリスト報告用の証拠)

---

## 0. 演習の手順と全体像

### 演習の手順
1. WSL 上に uv を導入し、バージョンを確認する。
2. uv の実行ファイルのパスと PATH 環境変数の内容を確認する（パスが通っていることを確認する）。
3. clone した検証用リポジトリを、Python 3.12 を使用する uv プロジェクトとして初期化する。
4. uv で Python 3.12 を導入し、バージョンを確認する。
5. uv で NumPy を依存関係として追加し、pyproject.toml と uv.lock への反映を確認する。
6. `uv run python sample.py` で、検証用リポジトリへ追加した sample.py を実行する。
7. pytest を開発用の依存関係として追加し、test_sample.py を uv を通じて実行する。
8. 配布された sample_web.py を実行できるように、FastAPI と Uvicorn を uv で依存関係に追加する。

### どこで作業するか（重要）
| 手順 | 作業場所 | ブランチは関係あるか |
|---|---|---|
| 1〜2（uv の導入・PATH 確認） | どこでもよい（おすすめはホーム `~`） | ❌ 関係ない |
| 3〜8（プロジェクトの作業） | `~/workspace/<リポジトリ名>` | ⭕ **`setup-verification` ブランチで行う** |

- uv は `~/.local/bin` に入る **ユーザー全体の道具**。Git のブランチが切り替えるのは **リポジトリのフォルダの中身だけ** なので、uv はどのブランチでも使える。
  - 例え：uv は「作業机の道具」、ブランチは「机の上で開く書類」。
- 3 以降で作るファイル（`pyproject.toml`、`uv.lock` など）は Git で管理するもの。`sample.py` などの資料も `setup-verification` にしかないため、**main ではなく作業ブランチで行う**。

### 手順 3 以降、毎回最初にやる確認
```bash
cd ~/workspace/<リポジトリ名>
```
```bash
git branch
```
→ **`* setup-verification`** であること。違えば `git switch setup-verification`。
```bash
git status
```
→ `nothing to commit, working tree clean` であること（前の手順のコミットが済んでいる）。

---

## 1. uv の導入とバージョン確認

### uv とは
Astral 社が開発した、Rust 製の **Python パッケージ・プロジェクト管理ツール**。複数のツールの役割を 1 つでこなす。

| これまでのツール | 役割 | uv では |
|---|---|---|
| pip | パッケージのインストール | `uv add` / `uv pip` |
| venv / virtualenv | 仮想環境の作成 | `uv venv`（プロジェクトでは自動） |
| pyenv | Python 本体のバージョン管理 | `uv python install` |
| pip-tools / Poetry | 依存関係の固定 | `uv lock`（`uv.lock`） |

### 実務で uv が使われる理由
- **速い**（pip の 10〜100 倍と言われる）。機械学習ライブラリは大きく依存も多いので効果大。
- **再現性が高い**：`uv.lock` に全パッケージの正確なバージョンが記録され、チーム全員・本番で同じ環境を作れる（「自分の PC では動くのに」を防ぐ）。
- **ツールが 1 つで済む**：新メンバーの環境構築が簡単。

### 1-1. ホームディレクトリに移動
```bash
cd ~
```
→ リポジトリの外で作業すれば、誤ってリポジトリにファイルが入る心配がない。

### 1-2. すでに入っていないか確認
```bash
uv --version
```
- `command not found` → 次へ
- バージョンが出る → すでに入っている（1-5 へ）

あわせて Ubuntu 標準の Python も確認：
```bash
python3 --version
```
→ Ubuntu 24.04 は `Python 3.12.x`

### 1-3. curl が使えるか確認
```bash
curl --version
```
入っていない場合のみ：
```bash
sudo apt update && sudo apt install -y curl
```

### 1-4. uv をインストール（公式インストーラー）
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
→ 最後に `everything's installed!` と出れば成功。

| ポイント | 説明 |
|---|---|
| 公式推奨の方法 | uv 公式ドキュメントで最初に案内されている |
| sudo 不要 | 自分のユーザー領域（`~/.local/bin`）だけに入る。システムに影響しない |
| ⚠ `\| sh` の意味 | ダウンロードしたスクリプトを **中身を見ずにその場で実行** する。**URL が公式の `astral.sh` であることを必ず確認** |

#### 他のインストール方法
| 方法 | コマンド | おすすめ度 |
|---|---|---|
| **公式インストーラー（curl）** | `curl -LsSf https://astral.sh/uv/install.sh \| sh` | ◎ |
| 公式インストーラー（wget） | `wget -qO- https://astral.sh/uv/install.sh \| sh` | ◎ |
| pipx | `pipx install uv`（先に `sudo apt install pipx`） | ○ |
| snap | `sudo snap install astral-uv --classic` | △（WSL で動かない場合あり） |
| `pip install uv` | — | ❌ Ubuntu 24.04 では `externally-managed-environment` エラー |

> - **研修資料や現場で方法が指定されていれば、それに従う。**
> - Windows の PowerShell で入れる uv（`irm https://astral.sh/uv/install.ps1 | iex` や `winget install astral-sh.uv`）は **Windows 用** で、WSL の中では使えない。
> - **入れる方法は 1 つだけ** にする。複数あるとどちらが使われるか分からなくなる。

#### なぜ `pip install` を使わないのか
- Ubuntu 24.04 では、システムの Python に `pip install` すると **`externally-managed-environment` エラー** で止められる。
- システムの Python は Ubuntu 自体の動作にも使われているため。**システムの Python には手を入れないのが原則**。

### 1-5. PATH を反映してバージョン確認
```bash
source $HOME/.local/bin/env
```
（またはターミナルを開き直す）
```bash
uv --version
```
→ `uv 0.x.x` が表示されれば完了。

### sudo のパスワードとは
**Ubuntu の初期設定で、ユーザー名と一緒に自分で決めたパスワード**。

| パスワード | いつ決めたか | いつ使うか |
|---|---|---|
| **Ubuntu のユーザーのパスワード** | Ubuntu の初期設定 | **`sudo` を使うとき** |
| SSH キーのパスフレーズ | `ssh-keygen` のとき | `ssh -T` / `git push` |
| Windows のパスワード | PC 受け取り時 | Windows ログイン |
| GitHub のパスワード | アカウント作成時 | ブラウザで GitHub ログイン |

- `sudo`＝「管理者（root）の権限で実行する」。`apt install` などシステム全体を変える操作に必要。
- 入力しても画面に何も出ないのは正常。一度入力すると 15 分ほどは再入力不要。
- **uv の公式インストーラー自体は sudo 不要**（必要なのは curl を入れる場合だけ）。

忘れた場合のリセット（PowerShell から）：
```powershell
wsl -d Ubuntu-24.04 -u root
```
```bash
passwd <ユーザー名>
```
```bash
exit
```

---

## 2. 実行ファイルのパスと PATH の確認

### PATH とは
- **「コマンドを探しに行くフォルダの一覧」** を入れた環境変数。
- `uv` と入力すると、PATH のフォルダを **左から順に** 探し、最初に見つかったものを実行する。
- PATH に含まれないフォルダのプログラムは、**ファイルがあっても `command not found`**。
- **「パスが通っている」**＝そのプログラムのフォルダが PATH に含まれ、名前だけで実行できる状態。
- 例え：PATH は「道具を探す引き出しの一覧」。新しい引き出し（`~/.local/bin`）が一覧に載っていなければ探してもらえない。

### 2-1. 実行ファイルの場所
```bash
which uv
```
→ `/home/<ユーザー名>/.local/bin/uv`

重複がないか：
```bash
type -a uv
```
→ **1 行だけ** なら OK。2 行以上なら別の方法でも入っている。

> `which` は「今 `uv` と打ったら **実際にどのファイルが実行されるか**」を示す。
> 「バージョンが違う」「動きがおかしい」ときに最初に確認するコマンド。

### 2-2. PATH の中身
```bash
echo $PATH
```
1 行ずつ見やすく：
```bash
echo $PATH | tr ':' '\n'
```
→ `/home/<ユーザー名>/.local/bin` が含まれていれば OK。

- 上にあるほど優先される。
- 後半の `/mnt/c/...` は **Windows 側の PATH**。WSL は Windows の PATH も引き継ぐため、Ubuntu から `clip.exe` や `explorer.exe` が使える。

### 2-3. 次回以降もパスが通っているか（重要）
`source $HOME/.local/bin/env` は **今のターミナルだけ** に効く。
1. ターミナルを閉じて開き直す
2. 確認：
```bash
uv --version
```
```bash
which uv
```

設定がどこに書かれているか：
```bash
grep -n "local/bin" ~/.bashrc ~/.profile
```
→ `. "$HOME/.local/bin/env"` のような行が、起動のたびに PATH を追加している。

> 実務でよくあるトラブル：「インストール直後は動いたのに、翌日 `command not found`」
> → 設定ファイルに保存されていないのが原因。**開き直して確認する** のはこれを防ぐため。

---

## 3. リポジトリを uv プロジェクトとして初期化

### 3-0. 事前確認
```bash
cd ~/workspace/<リポジトリ名>
```
```bash
git branch
```
```bash
git status
```
```bash
ls -la
```
→ `sample.py` などの資料があり、**`pyproject.toml` がまだない** こと。
- 作業前に変更がない状態にしておくと、uv が作ったファイルだけを `git status` で見分けられる。

### 3-1. 初期化
```bash
uv init --python 3.12
```
- `uv init`：今いるフォルダを uv の Python プロジェクトにする。フォルダ名がプロジェクト名になる。
- `--python 3.12`：Python 3.12 を使うと指定。

> **なぜ初期化するのか**：プロジェクトの設計書 `pyproject.toml` が作られ、以後 `uv add` した内容がここに記録される。
> 他の人は clone して `uv sync` するだけで同じ環境を再現できる。これが uv を使う最大の目的。

### 3-2. 作られたファイルを確認
```bash
git status
```

| ファイル | 役割 | Git で管理するか |
|---|---|---|
| **`pyproject.toml`** | プロジェクトの設計書（名前、Python のバージョン、依存パッケージ） | ⭕ |
| **`.python-version`** | このフォルダで使う Python のバージョン（`3.12`） | ⭕ |
| `main.py` | uv が作るサンプル（今回は使わない。削除してもよい） | 任意 |
| `README.md` | 既存のものは **上書きされない** | — |

```bash
cat pyproject.toml
```
```toml
[project]
name = "<リポジトリ名>"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.12"
dependencies = []
```
```bash
cat .python-version
```
→ `3.12`

| 設定 | 意味 |
|---|---|
| `requires-python = ">=3.12"` | 「3.12 **以上** で動く」という **条件** |
| `.python-version` の `3.12` | 「実際に 3.12 を **使う**」という **選択** |

→ この 2 つで「Python 3.12 を使用する」を満たす。

README が変わっていないか：
```bash
git diff README.md
```
→ 何も出なければ OK。

### 3-3. `.gitignore` を作成する
uv は後でプロジェクト内に **`.venv`（仮想環境）** を作る。これをコミットしないために必要。

まず存在確認：
```bash
cat .gitignore
```
ない場合は作成（**1 行目から `EOF` まで、まとめて 1 回で貼り付け**）：
```bash
cat > .gitignore << 'EOF'
# Python の仮想環境(各自が uv sync で作り直すもの)
.venv/

# Python が自動で作るキャッシュ
__pycache__/
*.pyc

# pytest のキャッシュ
.pytest_cache/

# Windows からコピーしたときにできる不要ファイル
*:Zone.Identifier
EOF
```
- `cat > ファイル << 'EOF'` … `EOF`：その間の内容でファイルを作る（ヒアドキュメント）。
- nano で作るなら `nano .gitignore` → 入力 → `Ctrl + X` → `Y` → `Enter`。
- `.gitignore` は **リポジトリの一番上（`.git` と同じ場所）** に置く。

| 除外するもの | 理由 |
|---|---|
| `.venv/` | パッケージ本体が入り **非常に大きい**、**PC ごとに中身が違う**。各自が `uv sync` で作り直す |
| `__pycache__/`、`*.pyc` | Python が自動で作るキャッシュ |
| `.pytest_cache/` | pytest が自動で作るキャッシュ |
| `*:Zone.Identifier` | Windows からコピーしたときの不要ファイル |

#### コミットする / しないの判断基準
- **コミットする**：人が書いたもの、環境の再現に必要なもの
  （ソースコード、`pyproject.toml`、`uv.lock`、`.python-version`、`.gitignore`）
- **コミットしない**：**自動で作られるもの、PC ごとに違うもの、秘密情報**
  （`.venv`、キャッシュ、パスワードや API キーの入った `.env`）

除外が効いているか：
```bash
git check-ignore -v .venv/
```
→ `.gitignore:2:.venv/	.venv/` のように、どの行で除外されるかが出る。

`.gitignore` 自体は **コミットする**（チーム全員で同じルールを使うため）。

#### ファイル・フォルダを作るコマンドの違い
| 作りたいもの | コマンド |
|---|---|
| フォルダ | `mkdir 名前` |
| 空のファイル | `touch 名前` |
| 内容入りのファイル | `cat > 名前 << 'EOF'` … `EOF`、または `nano 名前` |

### 3-4. コミット
```bash
git branch
```
```bash
git status
```
→ `.venv` が含まれていないこと。
```bash
git add pyproject.toml .python-version .gitignore
```
（`src` ができた場合は `src` も。→ 9-3 参照）
```bash
git commit -m "Python 3.12を使用するuvプロジェクトとして初期化"
```
> 問題文に指示がなくても、**区切りのよいところでコミット** しておくと、問題が起きたときにその時点へ戻れる。

### 通常の形式とパッケージ形式の違い
| | 通常の形式（`uv init` / `--app`） | パッケージ形式（`--package` / `--lib`） |
|---|---|---|
| 用途 | スクリプトやアプリを動かす（多くの ML 実験） | 他の人が `pip install` するライブラリ・配布ツール |
| 構成 | シンプル（`main.py` など） | `src/<名前>/__init__.py` |
| `pyproject.toml` | `[build-system]` なし | `[build-system]` や `[project.scripts]` あり |
| `uv run` 時 | 依存パッケージだけ準備 | **プロジェクト自体もビルド・インストール** |

> どの形式にするかは **プロジェクトの方針に合わせる** のが基本。

---

## 4. uv で Python 3.12 を導入

### なぜ uv で Python を入れるのか
Ubuntu 24.04 には最初から Python 3.12（`/usr/bin/python3`）があるが、それとは別に入れる。

| | Ubuntu 標準の Python | **uv で入れる Python** |
|---|---|---|
| 場所 | `/usr/bin/python3` | `~/.local/share/uv/python/...` |
| 誰のためか | **Ubuntu 自体の動作** にも使われる | **開発用** |
| 変更してよいか | ❌ 壊すと OS に影響 | ⭕ 自由に入れたり消したりできる |
| バージョン | OS が決めたものだけ | 3.10〜3.13 など **自由に選べる** |
| チームでそろえる | OS によって細かい版が違う | **全員同じ方法で同じ版** |

> 機械学習ライブラリは **対応 Python バージョンが決まっている** ことが多い（例：「この PyTorch は 3.12 まで」）。プロジェクトごとに選べる必要がある。

### 4-0. 導入前の状態
```bash
uv python list --only-installed
```
→ この時点ではシステムの `/usr/bin/python3.12` だけのはず。

### 4-1. 導入
```bash
uv python install 3.12
```
→ `Installed Python 3.12.x in ...`
- sudo 不要。システムの Python に影響しない。
- `3.12` 指定で 3.12 系の最新版が入る。

### 4-2. 確認
```bash
uv python list --only-installed
```
→ `~/.local/share/uv/python/cpython-3.12.x-...` が増えている。

```bash
uv python find
```
→ **uv が入れた方** が表示されれば OK（uv は自分で管理する Python を優先する）。
> Python 3.12 が 2 つある状態なので、**実際にどちらが選ばれるか** を確認する（`which uv` と同じ考え方）。

### 4-3. プロジェクトで確認
```bash
uv run python --version
```
→ `Python 3.12.x`

`uv run` の初回に自動で行われること：
1. `.venv`（プロジェクト専用の仮想環境）を作る
2. `pyproject.toml` を読んで必要なパッケージを入れる
3. `uv.lock` を作る
4. （パッケージ形式なら）プロジェクト自体をビルド・インストール

実際に使われた Python：
```bash
uv run python -c "import sys; print(sys.executable); print(sys.base_prefix)"
```
```
/home/<ユーザー名>/workspace/<リポジトリ名>/.venv/bin/python   ← プロジェクト専用環境
/home/<ユーザー名>/.local/share/uv/python/cpython-3.12.x-...   ← 元になった Python（uv が入れたもの）
```
- 2 行目が `/usr` の場合、`.venv` がシステムの Python から作られている。作り直す：
```bash
rm -rf .venv
```
```bash
uv run python --version
```

### `python` と `python3` の違い
- Ubuntu では `python` は `command not found`（`python3` という名前でしか入っていない）。
- `uv run python` が使えるのは `.venv` の中に `python` があるから。
- **今後は `uv run python ...` の形で実行する** のが基本。

### 4-4. 増えたファイル
```bash
git status
```
| ファイル | 表示されるか | 理由 |
|---|---|---|
| `.venv/` | 表示されない | `.gitignore` で除外 |
| `uv.lock` | 表示される | コミットするもの（手順 5 でまとめてコミット） |

---

## 5. NumPy を依存関係に追加

### 5-0. 追加前の状態
```bash
cat pyproject.toml
```
→ `dependencies = []`
```bash
grep -c "numpy" uv.lock
```
→ `0`

### 5-1. 追加
```bash
uv add numpy
```
→ `+ numpy==2.x.x`

このコマンドで起きること：
1. `pyproject.toml` の `dependencies` に numpy を書き加える
2. 依存関係を計算して `uv.lock` を更新する
3. `.venv` に numpy をインストールする

| | `pip install numpy` | **`uv add numpy`** |
|---|---|---|
| インストール | ⭕ | ⭕ |
| 「このプロジェクトに必要」の記録 | ❌（自分で `requirements.txt` に書く） | ⭕ `pyproject.toml` に自動記録 |
| 正確なバージョンの固定 | ❌ | ⭕ `uv.lock` に自動記録 |

> `pip install` だけだと **他の人が同じ環境を作れない**。`uv add` なら入れると同時に記録されるので漏れがない。

### 5-2. `pyproject.toml` への反映
```bash
git diff pyproject.toml
```
```diff
-dependencies = []
+dependencies = [
+    "numpy>=2.x.x",
+]
```

### 5-3. `uv.lock` への反映
```bash
grep -n -A3 'name = "numpy"' uv.lock
```
```toml
[[package]]
name = "numpy"
version = "2.x.x"
source = { registry = "https://pypi.org/simple" }
```
`uv.lock` には他にも、**ハッシュ値**（改ざんされていないかの確認用）や、OS・Python ごとの配布ファイル一覧（wheels）が記録される。

### `pyproject.toml` と `uv.lock` の違い（最重要）
| | `pyproject.toml` | `uv.lock` |
|---|---|---|
| 役割 | **何が必要か**（条件） | **実際にどれを入れたか**（確定した記録） |
| 書き方 | `numpy>=2.x.x`（範囲） | `version = "2.x.x"`（1 つに固定） |
| 誰が書くか | `uv add` が書く。**人が編集してもよい** | **uv が自動で書く。人は編集しない** |
| 内容 | 直接使うパッケージだけ | **間接的なものも含めてすべて** |
| 例え | 料理の「材料リスト」 | 「買ったもののレシート」 |

- `pyproject.toml` だけだと、入れた日によってバージョンが変わる（「先月は動いたのに」の原因）。
- `uv.lock` があれば、clone して `uv sync` するとまったく同じバージョンが入る。
- **両方ともコミットする。必ずセットで同じコミットに入れる**（片方だけだと食い違ってエラーや再計算の原因に）。
- ⚠ `uv.lock` は手で編集しない。バージョンを変えたいときは `pyproject.toml` を編集するか `uv add "numpy==2.x.x"`。

### 5-4. 使えるか確認
```bash
uv run python -c "import numpy; print(numpy.__version__)"
```
→ `uv.lock` と同じバージョン。
```bash
uv tree
```
→ 依存関係を木の形で表示（任意）。

### 5-5. コミット
```bash
git add pyproject.toml uv.lock
```
```bash
git commit -m "NumPyを依存関係に追加"
```

---

## 6. uv run で sample.py を実行

### 6-0. 事前確認
```bash
ls -la sample.py
```
→ ない場合は main にいるか、別フォルダにいる可能性。

### 6-1. 実行する前に中身を読む
```bash
cat sample.py
```
```bash
grep -n "^import\|^from" sample.py
```
> **配布されたプログラム・他人が書いたプログラムは、実行する前に中身を確認する** のが基本。
> 何をするか分からないまま動かすと、ファイル削除や外部通信をするものを実行する危険がある。
> 使っているパッケージ（`import numpy` など）も分かり、エラーの予想がしやすい。

### 6-2. 実行
```bash
uv run python sample.py
```
→ エラーなく結果が出れば完了。

`uv run` が行うこと：
1. `uv.lock` と `.venv` が一致しているか確認（ずれていれば自動で直す）
2. プロジェクト専用 `.venv` の Python で実行

### なぜ `python3 sample.py` ではダメか
```bash
python3 sample.py
```
→ `ModuleNotFoundError: No module named 'numpy'`（比較用。任意）

| 実行方法 | 使われる Python | NumPy |
|---|---|---|
| `python3 sample.py` | システムの Python | ❌ |
| `uv run python sample.py` | プロジェクトの `.venv` の Python | ⭕ |

> - `uv run` なら **`.venv` を有効化（activate）し忘れる心配がない**。
> - 実行前に `uv.lock` と環境のずれを自動で直すので、「他の人が追加したパッケージが自分の環境にない」も防げる。

### 6-3. 実行後
```bash
git status
```
→ `working tree clean` のはず（`__pycache__/` は除外済み）。実行結果のファイルが出た場合は、普通はコミットしない。

---

## 7. pytest を開発用依存関係に追加してテスト実行

### 開発用の依存関係とは
| 種類 | 例 | 必要な場面 | コマンド |
|---|---|---|---|
| 通常の依存関係 | NumPy、FastAPI | プログラムを動かすとき（本番でも必要） | `uv add numpy` |
| **開発用の依存関係** | **pytest**、フォーマッター、型チェッカー | **開発・テストのときだけ** | `uv add --dev pytest` |

> **分ける理由**：本番環境に使わないものを入れないため。環境が小さく速くなり、セキュリティ上の弱点も減る。
> 本番では `uv sync --no-dev` で開発用を除いてインストールできる。

### 7-1. テストファイルを読む
```bash
cat test_sample.py
```
- `def test_...():` が **テスト**。pytest は `test_` で始まるファイル内の `test_` で始まる関数を自動で見つけて実行する。
- `assert ...` が「この結果になるはず」という確認。
- `from sample import ...` があれば sample.py の関数をテストしている。

### 7-2. 追加
```bash
uv add --dev pytest
```

### 7-3. 反映確認
```bash
git diff pyproject.toml
```
```diff
 dependencies = [
     "numpy>=2.x.x",
 ]
+
+[dependency-groups]
+dev = [
+    "pytest>=8.x.x",
+]
```
→ `dependencies` とは **別の場所**（`[dependency-groups]` の `dev`）に記録される。これが `--dev` の効果。
```bash
grep -n -A2 'name = "pytest"' uv.lock
```

### 7-4. テスト実行
```bash
uv run pytest test_sample.py
```
```
collected 2 items

test_sample.py ..                                                        [100%]

============================== 2 passed in 0.xxs ===============================
```
- `.` 1 つ＝テスト 1 つ成功（失敗は `F`）。

詳しく表示（報告用におすすめ）：
```bash
uv run pytest -v test_sample.py
```
→ `test_sample.py::test_xxx PASSED`

> `uv run` を付ける理由：pytest は `.venv` の中にある（付けないと `pytest: command not found`）。
> NumPy などが入ったプロジェクトの環境で、本番と同じ条件でテストできる。

### よくあるエラー
| 表示 | 原因と対処 |
|---|---|
| `No module named 'sample'` | `uv run python -m pytest test_sample.py` で実行（今いるフォルダが読み込み先に追加される） |
| `No module named 'numpy'` | 手順 5 ができていない |
| `FAILED` / `AssertionError` | テストは動いたが結果が違う。**配布されたテストファイルは書き換えない** |
| `collected 0 items` | ファイル名・関数名が `test_` で始まっているか確認 |

### 7-5. コミット
```bash
git add pyproject.toml uv.lock
```
```bash
git commit -m "pytestを開発用の依存関係に追加"
```

---

## 8. FastAPI と Uvicorn を追加して sample_web.py を実行

### FastAPI と Uvicorn とは
| パッケージ | 役割 | 例え |
|---|---|---|
| **FastAPI** | Web API を作るフレームワーク（「この URL に来たらこの処理」を書く） | お店の **メニューと調理手順書** |
| **Uvicorn** | アプリを実際に動かすサーバー（アクセスを受け付ける） | お店の **建物と受付係** |

→ **2 つセットで使う**。

> **ML エンジニアとしての意味**：学習したモデルを他システムから使えるようにする **推論 API** によく FastAPI が使われる（例：画像を送ると分類結果を返す API）。

### 8-1. 中身を読む
```bash
cat sample_web.py
```
| 見るところ | 分かること |
|---|---|
| `from fastapi import FastAPI` / `import uvicorn` | 使っているパッケージ |
| `app = FastAPI()` | アプリの名前（起動時に使う） |
| `@app.get("/xxx")` | **どの URL で何を返すか** |
| 末尾の `if __name__ == "__main__":` と `uvicorn.run(...)` | `python sample_web.py` で直接起動できるか |
| `port=8000` など | ポート番号 |
| FastAPI・Uvicorn 以外の `import` | 他に追加が必要なパッケージ |

用意されている URL だけ探す：
```bash
grep -n "@app\." sample_web.py
```

### 8-2. 追加
```bash
uv add fastapi uvicorn
```
**`--dev` を付けない理由**：`sample_web.py` を動かすのに必須で、本番でも使うため。

| パッケージ | アプリを動かすときに必要か | 追加方法 |
|---|---|---|
| NumPy | ⭕ | `uv add` |
| pytest | ❌（テスト時だけ） | `uv add --dev` |
| FastAPI、Uvicorn | ⭕ | `uv add` |

### 8-3. 反映確認
```bash
git diff pyproject.toml
```
→ **`dependencies` の中** に `fastapi` と `uvicorn` が追加されている。
```bash
grep -n -A1 -E 'name = "(fastapi|uvicorn)"' uv.lock
```

### 8-4. 起動と確認
起動方法は 8-1 で読んだ内容による：

**A. 末尾に `uvicorn.run(...)` がある**
```bash
uv run python sample_web.py
```
**B. ない**
```bash
uv run uvicorn sample_web:app --reload
```
- `sample_web:app`＝「`sample_web.py` の中の `app`」
- `--reload`＝保存したら自動再起動（開発中に便利）

成功時：
```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Application startup complete.
```
→ 動いている間、そのターミナルは使えない（正常）。

**ブラウザ（Windows 側）で確認**
- `http://localhost:8000/<用意されたURL>`
- **`http://localhost:8000/docs`**：FastAPI が自動で作る API 一覧・試し実行画面（Swagger UI）。「Try it out」→「Execute」でその場で実行できる。現場でも動作確認によく使う。

> WSL 2 は、WSL 内で起動したサーバーに **Windows から `localhost` でアクセスできるよう自動で中継** してくれる。

**ターミナルで確認**（別の Ubuntu ターミナルで）
```bash
curl http://localhost:8000/<用意されたURL>
```

**止める**：起動したターミナルで **`Ctrl + C`**

### ログの読み方（実際に出たもの）
```
INFO:     127.0.0.1:56680 - "GET / HTTP/1.1" 404 Not Found
INFO:     127.0.0.1:56680 - "GET /favicon.ico HTTP/1.1" 404 Not Found
```
- **`404` はエラーではなく「その URL（`/`）の処理が用意されていない」という意味**。
  アクセスが届いて返事をしているので、**FastAPI と Uvicorn は正しく動いている**。
- `/favicon.ico` はブラウザがタブのアイコンを自動で取りに来たもの。**無視してよい**。
- 用意された URL は `/docs` か `grep -n "@app\." sample_web.py` で確認。アクセスに成功すると `200 OK` になる。

### よく出る HTTP ステータスコード
| コード | 意味 | よくある原因 |
|---|---|---|
| **200** OK | 成功 | — |
| **404** Not Found | その URL はない | URL の打ち間違い、用意されていない URL |
| **422** Unprocessable Entity | 送ったデータの形式が違う | 必要なパラメーター不足 |
| **500** Internal Server Error | サーバー側のプログラムのエラー | コードのバグ。ターミナルに詳細が出る |

> **404 は「URL の問題」、500 は「プログラムの問題」** と覚えると切り分けやすい。

### よくあるエラー
| 表示 | 原因と対処 |
|---|---|
| `No module named 'fastapi'` | 追加できていない、または `uv run` を付けていない |
| `No module named 'xxx'`（その他） | `sample_web.py` が他も使っている → `uv add xxx` |
| `Attribute "app" not found` | アプリ名が `app` ではない → `sample_web:<名前>` |
| `[Errno 98] Address already in use` | ポート使用中（前のサーバーが残っている）→ `Ctrl + C` で止めるか `--port 8001` |
| ブラウザで「アクセスできません」 | サーバー未起動かポート違い |

### 8-5. コミットと push
サーバーを `Ctrl + C` で止めてから：
```bash
git branch
```
```bash
git add pyproject.toml uv.lock
```
```bash
git commit -m "FastAPIとUvicornを依存関係に追加"
```
```bash
git push origin setup-verification
```
→ **ブランチ名を必ず明示**（main に送らないため）。

---

## 9. トラブル事例と対処法（実際に起きたもの）

### 9-1. 研修で curl のインストールコマンドを使った覚えがない
- 他の方法もある（1-4 の表）。Windows 側に入れていた、pip/pipx で入れていた、用意された環境を使っていた、などが考えられる。
- 指定がなければ **WSL では公式インストーラーが最も標準的**。

### 9-2. `.gitignore` をフォルダとして作ってしまった
原因：`mkdir .gitignore`（`mkdir` はフォルダを作るコマンド）

確認：
```bash
ls -la
```
→ 行頭が `d` ならフォルダ。

削除（空なら安全な `rmdir`）：
```bash
rmdir .gitignore
```
中身がある場合（中身を確認してから）：
```bash
rm -r .gitignore
```
→ 3-3 の方法でファイルとして作り直す。作り直した後、`ls -la .gitignore` の行頭が `-` ならファイル。

> 空のフォルダは Git に記録されないので、間違いがコミットに入ることはない。

### 9-3. `uv init` で `src/<リポジトリ名>/__init__.py` が作られる
- これは **パッケージ形式**（通常 `uv init --package` / `--lib` で作られる形）。
- 通常の `uv init` では作られないはずだが、削除して `uv init --app --no-package --python 3.12` で作り直しても作られた（原因は未特定）。

原因調査に使うコマンド：
```bash
uv --version && type -a uv
```
```bash
cat ~/.config/uv/uv.toml 2>/dev/null; cat ./uv.toml 2>/dev/null
```
```bash
env | grep -i '^UV_'
```
```bash
ls ~/workspace/pyproject.toml ~/pyproject.toml 2>/dev/null
```
```bash
history | grep "uv init" | tail -5
```

#### 判断：そのまま進めてよいか
| 項目 | 影響 |
|---|---|
| `uv run python sample.py` | ✅ 問題なし |
| pytest | ✅ 通常は問題なし |
| 依存関係の追加 | ✅ 問題なし |
| `uv run` / `uv sync` 時 | ⚠ プロジェクト自体のビルドも行われる（処理が少し増えるだけ） |

**守ること**：`pyproject.toml` に `[build-system]`（src をビルドする設定）があるので、**`src` もセットでコミットする**。`src` だけ消すとビルドエラーになる。

ビルドエラーが出た場合は `pyproject.toml` に追加：
```toml
[tool.uv]
package = false
```

> 報告には「想定と違う結果になったが、影響を判断したうえで進めた」と **事実として記録** する。

### 9-4. `sample_web.py` 起動後に `404 Not Found`
→ 8-4「ログの読み方」参照。サーバーは正常。`/` に処理がないだけ。`/docs` で用意された URL を確認する。

---

## 10. 用語・概念の整理

| 用語 | 意味 |
|---|---|
| uv | Python のパッケージ・プロジェクト・Python 本体をまとめて管理するツール |
| PATH | コマンドを探すフォルダの一覧（環境変数） |
| パスが通っている | そのプログラムのフォルダが PATH に入っていて、名前だけで実行できる状態 |
| 環境変数 | OS やシェルが持つ設定値（`$PATH` のように `$` を付けて中身を参照） |
| `~/.bashrc` | Ubuntu のターミナル起動時に読み込まれる設定ファイル |
| sudo | 管理者（root）権限でコマンドを実行する |
| 仮想環境（`.venv`） | プロジェクト専用のパッケージ置き場。プロジェクトごとに分けることで干渉を防ぐ |
| `pyproject.toml` | プロジェクトの設計書。名前・Python のバージョン・依存関係（条件）を書く |
| `uv.lock` | 実際に入れた全パッケージの正確なバージョンの記録。uv が自動で書く |
| `.python-version` | そのフォルダで使う Python のバージョン |
| `.gitignore` | Git で管理しないファイルのルール |
| 依存関係 | プロジェクトが動くために必要な外部パッケージ |
| 開発用依存関係 | 開発・テスト時だけ必要なもの（`[dependency-groups]` の `dev`） |
| 間接的な依存 | 自分が入れたパッケージがさらに必要とするパッケージ |
| pytest | Python のテストツール。`test_` で始まるファイル・関数を自動実行 |
| FastAPI | Web API を作るフレームワーク |
| Uvicorn | FastAPI アプリを動かすサーバー |
| ポート | 1 台の PC で複数のサーバーを区別する番号（例：8000） |
| `localhost` / `127.0.0.1` | 自分自身の PC を指すアドレス |
| HTTP ステータスコード | サーバーの返事の種類（200 成功、404 URL なし、500 サーバーエラー） |

---

## 11. よく使う uv コマンド早見表

| やりたいこと | コマンド |
|---|---|
| バージョン確認 | `uv --version` |
| uv 自体の更新 | `uv self update` |
| プロジェクトの初期化 | `uv init --python 3.12` |
| Python の導入 | `uv python install 3.12` |
| 入っている Python の一覧 | `uv python list --only-installed` |
| 使われる Python の確認 | `uv python find` |
| パッケージの追加 | `uv add <パッケージ名>` |
| 開発用パッケージの追加 | `uv add --dev <パッケージ名>` |
| パッケージの削除 | `uv remove <パッケージ名>` |
| プロジェクト環境で実行 | `uv run python <ファイル名>` / `uv run <コマンド>` |
| `uv.lock` どおりに環境を作る | `uv sync` |
| 開発用を除いて環境を作る（本番） | `uv sync --no-dev` |
| 依存関係を木で表示 | `uv tree` |

### clone した人が環境を再現する流れ（チームでの使い方）
```bash
git clone git@github.com:<ユーザー名>/<リポジトリ名>.git
```
```bash
cd <リポジトリ名>
```
```bash
uv sync
```
→ `pyproject.toml` と `uv.lock` から、**まったく同じ環境** が作られる。

---

## 12. 完了チェックリスト・報告用の証拠

### チェックリスト
- [ ] `uv --version` が表示される
- [ ] `which uv` が `/home/<ユーザー名>/.local/bin/uv`、`type -a uv` が 1 行
- [ ] `echo $PATH | tr ':' '\n'` に `/home/<ユーザー名>/.local/bin`
- [ ] ターミナルを開き直しても `uv --version` が通る
- [ ] `setup-verification` ブランチで作業している
- [ ] `pyproject.toml` に `requires-python = ">=3.12"`、`.python-version` が `3.12`
- [ ] `.gitignore` に `.venv/` があり、`git status` に `.venv` が出ない
- [ ] `uv python list --only-installed` に uv 管理の 3.12、`uv python find` がそれを指す
- [ ] `uv run python --version` が `Python 3.12.x`
- [ ] `pyproject.toml` の `dependencies` に numpy、`uv.lock` に numpy のバージョン
- [ ] `uv run python sample.py` が成功
- [ ] `[dependency-groups]` の `dev` に pytest、`uv run pytest -v test_sample.py` がすべて PASSED
- [ ] `dependencies` に fastapi と uvicorn、`uv.lock` にも反映
- [ ] `sample_web.py` が起動し、ブラウザ（用意された URL と `/docs`）で確認できた
- [ ] 各手順で `pyproject.toml` と `uv.lock` をセットでコミットし、`git push origin setup-verification` した

### 報告用スクリーンショット
- `uv --version`、`which uv`、`echo $PATH`
- `cat pyproject.toml`、`cat .python-version`
- `uv python list --only-installed`、`uv run python --version`
- 各手順の `git diff pyproject.toml`、`uv.lock` の該当部分
- `uv run python sample.py`（比較用に `python3 sample.py` のエラーも）
- `uv run pytest -v test_sample.py`
- `sample_web.py` 起動時のターミナル、ブラウザの画面（URL と `/docs`）

> ⚠ スクリーンショットに秘密鍵・パスワード・個人のメールアドレスが写っていないか確認する。

### 報告書に書くトラブル（例）
| 事象 | 原因 | 対処 | 再発防止・学び |
|---|---|---|---|
| `.gitignore` がフォルダになった | `mkdir` で作成した | `rmdir` で削除し、ファイルとして作り直した | フォルダは `mkdir`、ファイルは `touch` / `cat >` / `nano` |
| `uv init` で `src/` ができた | パッケージ形式で初期化された（原因未特定） | 演習への影響がないことを確認し、`src` も含めてコミットして続行 | 想定外の結果は記録し、影響を判断してから進める |
| `sample_web.py` で 404 | `/` の処理が定義されていない | `/docs` と `@app.get` で URL を確認してアクセス | 404 は URL の問題、500 はプログラムの問題 |

### 実務で身に付けたい習慣（この章で追加されたもの）
| 習慣 | 理由 |
|---|---|
| **システムの Python には手を入れない** | OS の動作を壊さないため。開発用は uv で入れる |
| **`pip install` ではなく `uv add`** | 入れると同時に記録され、他の人が再現できる |
| **`pyproject.toml` と `uv.lock` はセットでコミット** | 食い違いを防ぐ |
| **`.venv` はコミットしない** | 大きく、PC ごとに違う。各自 `uv sync` で作る |
| **実行前に配布コードの中身を読む** | 危険なコードの実行を防ぎ、エラーの予想もできる |
| **`uv run` で実行する** | 正しい環境で実行され、activate 忘れもない |
| **通常の依存と開発用を分ける** | 本番環境を小さく安全に保つ |
| **インストール後はターミナルを開き直して確認** | 「翌日動かない」を防ぐ |
