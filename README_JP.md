# Claude Code と AWS Bedrock セットアップガイド

このガイドでは、VS Code 内の Claude Code がデフォルトの Anthropic クラウドサービスではなく AWS Bedrock を AI プロバイダーとして使用するよう設定する方法を説明します。組織のセキュリティ・コンプライアンス・コスト管理の要件により、すべての AI トラフィックを AWS インフラ経由にする必要がある場合に有用です。

---

## 前提条件

- Amazon Bedrock へのアクセス権限を持つ AWS アカウント
- VS Code がインストール済みであること
- Claude Code 拡張機能がインストール済みであること（未インストールの場合はステップ 2 を参照）

---

## ステップ 1 - AWS Bedrock で Claude モデルを有効化する

AWS コンソールにログインし、Amazon Bedrock に移動して「モデルアクセス (Model access)」を開きます。以下のモデルへのアクセスをリクエストします。

- Claude Sonnet 4.6
- Claude Haiku 4.5

> AWS Bedrock はデフォルトではサードパーティモデルへのアクセスを許可していません。アカウントがモデルを呼び出せるようになるには、事前に明示的なアクセス申請が必要です。このステップを省略すると、モデルへの API 呼び出しはすべてアクセス拒否エラーで失敗します。

承認は通常即時に完了します。ステータスが「アクセス許可済み (Access granted)」と表示されたら次のステップに進めます。

---

## ステップ 2 - Claude Code VS Code 拡張機能をインストールする

VS Code を開き、拡張機能パネル（Ctrl+Shift+X）から「Claude Code」を検索し、Anthropic が公開している拡張機能をインストールします。

> Claude Code 拡張機能は VS Code に Claude Code パネルとコマンドパレットのエントリを追加します。また、ワークスペースレベルの設定ファイル `.vscode/settings.json` を読み込む機能も提供します。これにより、各開発者のグローバル設定を変更することなく Bedrock 接続を構成できます。

---

## ステップ 3 - VS Code のログインプロンプトを無効化する

このプロジェクトに含まれている `.vscode/settings.json` を開き、以下の内容が含まれていることを確認します。

```json
{
    "claudeCode.disableLoginPrompt": true
}
```

> デフォルトでは、Claude Code は VS Code を開くたびにすべてのユーザーに Anthropic アカウントへのログインを促します。AWS Bedrock をプロバイダーとして使用する場合、認証は Anthropic アカウントではなく AWS 認証情報で処理されます。このログインプロンプトはこの構成では不要かつ混乱を招くため、無効化することでプロンプトが表示されなくなり、Bedrock ベースのワークフローのみが使用されるようになります。

このファイルはリポジトリにコミットされているため、チームの全員が手動設定なしに自動でこの設定を受け取ることができます。

---

## ステップ 4 - AWS 認証情報を含むローカル設定ファイルを作成する

プロジェクトルートに `.claude/settings.local.json` ファイルを作成し、以下の内容を記述します。

```json
{
  "env": {
    "CLAUDE_CODE_USE_BEDROCK": "1",
    "AWS_REGION": "us-east-1",
    "AWS_BEARER_TOKEN_BEDROCK": "your-actual-bedrock-api-key"
  }
}
```

`us-east-1` を実際の AWS リージョンに置き換えてください（例：シンガポールの場合は `ap-southeast-1`）。
`your-actual-bedrock-api-key` を実際の AWS Bedrock API キーまたはベアラートークンに置き換えてください。

> Claude Code が Anthropic クラウドではなく Bedrock に接続するために、3 つの情報が必要です。
>
> - `CLAUDE_CODE_USE_BEDROCK=1` は、Claude Code のバックエンドを Anthropic API から AWS Bedrock に切り替えるよう指示します。
> - `AWS_REGION` は Bedrock エンドポイントが存在する AWS リージョンを指定します。Bedrock はリージョナルサービスであるため、間違ったリージョンを指定すると接続エラーが発生します。
> - `AWS_BEARER_TOKEN_BEDROCK` は AWS へのリクエスト認証に使用する認証情報を提供します。

このファイルは `settings.json` ではなく `settings.local.json` という名前にすることで、マシン固有の設定であることを示しています。秘密の認証情報を含むため、バージョン管理から除外されています（ステップ 5 参照）。

---

## ステップ 5 - 認証情報を Git に含めないようにする

このプロジェクトの `.gitignore` ファイルには、すでに以下のエントリが含まれています。

```text
.claude/settings.local.json
```

> `settings.local.json` ファイルには AWS API キーが含まれています。このファイルがコミットされて共有リポジトリにプッシュされると、リポジトリにアクセスできる誰もがキーを読み取り、あなたの費用で AWS API を呼び出すことができてしまいます。Git から除外することで、認証情報は入力されたマシンのみに保持され、誤って外部に漏洩することを防ぎます。

各開発者はそれぞれのローカルマシンで、自分自身の認証情報を使って `settings.local.json` を作成する必要があります。

---

## ステップ 6 - VS Code でプロジェクトを開く

このプロジェクトディレクトリで VS Code を開きます。

```text
code .
```

または、ファイル > フォルダーを開く からこのディレクトリを選択します。

> VS Code はプロジェクトルートで開く必要があります。これにより `.vscode/settings.json` が読み込まれます。サブフォルダーや親フォルダーで開いた場合、ワークスペース設定が読み込まれず、`claudeCode.disableLoginPrompt` の設定が反映されない可能性があります。

---

## ステップ 7 - 接続を確認する

VS Code 内の Claude Code パネルで以下を実行します。

```text
/status
```

出力に「Amazon Bedrock」がプロバイダーとして表示されるはずです。Anthropic クラウドが表示される場合は、`.claude/settings.local.json` に `CLAUDE_CODE_USE_BEDROCK=1` が正しく設定されているか、およびファイルがプロジェクトルートに保存されているかを確認してください。

---

## ファイル構成の参考

```text
project-root/
  .claude/
    settings.local.json   <- ローカルの AWS 認証情報（Git にはコミットしない）
  .vscode/
    settings.json         <- リポジトリにコミットするワークスペース設定
  .gitignore              <- settings.local.json を Git から除外する設定
```
