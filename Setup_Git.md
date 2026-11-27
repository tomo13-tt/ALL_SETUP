# 開発環境構築 & Git / GitHub 基本 手順まとめ

> 12月からの現場参画に向けた環境構築演習の振り返り資料です。
> **「何をするか」だけでなく「なぜするか（実務での理由）」と「つまずいたポイント」** をまとめています。
> 上から順に進めれば、同じ環境をもう一度ゼロから作れるようにしています。

---

## 目次

0. [前提条件とこの資料の読み方](#0-前提条件とこの資料の読み方)
1. [Windows の更新確認](#1-windows-の更新確認)
2. [WSL 2 と Ubuntu 24.04 LTS のインストール](#2-wsl-2-と-ubuntu-2404-lts-のインストール)
3. [workspace ディレクトリの作成](#3-workspace-ディレクトリの作成)
4. [Git のユーザー名・メールアドレス設定](#4-git-のユーザー名メールアドレス設定)
5. [SSH キーペアの作成と GitHub への登録](#5-ssh-キーペアの作成と-github-への登録)
6. [Private リポジトリの clone 〜 ブランチ作成 〜 commit 〜 push](#6-private-リポジトリの-clone--ブランチ作成--commit--push)
7. [トラブル事例と対処法（実際に起きたもの）](#7-トラブル事例と対処法実際に起きたもの)
8. [用語・概念の整理](#8-用語概念の整理)
9. [実務で身に付けたい習慣](#9-実務で身に付けたい習慣)
10. [完了チェックリスト・報告用の証拠](#10-完了チェックリスト報告用の証拠)

---

## 0. 前提条件とこの資料の読み方

### 演習の前提条件
1. Windows 11 を使用する。
2. ソフトウェアのインストールに必要な権限は付与されているとする。
3. GitHub アカウントは作成済みであり、サインインできる（**個人の GitHub アカウントを使用**）。
4. ユーザー名、メールアドレス、リポジトリ名など、個人や環境によって異なる値は自分の環境に合わせる。

### 方針
- **既存のものが使えるなら使う**（GitHub アカウント、Ubuntu に最初から入っている Git など）。
- **PC ごとに作るべきものは新しく作る**（Ubuntu のユーザー、SSH キーペア）。

### 表記のルール
| 表記 | 意味 |
|---|---|
| `PowerShell` と書かれたコマンド | Windows 側で実行（行頭が `PS C:\Users\...>`） |
| `bash` と書かれたコマンド | Ubuntu（WSL）側で実行（行頭が `ユーザー名@PC名:~$`） |
| `<ユーザー名>` など `< >` で囲んだ部分 | 自分の値に置き換える（`< >` は入力しない） |

> ⚠ **よくあるミス**：`wsl` は Windows 側のコマンドです。Ubuntu の中で実行すると「command not found」になります。

---

## 1. Windows の更新確認

### なぜやるのか
WSL 2 や GPU ドライバー、CUDA などは **Windows のビルドが新しいことを前提** にしています。最初に OS を最新にしておくと、後のトラブルが減ります。

### 1-1. 現在のバージョンを確認する
- `Win + R` → `winver` → Enter
  - 例：「Windows 11 バージョン 24H2（OS ビルド 26100.xxxx）」
- または「設定」→「システム」→「バージョン情報」

PowerShell で確認する場合：
```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
```

### 1-2. 更新履歴を確認する
- 「設定」→「Windows Update」→「更新の履歴」

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10
```

### 1-3. 更新を適用する
1. 作業中のファイルを保存し、**ノート PC は AC アダプターを接続**する。
2. 「設定」→「Windows Update」→「更新プログラムのチェック」。
3. **すべての項目が「再起動が必要です」になるまで待ってから** 再起動する。
   - 途中で再起動すると、残りの更新がやり直しになり、再起動の回数が増える。
4. 再起動後、もう一度「更新プログラムのチェック」。**「最新の状態です」になるまで繰り返す**。

### 注意点
- **更新中・再起動中に電源を切らない**（「電源を切らないでください」の画面では特に）。
- セキュリティ更新は時間がかかることがある（10〜30 分、溜まっていると 1 時間以上）。
  - 進んでいるかは、タスクマネージャーで「Windows Modules Installer Worker / TiWorker.exe」が CPU やディスクを使っているかで判断する。

### トラブル：再起動後、ログイン画面で入力欄が出ず反応しない
上から順に試す：
1. **5〜10 分待つ**（更新の後処理中のことがある）
2. `Space` / `Enter` を押す
3. `Win + Ctrl + Shift + B`（画面表示のリセット）
4. `Ctrl + Alt + Delete` → 再起動
5. USB 機器・外部モニターなどを外す
6. 15 分以上反応がなければ、電源ボタン長押しで強制再起動
7. それでもダメなら回復環境（「更新プログラムのアンインストール」やセーフモード）
   - ⚠ **貸与 PC の場合、回復環境では BitLocker 回復キーを求められることがある**。ここまで来たら講師・管理者に相談する。

---

## 2. WSL 2 と Ubuntu 24.04 LTS のインストール

### なぜやるのか
機械学習の開発ツールやライブラリの多くは **Linux 前提** です。WSL 2 を使うと、Windows 上で本物の Linux カーネルを動かせます。

### 2-1. 事前確認
- タスクマネージャー →「パフォーマンス」→「CPU」→ **「仮想化：有効」** であること。
  - 「無効」なら BIOS/UEFI で Intel VT-x / AMD-V を有効にする。

### 2-2. インストール（PowerShell）
```powershell
wsl --list --online
```
→ 一覧に `Ubuntu-24.04` があることを確認。

```powershell
wsl --install -d Ubuntu-24.04
```
- Microsoft Store が使えない環境では：
```powershell
wsl --install --web-download -d Ubuntu-24.04
```
- 「再起動してください」と出たら PC を再起動する。

### 管理者権限は必要か？
| 操作 | 管理者権限 |
|---|---|
| `wsl --list --online` / `wsl -l -v` | 不要 |
| `wsl --update` / 修復 | 必要（確認画面が出れば「はい」） |
| `dism.exe ...` | **必須** |
| `wsl --install -d Ubuntu-24.04` | 推奨 |

> ⚠ 会社 PC で「管理者として実行」時に **別の管理者アカウント** を入力する場合、Ubuntu はその管理者アカウント側にインストールされてしまう。
> → **Ubuntu のインストールと初期設定は、普段の自分のアカウントの PowerShell で行う**。

### 2-3. Ubuntu の初期設定
初回起動時に聞かれる：
- **ユーザー名**：小文字の英数字（例：`taro`）。大文字・日本語・スペースは使わない。
- **パスワード**：`sudo` のたびに使う。入力しても画面に何も表示されないのは正常。

> **Ubuntu のユーザーは「この PC の WSL の中だけ」にあるローカルアカウント。**
> 元の自分の PC の Ubuntu アカウントを引き継ぐことはできないので、**新しく作る**。
> 元の PC と同じユーザー名にしておくと、パス（`/home/<ユーザー名>/...`）がそろって便利。

#### 3 つのアカウントの関係（混同しやすい）
| アカウント | どこにあるか | 今回の扱い |
|---|---|---|
| Windows のアカウント | 貸与 PC | 貸与されたものをそのまま使う |
| Ubuntu（WSL）のユーザー | 貸与 PC の WSL の中 | **新しく作る** |
| GitHub アカウント | クラウド | **個人の既存アカウントを使う** |

これらは **互いに独立** しており、名前やパスワードがそろっていなくても問題ない。

### 2-4. 利用できることを確認する
**① WSL 2 で動いているか（PowerShell）**
```powershell
wsl -l -v
```
```
  NAME            STATE           VERSION
* Ubuntu-24.04    Running         2
```
→ **VERSION が 2** なら OK。1 の場合は `wsl --set-version Ubuntu-24.04 2`。

**② Ubuntu のバージョン（bash）**
```bash
lsb_release -a
```
→ `Ubuntu 24.04.x LTS`

```bash
uname -r
```
→ 末尾が `microsoft-standard-WSL2`

**③ パッケージ更新（bash）**：ネットワークと sudo の確認を兼ねる
```bash
sudo apt update && sudo apt upgrade -y
```

### トラブル：「WSL インストールが壊れている可能性があります」
実際に発生し、**修復・更新では直らず、MSI で入れ直して解決** した。

| 順番 | 対処 |
|---|---|
| A | 表示に従って任意のキーを押して修復 |
| B | `wsl --update`（ダメなら `wsl --update --web-download`）→ 再起動 |
| C | 管理者 PowerShell で Windows の機能を有効化 → 再起動 |
| D | **WSL を入れ直す（今回これで解決）** |

**C のコマンド**
```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```
```powershell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

**D の手順**
1. 「設定」→「アプリ」→「インストールされているアプリ」で「Linux」を検索し、
   「Windows Subsystem for Linux」などをアンインストール → 再起動。
2. ブラウザで `github.com/microsoft/WSL/releases` を開く。
3. 緑色の **「Latest」** ラベルのリリースを選ぶ（「Pre-release」は試験版なので使わない）。
4. 説明文の下の **「Assets」**（閉じていればクリックして開く）から **`wsl.x.x.x.0.x64.msi`** をダウンロード。
   - ARM の PC なら `arm64.msi`（「設定」→「システム」→「バージョン情報」→「システムの種類」で確認）
   - 「Source code」は使わない
5. ダブルクリックでインストール → 再起動。
6. `wsl --version` が表示されれば OK。その後 2-2 に戻る。

GitHub を使わない代替手段：
```powershell
winget install --id Microsoft.WSL --source winget
```

#### その他のよくあるエラー
| エラー | 原因 | 対処 |
|---|---|---|
| `0x80370102` | 仮想化が無効 | BIOS で有効化 |
| `0x800701bc` | カーネルが古い | `wsl --update` |
| `0x8007019e` | WSL 機能が無効 | `wsl --install` → 再起動 |
| PowerShell で `wsl` が見つからない | インストール直後 | PowerShell を開き直す / 再起動 |

### 補足
- 作業ファイルは **Ubuntu 側（`~/` 以下）に置く**。`/mnt/c`（Windows 側）は遅い。
- GPU（CUDA）を使う場合、**NVIDIA ドライバーは Windows 側に入れるだけ**。WSL 内に Linux 用ドライバーは入れない。
- WSL を完全停止したいとき：`wsl --shutdown`（PowerShell）

---

## 3. workspace ディレクトリの作成

### なぜやるのか
作業場所を 1 か所に決めて、**リポジトリをその中に並べる** のが実務の一般的な運用。どこに何があるか迷わなくなる。

```bash
cd ~
```
```bash
mkdir -p ~/workspace
```
確認：
```bash
ls -ld ~/workspace
```
```bash
cd ~/workspace && pwd
```
→ `/home/<ユーザー名>/workspace`

### 注意点
- 「WSL のホームディレクトリ」＝ **Ubuntu の `/home/<ユーザー名>`（`~`）**。Windows の `C:\Users\...` ではない。
- `/mnt/c/...` の下に作らない（遅い）。
- `sudo mkdir` は使わない（所有者が root になり、書き込めなくなる）。
- Windows のエクスプローラーで開く：`explorer.exe ~/workspace`

---

## 4. Git のユーザー名・メールアドレス設定

### なぜやるのか
Git は **コミットごとに「誰が作ったか」を記録** する。GitHub はこのメールアドレスでコミットとアカウントをひも付ける。

### 4-1. Git が入っているか確認
```bash
git --version
```
- 表示されれば **インストール不要**（Ubuntu 24.04 には最初から入っていることが多い）。
- 「command not found」の場合のみ：
```bash
sudo apt update && sudo apt install -y git
```

### 4-2. GitHub で情報を確認（ブラウザ）
- **ユーザー名**：プロフィール URL `github.com/<ユーザー名>`
- **メールアドレス**：「Settings」→「Emails」に表示される **noreply アドレス**
  ```
  <数字のID>+<ユーザー名>@users.noreply.github.com
  ```
  - **`+` も数字も含めて丸ごとコピー** する（数字はアカウント ID。消すとひも付かない）。

#### なぜ noreply アドレスなのか
| 理由 | 説明 |
|---|---|
| プライバシー保護 | コミットのメールアドレスは公開リポジトリでは **誰でも見られる**。一度 push すると消すのが大変。スパムや個人特定のリスクがある |
| アカウントとはきちんとひも付く | GitHub 発行のアドレスなので、アイコンや草も正しく表示される |
| push が拒否されない | 「Block command line pushes that expose my email」がオンだと、普通のアドレスでは push が拒否される |

> 普通のアドレスでも動作はする。現場では **会社のメールアドレスを指定されることが多い** ので、その場合は指示に従う。
> リポジトリごとに変えたい場合は `--global` を付けずに `git config user.email ...`。

### 4-3. 設定
```bash
git config --global user.name "<GitHubのユーザー名>"
```
```bash
git config --global user.email "<noreplyアドレス>"
```
```bash
git config --global init.defaultBranch main
```
（最後の 1 行は任意。新規リポジトリのブランチ名を GitHub に合わせて `main` にする）

### 4-4. 確認
```bash
git config --global --list
```
```
user.name=<GitHubのユーザー名>
user.email=<noreplyアドレス>
```

> `fatal: unable to read config file '~/.gitconfig'` と出たら、**まだ一度も設定していない** という意味（エラーではない）。4-3 を実行する。

### コミットメッセージのエディタについて
- Ubuntu では `git commit`（`-m` なし）で開くエディタが **nano**。Vim の `Esc` → `:wq` は使えない。
- **nano の保存・終了**：`Ctrl + X` → `Y` → `Enter`
- **コミットをやめる**：`Ctrl + X` → `N`
- Vim に変えたい場合：
```bash
git config --global core.editor vim
```
- 実務では短いメッセージなら `-m` でエディタを開かずにコミットするのが一般的：
```bash
git commit -m "READMEに説明を追加"
```

---

## 5. SSH キーペアの作成と GitHub への登録

### なぜやるのか
- `git push` などで GitHub に接続するには **本人確認** が必要。
- GitHub は 2021 年から **Git 操作でのパスワード認証を廃止**。トークン（HTTPS）か SSH キーが必須。
- 実務では、開発者 PC からは **安全で毎回の入力が不要な SSH** を使うのが一般的。

### 5-1. キーペアとは
`ssh-keygen` を 1 回実行すると、**2 つで 1 組の鍵が同時に作られる**。

| | 秘密鍵 | 公開鍵 |
|---|---|---|
| ファイル | `~/.ssh/id_ed25519` | `~/.ssh/id_ed25519.pub` |
| 置き場所 | **自分の PC だけ** | GitHub に登録 |
| 見せてよいか | ❌ **絶対ダメ** | ⭕ 大丈夫 |
| 例え | 南京錠を開ける **鍵** | **南京錠** |

- 公開鍵で出された「問題」に正しく答えられるのは、ペアの秘密鍵だけ → GitHub は本人と判断できる。
- **接続時に秘密鍵そのものはネットワークに流れない**（「鍵を見せる」のではなく「鍵で開けてみせる」）。
- 公開鍵から秘密鍵を割り出すことは事実上不可能。
- 片方を作り直すと、もう片方は使えなくなる。**必ずセット** で扱う。

### 5-2. パスフレーズとは
- **自分で新しく決める、秘密鍵ファイルを守る合言葉**。
  - ❌ GitHub のパスワードではない ❌ Ubuntu のパスワードでもない
- 例え：秘密鍵ファイル＝**金庫**、パスフレーズ＝**金庫のダイヤル番号**、秘密鍵＝金庫の中の **本物の鍵**。
- パスフレーズを入力すると、SSH プログラムがメモリ上で秘密鍵を取り出して使う（画面には表示されない）。
- パスフレーズは秘密鍵に「近いもの」ではない。**ファイルがなければパスフレーズだけでは何もできない**。

| 持っているもの | 使えるか |
|---|---|
| ファイルだけ | ❌（パスフレーズを設定していれば） |
| パスフレーズだけ | ❌ |
| ファイル＋パスフレーズ | ⭕ |

- 決め方：単語を組み合わせた長めの文（例の形：`blue-coffee-train-2026`）、他と使い回さない。
- ⚠ **忘れたら復旧不可**。キーペアを作り直して GitHub に登録し直すことになる。

### 5-3. 方針
| 項目 | 新規 / 既存 | 理由 |
|---|---|---|
| GitHub アカウント | 既存 | 前提条件 3 |
| SSH キーペア | **この PC で新規作成** | **秘密鍵は 1 台の PC に 1 つが原則**。使い回すと漏れたときに全 PC が危険になり、原因 PC も特定できない |
| 元の PC で登録済みのキー | そのまま残す | 1 アカウントに複数登録できる。消すと元の PC から接続できなくなる |

### 5-4. 手順

**① 既存のキーがないか確認**（上書き事故防止）
```bash
ls -la ~/.ssh
```
→ `id_ed25519` がなければ次へ。あれば **上書きしない**。

**② キーペアを作成**
```bash
ssh-keygen -t ed25519 -C "<noreplyアドレス>"
```
- 保存先 → **何も入力せず Enter**（SSH が自動で探す標準の場所）
- パスフレーズ → 入力（2 回）

| オプション | 理由 |
|---|---|
| `-t ed25519` | 現在推奨の方式。RSA より短く高速で安全。GitHub 公式も推奨 |
| `-C "..."` | 公開鍵末尾のコメント。後で「誰のどのキーか」を見分けるため |

確認：
```bash
ls -l ~/.ssh
```
→ `id_ed25519`（秘密鍵）と `id_ed25519.pub`（公開鍵）がある。

**③ 公開鍵をクリップボードにコピー**
```bash
cat ~/.ssh/id_ed25519.pub | clip.exe
```
- マウス選択だと欠けたり改行が混ざったりしやすいので `clip.exe` が確実。
- ⚠ **必ず `.pub` が付いているか確認**。付け忘れると秘密鍵をコピーしてしまう。

**④ GitHub に登録（ブラウザ）**
「Settings」→「SSH and GPG keys」→「New SSH key」

| 項目 | 入力 | 理由 |
|---|---|---|
| Title | 例：`Lent-PC WSL Ubuntu-24.04` | **PC 返却・紛失時にどのキーを消すか分かるように** |
| Key type | `Authentication Key` | 接続の認証に使うため（`Signing Key` はコミット署名用） |
| Key | `Ctrl + V` で貼り付け | `ssh-ed25519 AAAA...` で始まることを目視確認 |

**⑤ 接続確認**
```bash
ssh -T git@github.com
```
初回のみ確認が出る：
```
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```
- フィンガープリントが **GitHub 公式の値と一致** することを確認してから `yes`（`y` ではなく最後まで入力）。
  - 偽サーバー（なりすまし・中間者攻撃）を見分けるため。何も考えずに `yes` は悪い習慣。
  - 公式値は GitHub Docs「GitHub's SSH key fingerprints」で確認できる。
- 成功時：
```
Hi <ユーザー名>! You've successfully authenticated, but GitHub does not provide shell access.
```
→ 「shell access は提供しない」はエラーではない。

### 5-5. 登録したキーと PC のキーが同じか照合する
```bash
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```
→ 表示された `SHA256:...` と、GitHub の「SSH and GPG keys」の一覧に表示される `SHA256:...` が一致すれば同じキー。

公開鍵の中身を GitHub 側から見る方法（誰でも見られる URL。公開鍵なので問題ない）：
```
https://github.com/<ユーザー名>.keys
```

### 5-6. 秘密鍵の扱い（重要）
**「中身を知らないから漏れようがない」は誤り。** 秘密鍵は **ファイル** なので、中身を知らなくてもファイルごと外に出てしまう。

| 実際に起きる漏えい例 |
|---|
| `cat ~/.ssh/id_ed25519`（`.pub` 付け忘れ）で表示してコピー・貼り付け |
| `git add .` でリポジトリ内に紛れ込んだ鍵をコミットして push |
| ホームフォルダごとバックアップ・共有フォルダにコピー |
| ターミナル画面のスクリーンショットに写り込む |
| マルウェア感染（ファイル名と場所が世界共通なので狙われやすい） |

- **一番守るべきは秘密鍵のファイル**。パスフレーズはファイルが盗まれたときの最後の防御。
- GitHub の「SSH keys」欄には **公開鍵形式しか登録できない**（秘密鍵を貼ると「Key is invalid」で拒否される）。
- 自分のリポジトリに漏れていないか確認：GitHub 検索で `BEGIN OPENSSH PRIVATE KEY user:<ユーザー名>`
- 秘密鍵の権限確認：
```bash
ls -l ~/.ssh/id_ed25519
```
→ `-rw-------`（自分だけ読み書き可）なら OK。

#### 秘密鍵が漏れた（漏れたかもしれない）ときの対応
1. **すぐに GitHub の「SSH keys」から該当キーを削除**（最優先。Git は履歴が残るので、ファイル削除より鍵の無効化が先）
2. 新しいキーペアを作成して公開鍵を登録
3. 漏れた場所から削除
4. 現場では **すぐに上司・セキュリティ担当へ報告**

> 実務の原則：**「漏れたかもしれない鍵は、漏れたものとして作り直す」**

### 5-7. 秘密鍵が関わった操作の整理
| 操作 | 秘密鍵との関わり | 外に出たか |
|---|---|---|
| `ssh-keygen` | 作成・パスフレーズで暗号化 | ❌ |
| `ls -l ~/.ssh` | ファイル名を見ただけ | ❌ |
| `cat ... .pub \| clip.exe` | 公開鍵のみ | — |
| GitHub 登録 | 公開鍵のみ | — |
| `ssh -T git@github.com` | **秘密鍵を使って本人確認**（送信はしない） | ❌ |
| `ssh-keygen -lf ... .pub` | 公開鍵のみ | — |

### 5-8. ファイル名について
- `id_ed25519` / `id_ed25519.pub` は **Ed25519 で標準の保存先に作った人なら世界中で同じ名前**。
- 同じなのは名前だけで、**中身は毎回ランダムに生成され、他人と同じになることは事実上ない**。
- だから **キーはファイル名ではなく、フィンガープリント・コメント・GitHub の Title で見分ける**。
- 方式ごとの標準名：`id_ed25519`（推奨）、`id_rsa`、`id_ecdsa`。
- 用途別に分けたい場合（個人用・会社用など）は `-f ~/.ssh/id_ed25519_work` のように名前を付け、`~/.ssh/config` で接続先ごとに指定する。

### 5-9. トラブル
| 表示・症状 | 原因と対処 |
|---|---|
| `Key is invalid. You must supply a key in OpenSSH public key format` | 貼り付け内容が公開鍵になっていない。`cat ~/.ssh/id_ed25519.pub` が `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5...` で始まるか確認し、Key 入力欄を **空にしてから** 貼り直す。**秘密鍵（`-----BEGIN OPENSSH PRIVATE KEY-----`）を貼っていたら作り直す** |
| `Permission denied (publickey)` | 登録した公開鍵と PC の秘密鍵がペアでない → 5-5 で照合 |
| `Connection timed out`（ポート 22） | 社内ネットワークで 22 番が塞がれている可能性。443 番経由の設定が必要 |
| GitHub で「Never used」のまま | 表示の更新が遅れるだけのことがある。**`ssh -T` で `Hi <ユーザー名>!` が出て、フィンガープリントが一致していれば完了**。判断は `ssh -T` の結果で行う |

> 「Key 欄を削除」とは、**New SSH key 画面の Key 入力欄の中身を消す** という意味。登録済み一覧のキーは消さない。

---

## 6. Private リポジトリの clone 〜 ブランチ作成 〜 commit 〜 push

### 演習の手順
1. GitHub への SSH 接続を確認し、検証用の Private リポジトリ（自分で作成）を workspace 内へ SSH URL で clone する。
2. 作業用の `setup-verification` ブランチを作成する。
3. セットアップ資料 `dist.zip` を展開し、収録ファイルを workspace へコピーして内容を確認する。
4. セットアップ資料のファイルを検証用リポジトリへ追加してコミットする。
5. `setup-verification` ブランチを GitHub へ push し、リモートブランチが作成されたことを確認する。

### この演習の意図
| ポイント | 理由 |
|---|---|
| **Private** リポジトリを使う | Public は認証なしでも clone できてしまう。Private なら **SSH キーが正しく動いていないと clone できない** ので確実な検証になる |
| **SSH URL** を使う | HTTPS URL だとトークン認証になり、SSH キーの確認にならない |
| **作業用ブランチ** でコミットする | 実務の基本：**main に直接コミットせず、ブランチで作業 → 後でプルリクエストで取り込む** |

### 期待される最終状態
| 場所 | 中身 |
|---|---|
| main（ローカル・GitHub） | README.md だけ |
| setup-verification（ローカル・GitHub） | README.md ＋ セットアップ資料 |

> ブランチを切り替えると、**同じフォルダの中身が、そのブランチの内容に切り替わる**。
> main にいるとき資料が見えないのは **正しい状態**。

### 6-1. SSH 接続を確認
```bash
ssh -T git@github.com
```
→ 作業前に接続できる状態か確認する（失敗するなら clone も失敗するので切り分けやすい）。

### 6-2. Private リポジトリを作成（GitHub）
「+」→「New repository」

| 項目 | 設定 | 理由 |
|---|---|---|
| Owner | 自分の個人アカウント | 前提条件 3 |
| Repository name | 例：`ssh-clone-test` | 検証用と分かる名前 |
| 公開範囲 | **Private** | 認証が必要な状態で確認するため |
| Add a README file | **オン** | 空リポジトリだと clone 時に警告が出て、中身が届いたか確認しにくい |

### 6-3. SSH URL をコピー
「<> Code」→「Local」→ **「SSH」** タブ（HTTPS が選ばれていることが多いので注意）
```
git@github.com:<ユーザー名>/<リポジトリ名>.git
```
- `git@github.com:` で始まる → **SSH URL**
- `https://github.com/` で始まる → HTTPS URL

### 6-4. workspace に clone
```bash
cd ~/workspace
```
```bash
git clone git@github.com:<ユーザー名>/<リポジトリ名>.git
```
→ `git clone` は **今いるディレクトリの中に** フォルダを作る。**先に `cd ~/workspace` を忘れない**。

確認：
```bash
cd ~/workspace/<リポジトリ名> && pwd
```
```bash
ls -la
```
→ `README.md` と `.git` がある。
```bash
git remote -v
```
→ `origin  git@github.com:<ユーザー名>/<リポジトリ名>.git (fetch/push)` なら SSH で clone できている。
（「push できない」トラブルのとき最初に見るコマンド）

### 6-5. 作業用ブランチを作成して切り替える
```bash
git switch -c setup-verification
```
```bash
git branch
```
→ `* setup-verification`（`*` が今いるブランチ）

> ⚠ **ファイルを追加する前に、必ず作業用ブランチに切り替えておく。**
> main にいるままコミットしたことが、後述のトラブルの原因になった。

### 6-6. dist.zip を展開して内容を確認
Windows 側のファイルは `/mnt/c/` から参照できる。
```bash
sudo apt install -y unzip
```
（`unzip` が入っていない場合のみ）

```bash
mkdir -p ~/workspace/dist-check
```
```bash
unzip /mnt/c/Users/<Windowsのユーザー名>/Desktop/dist.zip -d ~/workspace/dist-check
```
```bash
ls -la ~/workspace/dist-check
```
→ 中身を確認してから、必要なファイルをリポジトリへコピー：
```bash
cp -r ~/workspace/dist-check/<必要なファイルやフォルダ> ~/workspace/<リポジトリ名>/
```

> 手順 3 は「workspace へコピー」、手順 4 は「リポジトリへ追加」と書き分けられている。
> いったん workspace で中身を確認 → リポジトリに入れる、という流れが無難。厳密な評価がある場合は講師に意図を確認する。

#### エクスプローラーでコピーした場合の注意
Windows から WSL にコピーすると **`<ファイル名>:Zone.Identifier`** という不要ファイルができることがある。コミットしないよう削除：
```bash
find . -name "*:Zone.Identifier" -delete
```

### 6-7. コミット
```bash
cd ~/workspace/<リポジトリ名>
```
```bash
git branch
```
→ **`* setup-verification` であることを必ず確認**。
```bash
git status
```
→ 追加されるファイルを確認（`.zip` 本体や `Zone.Identifier`、秘密鍵などが混ざっていないか）。
```bash
git add <追加するファイルやフォルダ>
```
```bash
git commit -m "セットアップ資料を追加"
```

### 6-8. push とリモートブランチの確認
```bash
git push -u origin setup-verification
```
- **ブランチ名を明示** する。
- `-u` で「このブランチは GitHub の setup-verification とつながっている」と記録され、次回から `git push` だけで正しい先に送られる。

確認：
```bash
git branch -a
```
→ `remotes/origin/setup-verification` があれば、リモートブランチが作成されている。
```bash
git log --oneline --all --graph
```
GitHub の画面でも、左上のブランチ選択（「main ▼」）を切り替えて確認：
- main → README.md だけ
- setup-verification → README.md ＋ 資料

---

## 7. トラブル事例と対処法（実際に起きたもの）

### 7-1. リポジトリをホームディレクトリ直下に clone してしまった
**移動すれば OK**（GitHub には影響しない。Git の情報は `.git` フォルダごと移動する）。
```bash
ls -d ~/<リポジトリ名>
```
```bash
mv ~/<リポジトリ名> ~/workspace/
```
```bash
cd ~/workspace/<リポジトリ名> && pwd && git remote -v
```

削除して clone し直す場合：
```bash
rm -rf ~/<リポジトリ名>
```
> ⚠ `rm -rf` は **確認なし・ゴミ箱なしで完全削除**。実行前に `ls` で対象を確認する。
> `rm -rf ~/` や `rm -rf ~ /xxx`（スペース混入）はホームディレクトリ全体を消す。`~/.ssh` も消える。

### 7-2. ブランチを切り替えたらファイルが見えなくなった
| 状況 | 正常か |
|---|---|
| main でコミットし、それより前に作ったブランチに切り替えた | ✅ 正常。そのコミットは main にしかない |
| コミットしていない（untracked）ファイルが消えた | ⚠ 通常は起きない（untracked はどのブランチにも属さず、切り替えても残る）。別フォルダを見ていないか確認 |

確認：
```bash
git log --oneline --all --graph
```
```bash
git status
```

### 7-3. 資料を誤って main に push してしまった（重要）

#### 原因
- **main の上でコミットしていた**。
- push 前に今いるブランチを確認していなかった。
- ブランチにいても `git push origin main` と書くと **ローカルの main** が送られる（`git push` は「今いるブランチ」ではなく **指定したブランチ名** を送る）。

#### ❌ やってはいけない直し方：ファイルを削除してコミット・push
GitHub 画面で削除しても、ローカルで削除して push しても **結果は同じ**。
```
main:  Initial commit → 資料を追加（誤push） → 資料を削除（新コミット）
```
- 誤ったコミットは **履歴に残る**。
- setup-verification の「資料を追加」コミットは main に **取り込み済み → その後削除された** と Git に判断される。
- → 後で setup-verification を main にマージ / プルリクエストしても、**「差分がない」と言われたり、資料が main に入らなかったりする**。

| 操作 | やっていること | 履歴 |
|---|---|---|
| ファイル削除してコミット | 「消した」記録を **追加** | 誤コミットが残る |
| **`git reset --hard` ＋ 強制 push** | 誤コミットの前に **巻き戻す** | 誤コミットが main から消える |

#### ⭕ 推奨の直し方（自分専用リポジトリの場合）
**手順 1：状態確認**
```bash
cd ~/workspace/<リポジトリ名>
```
```bash
git status
```
→ `nothing to commit, working tree clean` を確認。

**手順 2：資料が setup-verification にあることを確保・確認**
```bash
git switch setup-verification
```
```bash
git merge main
```
```bash
git log --oneline
```
→ 資料のコミットがあり、`ls` でファイルも見えること。**なければ先に進まない**。

**手順 3：戻す先のハッシュ値を調べる**
```bash
git log --oneline main
```
→ `Initial commit` の行の先頭 7 文字をメモ。

**手順 4：ローカルの main を巻き戻す**
```bash
git switch main
```
```bash
git reset --hard <Initial commitのハッシュ値>
```
→ `HEAD is now at ... Initial commit`、`ls` で README.md だけ。

**手順 5：GitHub の main を巻き戻す**
```bash
git push --force-with-lease origin main
```
→ `(forced update)` が出れば成功。
- `--force-with-lease`：自分が最後に確認した後に他人が push していない場合だけ上書きする **安全装置付き強制 push**。`--force` より安全。
- `stale info` で拒否 → `git fetch origin` してから再実行。
- `Everything up-to-date` → 手順 4 ができていない。

**手順 6：確認**
```bash
git fetch origin
```
```bash
git log --oneline --all --graph
```
期待する形：
```
* b2c3d4e (origin/setup-verification, setup-verification) セットアップ資料を追加
* a1b2c3d (HEAD -> main, origin/main) Initial commit
```
GitHub も `Ctrl + F5` で再読み込みして確認。

**手順 7：作業用ブランチに戻る**
```bash
git switch setup-verification
```

> 「ブランチは直ったのに main が変わらない」ときは、手順 4・5 が未実行か失敗している。
> `git fetch origin` → `git log --oneline --all --graph` で、`main` と `origin/main` がどこを指しているか確認する。

#### 別の方法：リポジトリごと作り直す
検証用なら、GitHub の リポジトリ「Settings」→「Danger Zone」→「Delete this repository」で削除し、ローカルのフォルダも削除して 6-2 からやり直すのも確実。

#### ⚠ 実務では
- チームのリポジトリの main への **強制 push は原則禁止**（他人の作業を壊す。ブランチ保護で禁止されていることが多い）。
- 実務で誤 push したら **`git revert` で取り消しコミットを作り、すぐ上司・チームに報告**。

### 7-4. GitHub 上で不要なファイルを削除したいとき（通常時）
履歴を戻す必要がない「普通の削除」なら可：
- ファイルを開く →「…」→「Delete file」→「Commit changes」
- フォルダは「…」→「Delete directory」
- その後、ローカルも最新化：
```bash
git switch main
```
```bash
git pull
```

---

## 8. 用語・概念の整理

| 用語 | 意味 |
|---|---|
| WSL 2 | Windows 上で本物の Linux カーネルを動かす仕組み |
| ホームディレクトリ（`~`） | Ubuntu の `/home/<ユーザー名>` |
| リポジトリ | Git で管理されるプロジェクト一式。履歴などは `.git` フォルダに入っている |
| clone | GitHub のリポジトリを手元に丸ごとコピーすること |
| ブランチ | 作業を分けるための別の歴史の流れ。作った時点のコミットから分かれる |
| `origin` | clone 元の GitHub リポジトリにつけられた標準の呼び名 |
| `origin/main` | 手元が最後に確認した GitHub 上の main の位置（`git fetch` で更新） |
| untracked | Git がまだ管理していないファイル。どのブランチにも属さない |
| commit | 変更を履歴として記録すること |
| push | 手元のコミットを GitHub に送ること |
| fetch | GitHub の最新情報を取り込む（作業ファイルは変えない） |
| pull | fetch ＋ 手元への取り込み |
| `reset --hard` | ブランチを指定したコミットまで巻き戻す（未コミットの変更も消えるので注意） |
| `revert` | 指定したコミットを打ち消す新しいコミットを作る（履歴を壊さない） |
| フィンガープリント | 鍵の中身から計算した「指紋」。キーの照合に使う |
| noreply アドレス | GitHub が発行する、公開用のダミーメールアドレス |

---

## 9. 実務で身に付けたい習慣

| 習慣 | 理由 |
|---|---|
| **作る前に今の状態を確認する**（`ls`、`git status`） | 上書き・削除事故を防ぐ |
| **実行したら結果を確認する** | 設定しただけで終わらせない |
| **コミット・push の前に `git branch` で今いるブランチを確認** | main への誤コミット・誤 push を防ぐ |
| **push はブランチ名を明示**（`git push origin <ブランチ名>`） | 意図しないブランチを送らない |
| **`git add .` の前に `git status`** | 不要ファイル・秘密情報の混入を防ぐ |
| **`.pub` が付いているか確認してから公開鍵を扱う** | 秘密鍵の流出を防ぐ |
| `rm -rf` の前に `ls` で対象確認 | 取り返しのつかない削除を防ぐ |
| main に直接コミットしない | ブランチ → プルリクエストが実務の基本 |
| 強制 push は `--force-with-lease` | 他人の変更を消さない |
| トラブルは **事実・原因・対処・再発防止** の形で記録・報告 | ミスより「どう直したか」が評価される |
| 個人 PC のデータを貸与 PC に持ち込まない | 現場のセキュリティルール |

### プロジェクト終了・PC 返却時にやること
- [ ] GitHub の「SSH and GPG keys」から **この PC 用のキー（Title で判別）を削除**
- [ ] 現場のルールに従って PC 内のデータを整理

---

## 10. 完了チェックリスト・報告用の証拠

### 環境構築
- [ ] Windows Update が「最新の状態です」
- [ ] `wsl -l -v` で `Ubuntu-24.04` の VERSION が `2`（PowerShell）
- [ ] `lsb_release -a` で `Ubuntu 24.04.x LTS`
- [ ] `uname -r` の末尾が `microsoft-standard-WSL2`
- [ ] `sudo apt update && sudo apt upgrade -y` がエラーなく完了
- [ ] `~/workspace` が存在（`ls -ld ~/workspace`、`pwd`）

### Git / GitHub
- [ ] `git --version` が表示される
- [ ] `git config --global --list` に `user.name` と `user.email`（noreply）
- [ ] `~/.ssh/id_ed25519` と `id_ed25519.pub` がある（`-rw-------`）
- [ ] GitHub に公開鍵が分かりやすい Title で登録されている
- [ ] `ssh -T git@github.com` で `Hi <ユーザー名>!`
- [ ] `ssh-keygen -lf ~/.ssh/id_ed25519.pub` と GitHub のフィンガープリントが一致
- [ ] Private リポジトリが `~/workspace/<リポジトリ名>` にある
- [ ] `git remote -v` が `git@github.com:...`
- [ ] `setup-verification` ブランチに資料がコミットされている
- [ ] `git branch -a` に `remotes/origin/setup-verification`
- [ ] GitHub 上で main は README.md だけ、setup-verification に資料がある

### 報告用スクリーンショット
- `wsl -l -v`、`lsb_release -a`、`uname -r`
- `git --version`、`git config --global --list`
- GitHub「SSH and GPG keys」画面（Title とフィンガープリント）、`ssh -T git@github.com`
- GitHub のリポジトリ画面（「Private」ラベル）
- `pwd`、`git remote -v`、`git branch -a`、`git log --oneline --all --graph`
- GitHub 上の main / setup-verification それぞれの画面

> ⚠ スクリーンショットに **秘密鍵の中身・パスフレーズ・個人のメールアドレス** が写っていないか確認すること。

### 報告書に書くトラブル（例）
| 事象 | 原因 | 対処 | 再発防止 |
|---|---|---|---|
| WSL インストールが壊れている表示 | WSL 本体の不整合 | アンインストール → GitHub 公式 MSI で再インストール | — |
| リポジトリをホーム直下に clone | `cd ~/workspace` を忘れた | `mv` で workspace へ移動 | clone 前に `pwd` で確認 |
| 資料を main に誤 push | main 上でコミット・push 前に未確認 | 資料コミットを setup-verification に確保後、`reset --hard` ＋ `push --force-with-lease` で main を Initial commit に戻した | push 前に `git branch` 確認、ブランチ名を明示して push |
| GitHub で SSH キーが「Never used」のまま | 表示更新の遅れ | `ssh -T` 成功とフィンガープリント一致で接続を確認 | 判断は表示でなくコマンド結果で行う |
