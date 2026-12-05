# 久喜ローンテニスクラブ掲示板（検証）

会員向けの検証用掲示板です。画面は GitHub Pages、データと処理は Google Apps Script（GAS）で動きます。

## フォルダ構成

| パス | 内容 |
| --- | --- |
| `index.html` / `style.css` / `manifest.json` / `images/` | GitHub Pages に公開する画面 |
| `gas/Code.js` / `gas/ApiBridge.html` | GASに反映するファイル |
| `.github/workflows/deploy.yml` | GASとGitHub Pagesへの自動反映 |
| `.github/workflows/promote-to-production.yml` | 本番用リポジトリへのコピー |

## デプロイの流れ

`main` へpushすると、`deploy.yml` が変更したファイルに応じて反映します。

1. `gas/` を変更した場合: GASへ `clasp push` と `clasp deploy` を実行します。
2. `index.html`、`style.css`、`manifest.json`、`images/` を変更した場合: GitHub Pages を公開します。
3. 両方を変更した場合: 1 が成功してから 2 を実行します。1 が失敗したときは、2 は実行しません。

- Actionsの **Deploy** から手動実行すると、両方を反映します。
- `deploy.yml` 自体を変更しても、反映は実行されません。
- `gas/` の変更を反映すると、GAS側のコードはリポジトリの内容で上書きされます。

### 本番への反映

Actionsの **Promote to production** を手動実行すると、`index.html`、`style.css`、`manifest.json`、`gas/` のファイルを本番用リポジトリ（`kuki-lawn-tennis/notice-board`）へコピーします。`images/` はコピーされません。

## 設定

**GitHub（Settings → Secrets and variables → Actions）**

| 種類 | 名前 | 内容 |
| --- | --- | --- |
| Secret | `CLASPRC_JSON` | `clasp login` でできる `~/.clasprc.json` の中身 |
| Secret | `GAS_SCRIPT_ID` | GASのスクリプトID |
| Secret | `GAS_DEPLOYMENT_ID` | 更新するウェブアプリのデプロイID |
| Secret | `PROD_REPO_TOKEN` | 本番用リポジトリへ書き込むトークン |
| Variable | `GAS_WEB_APP_URL` | ウェブアプリの `/exec` URL |

**GitHub Pages**: Settings → Pages → Source を **GitHub Actions** にします。

**GAS**: スクリプトプロパティに `GITHUB_PAGES_ORIGINS`、`ADMIN_PASSWORD`、`COURT_DUTY_FOLDER_ID`、`NOTICE_ATTACHMENTS_FOLDER_ID`、`EVENT_ATTACHMENTS_FOLDER_ID`、`SCHEDULE_ATTACHMENTS_FOLDER_ID` を設定します。また、「Google Apps Script API」をオンにします。

## 注意点

- Actionsの「Re-run」を繰り返して公開に失敗したときは、「Run workflow」で新しく実行してください。
