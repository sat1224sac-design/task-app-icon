# task-app-icon

社内Google Apps Scriptアプリのアイコンを配信するためのリポジトリ。

## なぜ公開しているのか

GASのWebアプリでタブのアイコンを変えるには `HtmlOutput.setFaviconUrl()` に画像URLを渡すしかない。
このURLはアプリのサーバではなく**利用者のブラウザが直接取りに行く**ため、
ログインなしで取得できる公開URLである必要がある。

data URI での埋め込みは `setFaviconUrl` が「画像形式はサポートされていません」で拒否する。
Googleドライブの共有URLは画像への直リンクではないため使えない。
そのため公開の置き場としてここを使っている。

含まれているのはアイコン画像だけで、アプリのコードやデータは一切入っていない。

## URL

### タスク管理アプリ

| ファイル | 用途 | URL |
| --- | --- | --- |
| `icon-32.png` | ファビコン | `https://raw.githubusercontent.com/sat1224sac-design/task-app-icon/main/icon-32.png` |
| `icon-64.png` | 高解像度ディスプレイ向け | `https://raw.githubusercontent.com/sat1224sac-design/task-app-icon/main/icon-64.png` |
| `icon-180.png` | ホーム画面追加時 | `https://raw.githubusercontent.com/sat1224sac-design/task-app-icon/main/icon-180.png` |

### 集客ダッシュボード

| ファイル | 用途 | URL |
| --- | --- | --- |
| `shukyaku-icon-32.png` | ファビコン | `https://raw.githubusercontent.com/sat1224sac-design/task-app-icon/main/shukyaku-icon-32.png` |
| `shukyaku-icon-64.png` | 高解像度ディスプレイ向け | `https://raw.githubusercontent.com/sat1224sac-design/task-app-icon/main/shukyaku-icon-64.png` |
| `shukyaku-icon-180.png` | ホーム画面追加時 | `https://raw.githubusercontent.com/sat1224sac-design/task-app-icon/main/shukyaku-icon-180.png` |

## 差し替えるとき

ファイル名を変えずに中身を置き換える。URLが変わるとアプリ側の修正が必要になる。
ブラウザはファビコンを強くキャッシュするので、確認はシークレットウィンドウで行う。
