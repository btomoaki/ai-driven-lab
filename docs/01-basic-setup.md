# 自律開発環境構築ガイド (Cline + Gemini 2.0 Flash via Google AI Studio)

このガイドでは、Visual Studio Code (VS Code) の拡張機能である **Cline** と、Google Cloud の強力な AI モデル **Gemini 2.0 Flash** を連携させ、自律的な開発環境を構築する手順を解説します。

## 概要

構築する環境では、開発者が自然言語で指示（プロンプト）を与えるだけで、AIエージェントであるClineがファイルの作成・編集、コマンド実行などを自律的に行います。 これにより、コーディング、デバッグ、リファクタリングといった開発タスクを大幅に効率化できます。

*   **リポジトリ:** `ai-driven-lab` (ローカル開発環境)
*   **AIエージェント:** `Cline` (VS Code拡張機能)
*   **AIモデル:** `Gemini 2.0 Flash`
*   **実行基盤:** `Google AI Studio (無料枠利用)`

## アーキテクチャ図

```mermaid
graph TD
    User((Developer))
    
    subgraph Local["Local Machine"]
        subgraph VSCode["VS Code"]
            Cline["Cline<br>(AI Agent)"]
        end
        Files[("Project Files<br>(Go, Dockerfile)")]
        Term[("Terminal<br>(Go, Docker)")]
    end
    
    subgraph Cloud["Google Cloud"]
        Gemini["Gemini 2.0 Flash<br>(via Google AI Studio)"]
    end

    User -->|Prompt / Instruction| Cline
    Cline <-->|API Request / Response| Gemini
    
    Cline -->|Create / Edit| Files
    Cline -->|Execute Commands| Term
```

## 前提条件

以下のツールとアカウントが準備されていることを前提とします。

*   **アカウント:**
    *   GitHub アカウント
    *   Google Cloud アカウント
*   **ツール:**
    *   Git
    *   Visual Studio Code
    *   Go言語 (Go)
    *   Docker
    *   WSL (Windowsユーザーの場合)

---

## Step 1: Google AI Studio の API キー取得

Google の Gemini モデルを無料で利用するために、Google AI Studio で API キーを取得します。
※ 教育用・検証用として、無料枠の範囲内で利用可能です。

1.  **Google AI Studio にアクセス**
    ブラウザで Google AI Studio を開きます。

2.  **ログイン**
    Google アカウントでログインします。

3.  **API キーの作成**
    画面左下の **"Get API key"** ボタンをクリックします。
    **"Create API key"** をクリックし、**"Create API key in new project"** を選択します。

4.  **キーのコピー**
    生成された API キーをコピーして、安全な場所に控えておきます（次のステップで使用します）。

---

## Step 2: GitHub リポジトリの準備

作業ディレクトリとして、指定のGitHubリポジトリをローカルにクローンします。

```bash
git clone https://github.com/<あなたのGitHubユーザー名>/ai-driven-lab.git
cd ai-driven-lab
```

---

## Step 3: Cline のインストールと設定

VS Code上でClineをセットアップし、Gemini 2.0 Flashに接続します。

### 1. Cline のインストール

1.  VS Codeを起動します。
2.  左のアクティビティバーから **拡張機能** (Extensions) ビューを開きます。
3.  検索ボックスに `Cline` と入力し、公式の拡張機能を見つけて **インストール (Install)** します。

### 2. プロジェクトを開く

VS Codeで、先ほどクローンした `ai-driven-lab` フォルダを開きます。
`ファイル (File)` > `フォルダを開く... (Open Folder...)`

### 3. Cline の設定

ClineがGoogle Cloud上のGemini 2.0 Flashモデルを使用するように設定します。

1.  VS Codeのアクティビティバーから **Cline** のアイコンをクリックします。
2.  設定画面が表示されます（表示されない場合は、歯車アイコンをクリックして設定を開きます）。
    *   ※初回起動時に「Bring my own API key」等のボタンが表示される場合は、それをクリックして設定画面に進んでください。
3.  **API Provider** の選択肢から **Google Gemini** を選択します。
4.  以下の項目を入力します。
    *   **API Key:** 先ほど取得した API キー (`AIza` から始まる文字列) を貼り付けます。
    *   **Model:** `gemini-2.0-flash` を選択します。
    *   **Use different models for Plan and Act models:** チェックボックスを **オフ** にします（PlanとActで同じモデルを使用するため）。
