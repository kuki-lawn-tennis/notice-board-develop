# 久喜ローンテニスクラブ掲示板

会員向けのお知らせ・イベント・スケジュール・コート当番を掲載する掲示板です。

- 画面（フロントエンド）: GitHub Pages で公開する静的サイト
- データと処理（バックエンド）: Google Apps Script（GAS）とGoogleスプレッドシート、Googleドライブ

## フォルダ構成

| パス | 内容 |
| --- | --- |
| `index.html` / `style.css` / `manifest.json` / `images/` | GitHub Pages に公開する画面 |
| `gas/Code.js` | GASのスクリプト（GAS上では `Code.gs` として表示されます） |
| `gas/ApiBridge.html` | GASのHTMLファイル。画面とGASをつなぐブリッジ |
| `.github/workflows/deploy.yml` | GASとGitHub Pagesへの自動反映 |
| `.github/workflows/promote-to-production.yml` | 本番用リポジトリへのコピー（手動実行のみ） |

GitHub Pages とGASの間は、GASのHTML Serviceを隠しiframeとして読み込み、`postMessage`でRPCを行います。GAS側で `google.script.run` を呼び出すため、ブラウザーからGASへ直接 `fetch` する際のCORS制約を避けられます。ブリッジは許可したメソッドだけを実行し、親ページのオリジンも照合します。GASのHTML Serviceはブリッジを内側のiframeで実行するため、ブリッジから親ページへ接続通知を送り、そのウィンドウと `postMessage` で通信します。

## 自動反映（GitHub Actions）

`main` へpushすると `deploy.yml` が、変更されたファイルに応じて反映します。

| 変更したファイル | 反映先 |
| --- | --- |
| `gas/` 配下 | GAS（`clasp push` と `clasp deploy`） |
| `index.html`、`style.css`、`manifest.json`、`images/` | GitHub Pages |

- 両方を変更したときは、GASを先に反映し、成功してからGitHub Pagesを公開します。GASの反映が失敗したときは、GitHub Pagesは公開しません。GASに変更がなければ、GitHub Pagesだけを公開します。
- Actionsタブの **Deploy** から手動実行すると、変更の有無にかかわらず両方を反映します。手動実行のたびにGASのバージョンが1つ増えます。
- `deploy.yml` 自体を変更しても反映は実行されません。試したいときは手動実行します。
- GASのデプロイの説明文は、日本時間の `Ver.yyyymmdd_hhmmss` になります。
- 既存のデプロイIDを更新するため、ウェブアプリの `/exec` URLは変わりません。`appsscript.json`（公開設定）はリポジトリに置かず、GAS側の現在の内容を引き継ぎます。

### 設定（初回のみ）

