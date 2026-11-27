# VS Code & Jupyter 環境構築 手順まとめ

> 環境構築演習（VS Code と Jupyter 編）の振り返り資料です。
> **「何をするか」だけでなく「なぜするか（実務での理由）」と「つまずいたポイント」** をまとめています。
> 前編「setup-git-guide.md（環境構築 & Git / GitHub）」「python-uv-guide.md（Python & uv）」の続きです。

---

## 目次

0. [演習の手順と全体像](#0-演習の手順と全体像)
1. [拡張機能の導入](#1-拡張機能の導入)
2. [Remote Explorer から WSL に接続](#2-remote-explorer-から-wsl-に接続)
3. [workspace をワークスペースとして開く](#3-workspace-をワークスペースとして開く)
4. [.venv の Python をインタープリターとして選択](#4-venv-の-python-をインタープリターとして選択)
5. [uv で Jupyter を導入し Notebook でコードを実行](#5-uv-で-jupyter-を導入し-notebook-でコードを実行)
6. [トラブル事例と対処法（実際に起きたもの）](#6-トラブル事例と対処法実際に起きたもの)
7. [用語・概念の整理](#7-用語概念の整理)
8. [よく使う操作の早見表](#8-よく使う操作の早見表)
9. [完了チェックリスト・報告用の証拠](#9-完了チェックリスト報告用の証拠)

---

## 0. 演習の手順と全体像

### 演習の手順
1. VS Code に WSL、Python、Jupyter の各拡張機能を導入する。
2. VS Code の Remote Explorer から WSL 上の Ubuntu 24.04 LTS に接続する。ウィンドウ左下のステータスバーで、WSL に接続していることを確認する。
3. WSL のホームディレクトリ直下にある workspace ディレクトリを、VS Code のワークスペースとして開く。
4. VS Code の Python インタープリターとして、検証用リポジトリ内の .venv にある Python を選択し、使用されていることを確認する。
5. uv で Jupyter を導入し、Notebook を作成して Python コードを実行する。

### VS Code と WSL の関係（最重要）
```
┌───────── Windows ─────────┐      ┌────── WSL（Ubuntu）──────┐
│  VS Code の画面（UI）     │ ←→  │  VS Code Server           │
│  ・WSL 拡張機能           │      │  ・Python 拡張機能         │
│                           │      │  ・Jupyter 拡張機能        │
│                           │      │  ・ファイル、ターミナル    │
│                           │      │  ・.venv の Python         │
└───────────────────────────┘      └───────────────────────────┘
```
- **画面は Windows で表示**、**ファイル・ターミナル・Python の実行はすべて WSL の中**。
- そのため拡張機能には **Windows 側に入れるもの** と **WSL 側に入れるもの** がある。

> 実務では「開発 PC は Windows、本番は Linux」がよくある。WSL に接続して開発すると **本番に近い環境で作業できる**。

### 表記
| 表記 | 意味 |
|---|---|
| `PowerShell` のコマンド | Windows 側で実行 |
| `bash` のコマンド | WSL（Ubuntu）側で実行。VS Code のターミナルも WSL 接続中は bash |
| `<リポジトリ名>` など | 自分の値に置き換える（今回の検証用リポジトリ名は `ssh-clone-test-XXXX` の形） |

---

## 1. 拡張機能の導入

### 1-0. VS Code が入っているか確認（PowerShell）
```powershell
code --version
```
- 表示されればインストール済み（「既存のものを使う」）。
- 「認識されません」ならインストールする。

### 1-1. VS Code のインストール（入っていない場合のみ）
**方法 A**：`code.visualstudio.com` からダウンロードしてインストール。
「追加タスクの選択」で次を確認：
- ✅ **PATH への追加** ← **重要**（WSL のターミナルで `code .` が使えるようになる）
- ✅（おすすめ）エクスプローラーのコンテキストメニューに「Code で開く」を追加

**方法 B**：
```powershell
winget install --id Microsoft.VisualStudioCode -e
```
インストール後は PowerShell を開き直してから `code --version`。

### 1-2. 拡張機能を入れる
拡張機能の画面：`Ctrl + Shift + X`

| 拡張機能 | 発行元 | ID | 役割 |
|---|---|---|---|
| **WSL** | Microsoft | `ms-vscode-remote.remote-wsl` | VS Code から WSL の中で直接作業する |
| **Python** | Microsoft | `ms-python.python` | 補完・エラー表示・**インタープリター選択**・デバッグ |
| **Jupyter** | Microsoft | `ms-toolsai.jupyter` | VS Code の中で Notebook（`.ipynb`）を実行 |

- Python と一緒に **Pylance**（補完）、**Python Debugger** なども入る。
- Jupyter と一緒に **Jupyter Keymap**、**Jupyter Notebook Renderers** なども入る。
- → これらは必要なのでそのままにする。

> ⚠ **発行元が Microsoft で、認証済み（青いチェック）のものを選ぶ**。
> 似た名前の非公式・偽物がある。拡張機能はファイルを読んだりコマンドを実行したりできるので、**信頼できる発行元のものだけ入れる** のが実務の基本。ID で検索すると確実。

コマンドで入れる場合（PowerShell）：
```powershell
code --install-extension ms-vscode-remote.remote-wsl
```
```powershell
code --install-extension ms-python.python
```
```powershell
code --install-extension ms-toolsai.jupyter
```

### 1-3. 確認
- 拡張機能の検索欄に `@installed`
- または PowerShell で：
```powershell
code --list-extensions
```

> この時点では 3 つとも **Windows 側** に入っている。
> **Python と Jupyter は WSL 側にも必要**（手順 2-5 で入れる）。

### トラブル
| 症状 | 対処 |
|---|---|
| `code` が認識されない | 「PATH への追加」がオフ、または PowerShell を開き直していない |
| 拡張機能が検索・インストールできない | 会社ネットワークでストアが制限されている可能性 → 講師・管理者に確認 |

---

## 2. Remote Explorer から WSL に接続

### なぜ接続が必要か
- 接続しないと VS Code は **Windows の環境** で動き、ターミナルは PowerShell、Python も Windows のものが探される → **uv の `.venv` が使えない**。
- 接続すると **VS Code Server が WSL の中で動き**、ターミナルは bash、ファイルも Python も Linux のものになる。

### 2-1. Remote Explorer を開く
1. 左のアクティビティバーの **モニターの形のアイコン（Remote Explorer）** をクリック
   - ない場合：`Ctrl + Shift + P` → `Remote Explorer: Focus on WSL Targets View`
2. 上部のプルダウンを **「WSL Targets」** にする
3. **`Ubuntu-24.04`** が表示されることを確認
   - ない場合：PowerShell で `wsl -l -v` を確認

### 2-2. 接続
`Ubuntu-24.04` にマウスを合わせ：
- **→（Connect in Current Window）**：今のウィンドウで接続（おすすめ）
- **□+（Connect in New Window）**：新しいウィンドウで接続

初回は「Installing VS Code Server」と表示され、**WSL の中に VS Code Server をダウンロード** する（数十秒〜数分。WSL からインターネット接続が必要）。

#### 「Get Started with WSL」画面が出たら
- 初回接続時に表示される **使い方の案内ページ（ウォークスルー）**。
- **設定や接続には影響しない。何も選ばずにタブの「×」で閉じてよい**。
- 「Open a folder」は手順 3、「Install Git」は設定済み、「Extensions」は手順 2-5 で行う。
- 後で見る場合：`Ctrl + Shift + P` → `Welcome: Open Walkthrough...`

### 2-3. ステータスバーで確認（問題文の指定）
ウィンドウ **左下** に **`WSL: Ubuntu-24.04`** と表示されれば接続できている。

| 左下の表示 | 状態 |
|---|---|
| `WSL: Ubuntu-24.04` | ✅ 接続中 |
| `><` だけ | ❌ 未接続（Windows の環境） |
| `Opening Remote...` | 接続中（待つ） |

> 見た目だけでは Windows / WSL のどちらで動いているか区別できない。
> 左下は **今どの環境で作業しているか** を常に示す。「ファイルが見つからない」「Python が違う」ときに **最初に見る場所**。

### 2-4. ターミナルで確認
`` Ctrl + ` `` でターミナルを開く。行頭が `<ユーザー名>@<PC名>:~$` なら Ubuntu。
```bash
echo $WSL_DISTRO_NAME
```
→ `Ubuntu-24.04`
```bash
lsb_release -d
```
→ `Ubuntu 24.04.x LTS`

### 2-5. Python と Jupyter を WSL 側に入れる（重要）
拡張機能の画面は 2 つの欄に分かれる：
- **LOCAL - INSTALLED**：Windows 側
- **WSL: UBUNTU-24.04 - INSTALLED**：WSL 側

LOCAL 側の Python / Jupyter に出る **「Install in WSL: Ubuntu-24.04」** をクリック。
→ **WSL 側の欄に Python と Jupyter が普通の濃さで表示されれば OK**。

| 拡張機能 | 動く場所 | 理由 |
|---|---|---|
| WSL | Windows 側 | WSL に接続するための機能 |
| Python、Jupyter | **WSL 側** | コードを読み、`.venv` の Python を実行するため |
| テーマなど見た目系 | Windows 側 | 画面表示だけ |

#### 薄く（グレーで）表示される意味
| 欄 | 意味 | 対応 |
|---|---|---|
| LOCAL - INSTALLED | Windows 側にはあるが、WSL 接続中のウィンドウでは使えない | ✅ **正常**。何もしない |
| **WSL: UBUNTU-24.04 - INSTALLED** | WSL 側にあるが **無効・未起動** | ⚠ 詳細ページで「有効にする」/「再読み込み」/ 制限モードの解除 |

### トラブル
| 症状 | 対処 |
|---|---|
| Ubuntu-24.04 が一覧にない | プルダウンが「WSL Targets」か確認、`wsl -l -v` を確認 |
| VS Code Server のインストールで止まる | WSL からネットに出られるか：`curl -I https://update.code.visualstudio.com` |
| すぐ切れる | PowerShell で `wsl --shutdown` してから再接続 |
| ターミナルが PowerShell | 接続できていない（左下を確認） |

接続の終了：左下の `WSL: Ubuntu-24.04` をクリック →「Close Remote Connection」

---

## 3. workspace をワークスペースとして開く

### ワークスペースとは
- VS Code で **作業の対象として開いているフォルダ**。
- これを基準に、ファイル一覧・ターミナルの開始位置・検索範囲・Python の設定などが決まる。
- `~/workspace` を開けば、中の検証用リポジトリなど **すべてのプロジェクトを 1 画面で扱える**。

### 3-0. 事前確認
左下が **`WSL: Ubuntu-24.04`** であること。

> ⚠ WSL 未接続で開くと、Windows 側から `\\wsl.localhost\...` 経由で開くことになり、
> ターミナルが PowerShell、**`.venv` を正しく使えない**、動作が遅い、などの問題が起きる。

### 3-1. 開く
**方法 A（おすすめ）**：「ファイル」→「フォルダーを開く...」（`Ctrl + K` → `Ctrl + O`）
```
/home/<ユーザー名>/workspace/
```
→ 入力欄に `C:\...` が出るなら WSL に接続できていない。

**方法 B**：VS Code のターミナルで
```bash
code ~/workspace
```

### 3-2. 「このフォルダ内のファイルの作成者を信頼しますか?」
→ **「はい、作成者を信頼します」**
- **Workspace Trust** というセキュリティ機能。信頼すると設定ファイルやタスクを自動実行でき、拡張機能も正しく動く。
- 自分で作ったフォルダなので信頼してよい。
- ⚠ 実務では **出どころの分からないリポジトリは「いいえ（制限モード）」で開き、中身を確認してから信頼** する。

### 3-3. 確認
**① エクスプローラー**（`Ctrl + Shift + E`）
```
WORKSPACE [WSL: UBUNTU-24.04]
└── <リポジトリ名>
    ├── .venv
    ├── pyproject.toml
    ├── sample.py
    └── ...
```
→ 見出しが **`WORKSPACE [WSL: UBUNTU-24.04]`** で、中に検証用リポジトリが見えれば OK。

**② ターミナルの開始位置**（新しいターミナルで）
```bash
pwd
```
→ `/home/<ユーザー名>/workspace`

**③ 左下**：`WSL: Ubuntu-24.04` の右に **ブランチ名（`setup-verification`）** が出ることがある（VS Code が Git リポジトリを自動検出）。

**④ ソース管理**（`Ctrl + Shift + G`）：リポジトリが認識されていることを確認（任意）。

### （任意）ワークスペースを保存
「ファイル」→「名前を付けてワークスペースを保存...」→ `~/workspace/workspace.code-workspace` など。
保存しなくても演習の条件は満たしている。

### トラブル
| 症状 | 対処 |
|---|---|
| フォルダ選択で `C:\` が出る | WSL 未接続 → 手順 2 |
| 見出しに `[WSL: ...]` がない | Windows 側から開いている → 接続してから開き直す |
| リポジトリが見えない | 別フォルダを開いている → `pwd` で確認 |
| 「制限モード」表示 | 上部の「制限モード」→「信頼する」 |

---

## 4. .venv の Python をインタープリターとして選択

### インタープリターとは、なぜ選ぶのか
- **インタープリター**＝Python のコードを実行する Python 本体。
- PC には Python が複数ある：

| Python | 場所 | NumPy など |
|---|---|---|
| システムの Python | `/usr/bin/python3` | ❌ |
| uv が入れた Python | `~/.local/share/uv/python/...` | ❌（元になる Python だけ） |
| **検証用リポジトリの `.venv`** | `~/workspace/<リポジトリ名>/.venv/bin/python` | **⭕** |

- VS Code は **選んだインタープリターをもとに** 動く：
  - コード補完・エラー表示（`import numpy` に波線が出るか）
  - **▷ ボタンでの実行・デバッグ**
  - Jupyter のカーネル候補
- 実務の「VS Code ではエラーなのにターミナルでは動く」は、**多くがインタープリターの選び間違い**。

### 4-0. 事前確認
- 左下が `WSL: Ubuntu-24.04`、ブランチが `setup-verification`。
- `.venv` があること：
```bash
ls ~/workspace/<リポジトリ名>/.venv/bin/python
```
なければ作る（`pyproject.toml` と `uv.lock` のとおりに作り直す）：
```bash
cd ~/workspace/<リポジトリ名> && uv sync
```

### 4-1. Python ファイルを開く
エクスプローラーで `<リポジトリ名>/sample.py` を開く（Python 拡張機能が動き出す）。

### 4-2. インタープリターを選ぶ
1. `Ctrl + Shift + P`（入力欄の先頭に `>` があること）
2. **`Python: Select Interpreter`**
   - 日本語表示なら「**インタープリター**」と入力 →「Python: インタープリターを選択」
3. **パスに `<リポジトリ名>/.venv/bin/python` を含むもの** を選ぶ

#### 表示名についての注意（実際に起きた）
- uv で作った `.venv` は、`('.venv': venv)` ではなく **`(uv)` ラベル付き** や **プロジェクト名（＝リポジトリ名）** で表示されることがある。
- **名前ではなくパスで判断** する：

| パス | 正体 | 選ぶか |
|---|---|---|
| `~/workspace/<リポジトリ名>/.venv/bin/python` | 検証用リポジトリの `.venv` | ⭕ |
| `~/.local/share/uv/python/cpython-3.12.x-.../bin/python3.12` | uv が入れた元の Python | ❌ |
| `/usr/bin/python3` | システムの Python | ❌ |

#### 一覧にない場合
「Enter interpreter path...」→ 次を入力（**特にメッセージは出ずに閉じる。それで設定完了のことが多い**）：
```
/home/<ユーザー名>/workspace/<リポジトリ名>/.venv/bin/python
```
パスが正しいかの確認：
```bash
ls -l ~/workspace/<リポジトリ名>/.venv/bin/python
```
> **`.venv/bin/python` のパスを指定すること** が大事（`.venv` の中のパッケージが使われるため）。

#### コマンドパレット以外の選び方
- **右下のステータスバー** の Python 表示をクリック
- 左側の **Python Environments** アイコンから `.venv` を選んで「Set as Project Environment」
- **設定ファイルで指定**（確実）：
```bash
mkdir -p ~/workspace/.vscode
```
```bash
cat > ~/workspace/.vscode/settings.json << 'EOF'
{
    "python.defaultInterpreterPath": "${workspaceFolder}/<リポジトリ名>/.venv/bin/python"
}
EOF
```
→ `Ctrl + Shift + P` →「Developer: Reload Window」
（`${workspaceFolder}` は `~/workspace`。この設定はリポジトリの外なのでコミットに入らない）

### 4-3. 使用されていることを確認

**① ステータスバー（右下）**
- `<リポジトリ名> (3.12.x)` や `3.12.x ('.venv': venv)` のように表示される。
  - 今回は **`<リポジトリ名> (3.12.x)`** と表示された → uv の `.venv` はプロジェクト名が仮想環境名になるため。**これが `.venv` の Python**。
- 何も表示されない場合：
  - `sample.py` のタブを選択し、コード内をクリック（Python ファイルが選択中でないと出ない）
  - 右下の **`{ }`** アイコンにマウスを合わせる／クリック →「Python Interpreter」の項目（ピンで常時表示にできる）
  - 設定 `python.interpreter.infoVisibility` を `always` に
  - ステータスバーを右クリックして Python 関連の項目にチェック

**② import の波線**：`import numpy` に波線が出ず、マウスを合わせると説明が出れば OK。

**③ ▷（Run Python File）で実行（一番確実）**
ターミナルに自動入力されるコマンドの **先頭** が次なら OK：
```
/home/<ユーザー名>/workspace/<リポジトリ名>/.venv/bin/python
```

**④ ターミナル**
```bash
which python
```
```bash
python -c "import sys; print(sys.executable)"
```
→ どちらも `.venv/bin/python`

**⑤ コマンドパレット**：`Python: Select Interpreter` の一覧の一番上に「Current: ...」として表示。

> 表示が想定と違っても、**実際に実行してパスを確認するのが一番確実**。

### ターミナルに `(<リポジトリ名>)` が付く理由
- 先頭の `(<リポジトリ名>)` は **`.venv`（仮想環境）が有効になっている** という表示。
- uv の `.venv` は仮想環境名がプロジェクト名なので `(.venv)` ではなくリポジトリ名になる。
- Python 拡張機能の設定 **`python.terminal.activateEnvironment`**（初期値オン）により、
  - **▷ を押したとき**
  - **新しいターミナルを開いたとき**
  - コマンドパレットで Python 系コマンド（「Python: Create Terminal」など）を実行したとき
  
  に、選択中の環境が **自動で有効化** される。
- 目的：VS Code で選んだ Python と、**その後ターミナルで打つコマンド** の Python をずらさないため。
- 無効にする：`deactivate`（その場だけ）／設定の `python.terminal.activateEnvironment` をオフ（おすすめはオンのまま）

| | 有効（`(<リポジトリ名>)` あり） | 無効 |
|---|---|---|
| `python` | `.venv` の Python | `command not found` |
| `pytest` | `.venv` の pytest | `command not found` |
| `uv run ...` | `.venv` | `.venv`（uv が自動で選ぶ） |

> 演習では引き続き **`uv run` を使う** のが確実。

### 「VS Code のインタープリター」と「uv run」の関係
| 実行方法 | 使われる Python |
|---|---|
| ターミナルで `uv run python sample.py` | uv が `.venv` を自動で使う（VS Code の設定とは無関係） |
| VS Code の ▷・デバッグ・補完・Jupyter | **VS Code で選んだインタープリター／カーネル** |

→ **どちらも同じ `.venv` にそろえる** ことで、ターミナルと VS Code で結果が違うトラブルを防ぐ。

### トラブル
| 症状 | 対処 |
|---|---|
| `Python: Select Interpreter` が出ない | 6-2 参照 |
| 一覧に `C:\...` の Python | WSL 未接続 |
| `.venv` を選んでも `import numpy` に波線 | 少し待つ／「Developer: Reload Window」 |
| ▷ で `ModuleNotFoundError` | 実行コマンド先頭のパスを確認し選び直す |

---

## 5. uv で Jupyter を導入し Notebook でコードを実行

### Jupyter / Notebook とは
- **Notebook（`.ipynb`）**：コードを **セル** に分けて 1 つずつ実行でき、結果がすぐ下に表示される。
- **Jupyter**：Notebook を動かす仕組み。中でも **ipykernel（カーネル）** が Notebook のコードを実際に実行する Python のプロセス。
- **ML での使いどころ**：データの確認、可視化、モデルの試し学習など **試行錯誤** の作業。
- **「実験は Notebook、本番のコードは `.py`」** と使い分ける（Notebook はテストや再実行がしにくい）。

### 5-0. 事前確認
```bash
cd ~/workspace/<リポジトリ名>
```
```bash
git branch
```
```bash
git status
```
→ `* setup-verification`、`working tree clean`

### 5-1. Jupyter を導入
```bash
uv add --dev jupyter
```
→ jupyter、ipykernel、notebook など多数のパッケージが追加される。

| パッケージ | アプリを動かすときに必要か | 追加方法 |
|---|---|---|
| NumPy、FastAPI、Uvicorn | ⭕ | `uv add` |
| pytest | ❌ | `uv add --dev` |
| **Jupyter** | **❌（実験・確認のときだけ）** | **`uv add --dev`** |

> VS Code で Notebook を動かすだけなら `uv add --dev ipykernel` でも足りる。今回は問題文に合わせて `jupyter` 一式を入れた（ipykernel も含む）。
> `pip install jupyter` ではなく `uv add` を使うのは、**`pyproject.toml` と `uv.lock` に記録され、他の人も同じ環境を作れる** ため。

### 5-2. 確認
```bash
uv run jupyter --version
```
→ IPython、ipykernel、jupyter_core、notebook などのバージョン一覧。
```bash
git diff pyproject.toml
```
→ `[dependency-groups]` の `dev` に `jupyter` が追加されている。

### 5-3. Notebook を作成
1. `Ctrl + Shift + P` → **`Create: New Jupyter Notebook`**（日本語なら「Jupyter」「ノートブック」で検索）
2. **すぐ `Ctrl + S` で保存**。保存先は検証用リポジトリの中：
```
/home/<ユーザー名>/workspace/<リポジトリ名>/sample_notebook.ipynb
```

### 5-4. カーネルとして `.venv` を選ぶ（重要）
1. Notebook 右上の **「Select Kernel」**
2. **「Python Environments...」**
3. **`<リポジトリ名> (3.12.x)`**（パスが `.venv/bin/python` のもの）
4. 右上の表示が `<リポジトリ名> (Python 3.12.x)` などになれば OK

> **カーネル＝Notebook のコードを実行する Python**。
> 手順 4 の「インタープリター」は `.py` 用、**カーネルは Notebook 用**。**それぞれ選ぶ必要がある**。

### 5-5. コードを実行
**セル 1：どの Python で動いているか**
```python
import sys
print("Python:", sys.version)
print("実行しているPython:", sys.executable)
```
→ 2 行目が `.../<リポジトリ名>/.venv/bin/python` なら OK。

**セル 2：追加したパッケージが使えるか**
```python
import numpy as np

a = np.arange(10)
print("NumPy:", np.__version__)
print("配列:", a)
print("平均:", a.mean())
```
```
NumPy: 2.x.x
配列: [0 1 2 3 4 5 6 7 8 9]
平均: 4.5
```

### Notebook の基本操作
| 操作 | キー・ボタン |
|---|---|
| 実行して次のセルへ | `Shift + Enter` |
| 実行してそのセルにとどまる | `Ctrl + Enter` |
| セルを追加 | 「+ Code」 |
| すべて実行 | 「Run All」 |
| カーネル再起動（変数リセット） | 「Restart」 |
| 出力をすべて消す | 「…」→「Clear All Outputs」 |

> Notebook は **実行したセルの変数がカーネルに残り続ける**。
> おかしな動きをしたら **「Restart」→「Run All」で上から実行し直す** のが基本。

### トラブル
| 症状 | 対処 |
|---|---|
| 「ipykernel のインストールが必要」 | **「インストール」は押さない**（pip で入り `uv.lock` に記録されない）。5-1 と 5-4 を確認 |
| カーネル一覧に `.venv` がない | 「Python Environments...」を選んでいるか。「Developer: Reload Window」 |
| `No module named 'numpy'` | カーネルが `.venv` ではない。セル 1 のパスで確認し 5-4 をやり直す |
| `Create: New Jupyter Notebook` が出ない | Jupyter 拡張機能が WSL 側で有効か（6-2 と同じ確認） |
| `module 'sys' has no attribute ...` | 6-5 参照 |

### 5-6. コミット
**依存関係**
```bash
git add pyproject.toml uv.lock
```
```bash
git commit -m "Jupyterを開発用の依存関係に追加"
```

**Notebook（任意。問題文に指示なし）**
- Notebook には **実行結果も保存される**。セル 1 の出力には `/home/<ユーザー名>/...`（ユーザー名）が含まれる。
- 実務では **出力を消してからコミット** することが多い：
  - 個人情報やデータの中身が出力に含まれる
  - 画像やグラフでファイルが大きくなる
  - 実行のたびに出力が変わり差分が読みにくい
- 手順：**報告用スクショを先に撮る** →「…」→「Clear All Outputs」→ `Ctrl + S` →
```bash
git add sample_notebook.ipynb
```
```bash
git commit -m "動作確認用のNotebookを追加"
```

> ブラウザの Jupyter Lab（`uv run jupyter lab`）を使うと `.ipynb_checkpoints/` ができる。使う場合は `.gitignore` に追加する。

### GitHub へ反映
```bash
git branch
```
```bash
git push origin setup-verification
```
```bash
git log --oneline --all --graph
```
→ `setup-verification` と `origin/setup-verification` が同じコミット、`main` と `origin/main` は Initial commit のまま。

---

## 6. トラブル事例と対処法（実際に起きたもの）

### 6-1. 接続直後に「Get Started with WSL」と選択項目が出た
→ 使い方の案内ページ。**何も選ばずに閉じてよい**（2-2 参照）。

### 6-2. コマンドパレットに `Python: Select Interpreter` が出ない
上から順に確認：
1. **`Ctrl + Shift + P` で開き、先頭に `>` があるか**（`Ctrl + P` はファイル検索）
2. **日本語表示** なら「インタープリター」で検索
3. **Python 拡張機能が WSL 側で有効か**（一番多い原因）
   - 「WSL: UBUNTU-24.04 - INSTALLED」の欄の Python が **薄い** → 無効・未起動
   - 詳細ページで「有効にする」/「再読み込みが必要」/ 制限モードの解除
   - 最後に `Ctrl + Shift + P` →「Developer: Reload Window」
4. **Python ファイルを開いているか**（開くと拡張機能が動き出す）

→ 今回は **WSL 側の Python・Jupyter が薄く表示されていたのが原因** で、有効化して解消した。

### 6-3. 「Python」と入力して Enter を押したら、ターミナルに `(<リポジトリ名>)` が付いた
- 一覧の先頭の Python コマンドが実行され、**`.venv` を有効化したターミナル** ができただけ。**問題なし**（むしろ `.venv` が使えている証拠）。
- 念のための確認：
```bash
which python
```
```bash
cd ~/workspace/<リポジトリ名> && git status
```
```bash
ls -a ~/workspace
```
→ 見覚えのない `.venv` などができていないこと。
- 表示を消すなら `deactivate`。

### 6-4. 一覧に `.venv` が見当たらず、`(uv)` 付きのものだけ／パス入力後に何も起きない
- uv の `.venv` は `(uv)` ラベルやプロジェクト名で表示されることがある → **パスで判断**。
- 「Enter interpreter path...」は **メッセージなしで閉じて設定完了** することが多い。
- 右下に何も出ない場合は 4-3 ①の方法で確認。
- 最終的に **右下に `<リポジトリ名> (3.12.x)` と表示** → これが `.venv` の Python だった。
- **▷ で実行してパスを確認** して確定させる。

### 6-5. Notebook で「sys は version を持っていない」と出た
`sys.version` はどの Python にも必ずあるので、**入力か実行状態の問題**。

| 原因 | 例 |
|---|---|
| スペルミス | `sys.verison`、`sys.Version`、`sys.versions` |
| `()` を付けた | `sys.version()`（`sys.version` は文字列。この場合のエラーは「'str' object is not callable」） |
| 別セルで `sys` を上書き | `sys = ...` |
| import が違う | `import os as sys` など |

対処：
1. エラー最後の行 `AttributeError: module 'sys' has no attribute 'xxxx'` の `'xxxx'` を 1 文字ずつ確認
2. セルを消して **コードを貼り付け直す**
3. **「Restart」→「Run All」**
4. 代替：
```python
import platform
import sys
print("Python:", platform.python_version())
print("実行しているPython:", sys.executable)
```

---

## 7. 用語・概念の整理

| 用語 | 意味 |
|---|---|
| 拡張機能（Extension） | VS Code に機能を追加するプログラム |
| VS Code Server | WSL 接続時に WSL の中で動く VS Code の本体部分 |
| Remote Explorer | 接続先（WSL、SSH など）の一覧画面 |
| ステータスバー | ウィンドウ最下部のバー。左下に接続先、右下に言語やインタープリター |
| コマンドパレット | `Ctrl + Shift + P` で開く、VS Code のすべての操作を検索して実行する画面 |
| アクティビティバー | ウィンドウ左端のアイコンの列 |
| ワークスペース | VS Code で作業対象として開いているフォルダ |
| Workspace Trust / 制限モード | 開いたフォルダを信頼するかどうかのセキュリティ機能 |
| インタープリター | `.py` を実行する Python 本体（VS Code の設定） |
| カーネル | Notebook のコードを実行する Python のプロセス |
| ipykernel | Python を Jupyter のカーネルとして動かすパッケージ |
| Notebook（`.ipynb`） | セル単位で実行でき、出力も保存されるファイル |
| セル | Notebook のコードの単位 |
| 仮想環境の有効化（activate） | ターミナルで `python` などが `.venv` のものを指すようにすること。先頭に `(名前)` が付く |
| `deactivate` | 仮想環境を無効にするコマンド |
| Reload Window | VS Code の再読み込み（拡張機能の不調時に有効） |

---

## 8. よく使う操作の早見表

| やりたいこと | 操作 |
|---|---|
| コマンドパレット | `Ctrl + Shift + P` |
| ファイルを探して開く | `Ctrl + P` |
| ターミナルを開く | `` Ctrl + ` `` |
| エクスプローラー | `Ctrl + Shift + E` |
| ソース管理（Git） | `Ctrl + Shift + G` |
| 拡張機能 | `Ctrl + Shift + X` |
| 設定 | `Ctrl + ,` |
| フォルダを開く | `Ctrl + K` → `Ctrl + O` |
| インストール済み拡張機能を表示 | 拡張機能の検索欄に `@installed` |
| インタープリター選択 | コマンドパレット →「Python: Select Interpreter」 |
| Notebook 作成 | コマンドパレット →「Create: New Jupyter Notebook」 |
| VS Code の再読み込み | コマンドパレット →「Developer: Reload Window」 |
| WSL 接続を終了 | 左下をクリック →「Close Remote Connection」 |
| WSL のフォルダを VS Code で開く（bash） | `code <フォルダ>` |

---

## 9. 完了チェックリスト・報告用の証拠

### チェックリスト
- [ ] `code --list-extensions` に WSL・Python・Jupyter（発行元 Microsoft）
- [ ] Remote Explorer の「WSL Targets」から `Ubuntu-24.04` に接続
- [ ] **左下に `WSL: Ubuntu-24.04`**
- [ ] ターミナルが Ubuntu の bash（`echo $WSL_DISTRO_NAME` → `Ubuntu-24.04`）
- [ ] 拡張機能の「WSL: UBUNTU-24.04 - INSTALLED」に Python・Jupyter が **普通の濃さ** で表示
- [ ] エクスプローラーの見出しが `WORKSPACE [WSL: UBUNTU-24.04]`、中に検証用リポジトリ
- [ ] ターミナルの `pwd` が `/home/<ユーザー名>/workspace`
- [ ] 右下のインタープリター表示が `<リポジトリ名> (3.12.x)`（`.venv`）
- [ ] ▷ 実行時のコマンド先頭が `.../<リポジトリ名>/.venv/bin/python`
- [ ] `uv run jupyter --version` が表示され、`pyproject.toml` の `dev` に `jupyter`
- [ ] Notebook のカーネルが `.venv`、セル 1 のパスが `.venv/bin/python`、セル 2 で NumPy が動く
- [ ] `pyproject.toml` と `uv.lock` をコミットし、`git push origin setup-verification`

### 報告用スクリーンショット
- 拡張機能の画面（`@installed`。WSL 側の欄も見えるように）
- 左下の `WSL: Ubuntu-24.04` と Ubuntu のターミナル
- エクスプローラーの `WORKSPACE [WSL: UBUNTU-24.04]` とターミナルの `pwd`
- 右下のインタープリター表示と、▷ 実行時のコマンド・結果
- Notebook 右上のカーネル表示と、2 つのセルの実行結果

> ⚠ スクリーンショットや Notebook の出力に、ユーザー名・個人のメールアドレス・秘密情報が写り込んでいないか確認する。

### 報告書に書くトラブル（例）
| 事象 | 原因 | 対処 | 学び |
|---|---|---|---|
| `Python: Select Interpreter` が出ない | WSL 側の Python・Jupyter 拡張機能が無効（薄く表示） | 有効化して再読み込み | 拡張機能は WSL 側で動いているかを確認する |
| `.venv` が一覧に見当たらない | uv の `.venv` がプロジェクト名・`(uv)` で表示される | パスで判断・パス直接入力。▷ 実行時のパスで確認 | 表示名ではなく実際のパスで判断する |
| 右下にインタープリターが出ない | 表示設定・`{ }` 内にまとめられている | `{ }` から確認、▷ で実行して確認 | 表示より実際の動作で確認する |
| ターミナルに `(<リポジトリ名>)` が付いた | Python 拡張機能が `.venv` を自動で有効化 | 問題なしと判断（`which python` で確認） | 仮想環境の有効化表示の意味を理解する |
| Notebook で `sys` の属性エラー | 入力ミスまたはカーネルの状態 | 貼り付け直し・Restart → Run All | Notebook はカーネルの状態が残る |

### 実務で身に付けたい習慣（この章で追加されたもの）
| 習慣 | 理由 |
|---|---|
| **作業前に左下で接続先を確認** | Windows / WSL の取り違えを防ぐ |
| **拡張機能は信頼できる発行元のものだけ** | 拡張機能はファイルやコマンドにアクセスできる |
| **出どころ不明のフォルダは制限モードで開く** | 自動実行される設定・タスクから守る |
| **インタープリターとカーネルを両方 `.venv` にそろえる** | VS Code・ターミナル・Notebook で結果をそろえる |
| **表示が想定と違ったら、実行してパスで確認** | 表示名は環境やバージョンで変わる |
| **Notebook は出力を消してからコミット** | 個人情報・容量・差分の読みやすさ |
| **「実験は Notebook、本番は `.py`」** | テストしやすく再現性のあるコードにする |
| **Notebook がおかしいときは Restart → Run All** | カーネルに残った状態の影響をなくす |