5.  設定を完了（Continue）します。

---

## Step 4: 動作確認（チュートリアル）

セットアップが完了しました。以下の手順で、AIエージェント（Cline）と開発ツール（Go, Docker）が正しく動作するか確認します。

1.  VS Codeのアクティビティバーから **Cline** のアイコンをクリックして、チャットパネルを開きます。
2.  チャット入力欄に、実行したいタスクを自然言語で入力します。

### 実行例

#### 例1: Goモジュールの初期化と "Hello, World!"

Goプロジェクトを開始するためにモジュールを初期化し、最初のスクリプトを作成します。

**プロンプト:**
> サブディレクトリ `01-basic-setup/01_hello` を作成してその中で作業してください。
> モジュール名 `ai-driven-lab/01-basic-setup/01_hello` でGoモジュールを初期化してください。その後、`main.go` を作成し、「Hello, AI Driven Lab!」と表示するコードを書いて実行してください。

Clineはタスクの実行計画を提示し、あなたの承認を得ながらファイルの作成や編集を行います。

#### 例2: 簡単なWebサーバーの構築

より複雑なタスクも実行できます。WSL環境などでもブラウザからアクセスできるように、`0.0.0.0` でリッスンする必要がありますが、`.clinerules` にルールを追加したため、プロンプトでは単に「ポート8080」と指定するだけで自動的に適用されます。

**プロンプト:**
> サブディレクトリ `01-basic-setup/02_web_server` を作成してその中で作業してください。
> Go言語の標準ライブラリ net/http を使って、ルートURLにアクセスすると「Welcome to ai-driven-lab」と表示するWebサーバーを構築してください。ポート8080でリッスンし、実行方法を README.md に記載してください。

Clineは、複数のファイル（main.go, README.md）を作成・編集し、必要であればターミナルコマンド（例: go run main.go）の実行も提案します。

#### 例3: Docker環境での実行

作成したアプリケーションをコンテナ化して実行することも可能です。

**プロンプト:**
> サブディレクトリ `01-basic-setup/03_docker_server` を作成してその中で作業してください。
> まず、モジュール名 `ai-driven-lab/01-basic-setup/03_docker_server` でGoモジュールを初期化してください。
> Go言語の標準ライブラリ net/http を使って、ルートURLにアクセスすると「Welcome to ai-driven-lab」と表示するWebサーバーを構築してください。マルチステージビルドを採用した `Dockerfile` を作成し、ポート8080でリッスンするように設定してください。また、Dockerイメージのビルドとコンテナの起動コマンドを README.md に追記してください。

Clineは `Dockerfile` を作成し、`README.md` に手順を追加します。

---

## 費用と制限について

本ガイドの手順（Google AI Studio）では、**無料プラン（Free Tier）** を利用します。

*   **費用:** **0円**（クレジットカード登録不要で利用できます）。
*   **課金:** 無料枠を超えても自動的に課金されることはありません（リクエストが一時的に制限されるだけです）。
*   **制限:** 1分間に15リクエスト (15 RPM) などのレートリミットがあります。検証や個人の開発には十分な量です。
*   **データ:** 無料枠の入力データは、Googleによるモデルの改善に使用される可能性があります。機密情報（パスワードや個人情報）は入力しないようにしてください。

---

## 機密情報の扱いについて（重要）

開発が進むと、APIキーやデータベースのパスワードなどの機密情報を扱う場面が出てきます。
無料枠のAIモデルを利用しているため、以下の点に注意してください。

1.  **プロンプトに機密情報を含めない:**
    *   ❌ 「パスワードは `MySecretPass123` でDBに接続するコードを書いて」
    *   ⭕ 「環境変数 `DB_PASSWORD` からパスワードを読み込んでDBに接続するコードを書いて」

2.  **環境変数の利用:**
    *   コード内にパスワードを直接書き込む（ハードコーディング）のは避け、`.env` ファイルや環境変数を利用するようにAIに指示してください。
    *   `.env` ファイルは `.gitignore` に追加し、リポジトリにコミットされないようにします。

---

## おわりに

以上で、Gemini 2.0 Flashを搭載した自律開発環境の構築は完了です。
この環境を活用することで、アイデアを素早く形にしたり、面倒な定型作業を自動化したりと、開発の可能性が大きく広がります。様々なプロンプトを試し、AIとのペアプログラミングを体験してみてください。