1. PCで `npm install -g @google/clasp` を実行し、`clasp login` でログインします。完了すると `~/.clasprc.json` ができます。
2. [Apps Script の設定](https://script.google.com/home/usersettings)で「Google Apps Script API」をオンにします。
3. リポジトリの **Settings → Secrets and variables → Actions → Secrets** に次の3つを登録します。

   | 名前 | 値 |
   | --- | --- |
   | `CLASPRC_JSON` | `~/.clasprc.json` の中身 |
   | `GAS_SCRIPT_ID` | Apps Script の「プロジェクトの設定」にあるスクリプトID |
   | `GAS_DEPLOYMENT_ID` | 「デプロイを管理」にあるウェブアプリのデプロイID。`clasp deployments` でも確認できます（「HEAD」は指定しません） |

4. **Variables** に `GAS_WEB_APP_URL` を登録します（後述の「GitHub Pages の設定」を参照）。

注意点:

- 反映すると、GAS側のコードは `gas/` の内容で上書きされます。GASエディターで直接直した内容は、先にリポジトリへ取り込んでください。
- `~/.clasprc.json` には認証情報が入っています。リポジトリにはコミットせず、Secretsにだけ登録してください。認証の期限が切れたときは、`clasp login` をやり直してSecretを更新します。
- Actionsの「Re-run」を繰り返すと、同じ実行に `github-pages` のアーティファクトが増えて公開に失敗することがあります。その場合は再実行ではなく、「Run workflow」で新しい実行を作ってください。
- GASのバージョンは1つのスクリプトに200個までです。増えすぎたらGASの「デプロイを管理」から古いものを削除してください。

## GASの設定

自動反映を使わず、手作業で反映することもできます。

1. Apps Script の「プロジェクトの設定」→「スクリプト プロパティ」に次を設定します。

   | プロパティ | 内容 |
   | --- | --- |
   | `GITHUB_PAGES_ORIGINS` | ページのオリジンだけを指定します（例: `https://kuki-lawn-tennis.github.io`）。独自ドメインやローカル確認用URLはカンマ区切りで追加できます。パスや末尾の `/` は含めません。 |
   | `ADMIN_PASSWORD` | 管理者パスワード。未設定だと管理画面にログインできません。ログイン後の管理操作は、30分有効なセッショントークンで保護されます。 |
   | `COURT_DUTY_FOLDER_ID` | コート当番ファイルを入れるDriveフォルダのID（またはフォルダURL） |
   | `NOTICE_ATTACHMENTS_FOLDER_ID` / `EVENT_ATTACHMENTS_FOLDER_ID` / `SCHEDULE_ATTACHMENTS_FOLDER_ID` | お知らせ・イベント・スケジュールの添付ファイル用のDriveフォルダID。別々のフォルダにし、コート当番用とも分けます。 |

2. `gas/Code.js` の内容をGASのスクリプトファイル（`Code.gs`）、`gas/ApiBridge.html` をHTMLファイル `ApiBridge.html` に反映します（自動反映を使う場合は不要）。
3. ウェブアプリとして新しいバージョンをデプロイします。実行ユーザーは自分、アクセスできるユーザーは公開サイトの利用者に設定します。
4. デプロイされた `/exec` URLをコピーします。

スプレッドシート、Drive、スクリプトプロパティなど、現在のGASプロジェクトの設定は引き継いでください。`Code.js` または `ApiBridge.html` を変更した場合は、新しいバージョンのデプロイが必要です。

### スプレッドシート

シートは「設定」「お知らせ」「イベント」「スケジュール」で、アクセスログは別のスプレッドシートに保存します。

- お知らせ・イベント・スケジュールの列は `ID`、`タイトル`、`内容`、`重要度`、`公開`、`添付ファイル` です。登録日時・更新日時・表示順の管理列は、アプリが末尾に追加します。
- 列名を変えるときは、スプレッドシートの見出しを手作業で書き換えます。自動で書き換える処理はありません。
- アプリが管理しない列は、保存しても値が保持されます。

### 公開データの一時保持

公開画面のデータは、60秒間GASのキャッシュ（キー `PUBLIC_DATA_V2`）に保持し、閲覧のたびにシートを読み込まないようにしています。保存・削除・表示順の変更・設定の保存をしたときは、保持を破棄してすぐ反映します。スプレッドシートを直接編集した場合は、最長60秒で反映されます。データの形式を変えたときは、キー名の番号を上げて古い保持内容を読まないようにします。

## コート当番フォルダの設定

コート当番のファイルは、ログインなしでホーム画面から開き、ダウンロードできます。

1. Apps Script のスクリプトプロパティ `COURT_DUTY_FOLDER_ID` に、保存先DriveフォルダのID（またはフォルダURL）を設定します。IDはフォルダURLの `/folders/` の後ろの値です。
2. ウェブアプリの実行ユーザー（上記設定ならデプロイした自分のGoogleアカウント）に、そのフォルダへのアクセス権があることを確認します。共有ドライブの場合も同じアカウントがメンバーである必要があります。
3. Apps Script エディターで `verifyCourtDutyFolderAccess` を選んで実行し、初回のGoogle Drive権限確認を完了します。成功すれば実行ログに確認メッセージが出ます。
4. ウェブアプリを新しいバージョンにデプロイします。

## お知らせ・イベント・スケジュールの装飾と添付

### 重要度

編集画面で重要度を「重要」または「通常」に設定できます。重要な投稿は公開画面で本文まで常時表示し、通常の投稿はタイトルを開いて本文を表示します。既存の投稿は通常として扱われます。管理画面の一覧には、公開状態に続けて重要度が表示されます。

### 本文の装飾

管理画面の本文欄では、次の装飾ができます。

- 文字サイズ: 「サイズ」から18・20・22・24・26・28・30・32px。「標準」で元のサイズに戻せます。
- 太字、下線、取り消し線、斜体
- 文字色・背景色: 各8色（黒、赤、オレンジ、黄、緑、青、紫、白）
- リンク: 画面内のダイアログでURLを入力します。
- 表: 「表」ボタンで行数・列数（最大100行×20列、初期値は5行×3列）を入力して挿入します。1行目は見出し行です。表の中にカーソルを置くと「行追加」「列追加」「表削除」が表示され、行・列・表を削除するときは確認が出ます。Excelなどからコピーした表も、そのまま貼り付けられます。

本文は、許可したタグ・色・文字サイズ・リンクだけを保存・表示します。形式を満たさない指定は保存時に取り除かれます。

### 入力途中の保存

編集中の内容は、2秒ごとにブラウザーへ下書きとして保存します。誤って画面を閉じても、次に同じ投稿の編集画面を開いたときに「復元する／破棄する」を選べます。下書きは、保存に成功したとき、「キャンセル」を押したとき、14日が過ぎたときに削除されます。下書きはそのブラウザー内にだけ残り、他の端末には引き継がれません。

### 添付ファイル

- 1回の保存で最大5ファイル、合計10MBまでアップロードできます。PDF、Office文書、CSV、テキスト、画像に対応します。
- 編集画面で既存添付の「削除」を選び、投稿を保存すると、該当するDriveファイルをゴミ箱へ移動します。保存せずキャンセルした場合は削除されません。
- Apps Script エディターで `verifyNoticeAttachmentFolderAccess`、`verifyEventAttachmentFolderAccess`、`verifyScheduleAttachmentFolderAccess` をそれぞれ実行し、書き込みとリンク共有の権限を確認してください。各関数は確認用ファイルを一時作成して共有を試し、最後にゴミ箱へ移動します。成功後、ウェブアプリを新しいバージョンでデプロイしてください。既存のシートには保存時に「添付ファイル」列が追加されます。
- 添付の保存API `saveItemWithAttachments` を使うため、`gas/Code.js` と `gas/ApiBridge.html` の両方を反映してから、新しいGASバージョンをデプロイしてください。古いブリッジではこのAPIが拒否されます。
- 添付は公開ページから開けるよう、アップロード時にDriveの共有範囲を「リンクを知っている全員（閲覧者）」にします。リンクを知る人は誰でもファイルを閲覧できるため、公開してよいファイルだけを添付してください。
- 投稿自体を削除してもDrive上の添付ファイルは自動削除されません。不要になったファイルは、添付専用フォルダで共有設定を解除して削除してください。

## GitHub Pages の設定

1. リポジトリの **Settings → Secrets and variables → Actions → Variables** で、`GAS_WEB_APP_URL` というRepository variableを作成し、GASの `/exec` URLを設定します。これは秘密情報ではないため、SecretではなくVariableを使います。
2. **Settings → Pages → Build and deployment → Source** を **GitHub Actions** に設定します。
3. `main` へ `index.html` などをpushすると、デプロイ時にURLがHTMLへ注入されます。値が未設定または不正な場合はデプロイを失敗させます。

`index.html` には `'__GAS_WEB_APP_URL__'` というプレースホルダーを1つだけ残してください。ワークフローが公開時にURLへ置き換えます。

ローカルで試す場合は、`index.html` の `GAS_WEB_APP_URL` プレースホルダーを一時的に `/exec` URLへ置き換え、HTTPサーバーからページを開いてください。そのオリジン（例: `http://localhost:8000`）は `GITHUB_PAGES_ORIGINS` に追加します。`file://` からは利用できません。置き換えた `index.html` はコミットしないでください。

## 本番用リポジトリへの反映

このリポジトリは検証用です。本番用リポジトリ（`kuki-lawn-tennis/notice-board`）へは、Actionsタブの **Promote to production** を手動実行して反映します。

- コピーするのは `index.html`、`style.css`、`manifest.json`、`gas/Code.js`、`gas/ApiBridge.html` です。
- 本番用リポジトリへ書き込むため、Secret `PROD_REPO_TOKEN`（本番用リポジトリへのpush権限を持つトークン）が必要です。
- 本番用リポジトリ側のワークフローが、`index.html` と `style.css` の変更を受けて公開します。`gas/` のファイルはコピーされるだけで、GASへの反映は手作業で行います。
- `images/` はコピーされません。画像を変えたときは本番用リポジトリで手動更新してください。
