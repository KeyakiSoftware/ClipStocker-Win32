# ClipStocker — 画像も残せるクリップボード履歴ツール（Windows 10 / 11・無料）

**コピーしたテキストも画像も、まとめて履歴に。**

ClipStocker（クリップストッカー）は、コピーした内容を自動で保存して、あとから何度でも貼り付けられる Windows 用のクリップボード履歴ツール（コピペ履歴ツール）です。Ctrl キーを 2 回押すだけで履歴が開き、クリック 1 回で、直前に使っていたアプリにそのまま貼り付けます。よく使う定型文や画像はピン留めして、グループで整理できます。

Windows 標準のクリップボード履歴（Win+V）は 25 件までですが、ClipStocker は初期設定で 5,000 件まで残せます（設定で変更できます）。スクリーンショットなどの画像も、テキストと同じ一覧に残ります。無料・広告なしで、インターネットには接続しません。

[English](#english)

![コピーしたテキストも画像も、まとめて履歴に保存。マウスを乗せれば大きく表示して確認できます](docs/images/ja-history.png)

## ダウンロード

### Microsoft Store 版（おすすめ）

<a href="https://apps.microsoft.com/detail/9N3JWS1T5QLS?hl=ja-jp&gl=JP&ocid=pdpshare"><img src="https://get.microsoft.com/images/ja%20dark.svg" alt="Microsoft Store から入手" width="200"></a>

- 無料です。インストールも更新も自動で、署名の警告は出ません。
- 「管理者として実行」の設定は使えません。必要な場合は、下の zip 版をお使いください。

### zip 版（インストール不要）

**[最新版をダウンロード（Releases）](https://github.com/KeyakiSoftware/ClipStocker-Win32/releases/latest)** — `ClipStocker_<バージョン>_x64.zip`

- 無料です。広告もありません。インストーラーはありません（zip を展開して使います）。
- 「管理者として実行」の設定を使うと、管理者として実行しているアプリにも自動で貼り付けられます。
- このリポジトリは実行ファイルの配布用です。ソースコードは公開していません。

## 主な機能

- **テキストも画像も自動で保存** — スクリーンショットなどの画像も、コピーするだけで履歴に残ります
- **Ctrl を 2 回押すだけで呼び出し** — マウスの位置に履歴が開きます。Ctrl+Alt+V など好きなキーの組み合わせも設定できます
- **クリック 1 回で貼り付け** — クリックか Enter で、直前に使っていたアプリに貼り付けます
- **検索と絞り込み** — 文字で検索し、テキスト／画像で絞り込めます
- **マウスを乗せるだけでプレビュー** — 画像は大きく、テキストは改行を含めた全体を、一覧の横にすぐ表示します。↑↓キーで選んだ行もプレビューします
- **ピン留め（定型文）** — よく使う文や画像は、履歴の件数の上限で消えません。見出しを付けてグループに分け、ドラッグで並べ替えられます
- **あとから編集** — 本文の書き換え、見出しの追加、画像の差し替え
- **ライト／ダークモード、日本語／英語に対応**
- **タスクトレイに常駐** — Windows の起動時に自動で起動することもできます

| ピン留めをグループで整理 | ダークモード |
|---|---|
| ![よく使う文はピン留めして、見出しを付けてグループで整理](docs/images/ja-pinned.png) | ![ダークモードに対応。テキスト／画像の絞り込みや検索](docs/images/ja-dark.png) |

## 動作環境

- Windows 10 バージョン 2004 以降、Windows 11（x64。ARM64 版は用意していません）
- .NET などのランタイムを別途入れる必要はありません（zip に含まれています）

## インストール（zip 版）

Microsoft Store 版は、[ストアのページ](https://apps.microsoft.com/detail/9N3JWS1T5QLS?hl=ja-jp&gl=JP)からインストールするだけです。以下は zip 版の手順です。

1. [Releases](https://github.com/KeyakiSoftware/ClipStocker-Win32/releases/latest) から zip をダウンロードします。
2. **zip を展開する前に**、zip を右クリック →「プロパティ」→ 下の「セキュリティ: 許可する」にチェック → OK。
   （実行ファイルにデジタル署名をしていないため、これをしないと起動のたびに警告が出ることがあります）
3. 展開した `ClipStocker` フォルダーを、使い続ける場所に置きます。
   例: `%LOCALAPPDATA%\Programs\ClipStocker`
   （「Windows の起動時に起動する」はこの場所を覚えるので、あとから動かさないでください）
4. `ClipStocker.exe` を起動します。タスクトレイ（画面右下。「^」の中にあることもあります）にアイコンが出て、呼び出し方を通知でお知らせします。
5. Windows の起動時に自動で起動したいときは、トレイのメニュー →「設定...」→「一般」で「Windows の起動時に ClipStocker を起動する」をオンにします（zip 版は最初はオフです）。

> **「Windows によって PC が保護されました」と表示されたら**
> 署名のないアプリに対する Windows SmartScreen の警告です。「詳細情報」→「実行」で起動できます。
> Windows 11 の「スマート アプリ コントロール」がオンの PC では、署名のないアプリは起動できません。[Microsoft Store 版](https://apps.microsoft.com/detail/9N3JWS1T5QLS?hl=ja-jp&gl=JP)をお使いください。

ダウンロードしたファイルが本物かどうかは、Releases に書いてある SHA-256 と比べて確かめられます。

```powershell
Get-FileHash .\ClipStocker_1.0.2_x64.zip
```

## 使い方

- **Ctrl を素早く 2 回押す**か、**トレイアイコンを左クリック**すると、履歴が開きます。
- 項目をクリック、または Enter で貼り付けます。Esc で閉じます。
- 行にマウスを乗せるか、↑↓キーで選ぶと、横にプレビューが出ます（画像は大きく、テキストは全体）。Ctrl+Space でプレビューの表示／非表示を切り替えられます。
- 項目の右端のピン（または Ctrl+P）でピン留め。上の「ピン留め」タブで、ピン留めした項目だけを表示します。
- F2 で編集、Del で削除。履歴の画面で **F1** を押すと、キー操作の一覧が出ます。
- **トレイアイコンを右クリック**するとメニューが出ます。
  - 履歴を開く／ピン留めを開く
  - 監視を一時停止
  - 設定...（呼び出しキー、保存する件数・期間、表示、貼り付け方など）
  - ヘルプ（Ko-fi、お問い合わせ、ライセンス、バージョン情報）
  - 終了

![履歴もピン留めも、あとから本文の書き換え、見出しの追加、画像の差し替えができます](docs/images/ja-edit.png)

履歴と設定は `%LOCALAPPDATA%\Keyaki Software\ClipStocker` に保存されます（設定の「データ」→「保存場所を開く」で開けます）。

## ご注意

- **管理者として実行しているアプリ**（タスクマネージャーや管理者のコマンドプロンプトなど）には、Windows の仕様で自動では貼り付けられません。クリップボードには入るので Ctrl+V で貼り付けてください。いつも使う場合は、設定の「管理者として実行」で「ClipStocker を管理者として実行する」をオンにします（zip 版のみ。起動のたびに Windows の確認画面が出ます）。
- トレイのメニューの「ヘルプ」にある「Microsoft Store で評価」「更新を確認（Microsoft Store）」は Store 版向けの項目です。zip 版の更新は下の「アップデート」をご覧ください。
- zip 版と Microsoft Store 版のどちらか一方だけをお使いください。

## アップデート

Microsoft Store 版は自動で更新されます。

zip 版に自動更新はありません。新しいバージョンは [Releases](https://github.com/KeyakiSoftware/ClipStocker-Win32/releases) で公開します（右上の「Watch」→「Custom」→「Releases」で通知を受け取れます）。

更新するときは、トレイのメニューから「終了」し、フォルダーの中身を新しいものに置き換えてから起動してください。履歴・ピン留め・設定はそのまま引き継がれます。

## アンインストール

Microsoft Store 版は、Windows の「設定」→「アプリ」→「インストールされているアプリ」から削除します。zip 版は次の手順です。

1. 設定で「Windows の起動時に ClipStocker を起動する」をオフにしてから、トレイのメニューで「終了」します。
2. `ClipStocker` フォルダーを削除します。
3. 履歴と設定も消すときは `%LOCALAPPDATA%\Keyaki Software\ClipStocker` を削除します。

レジストリには「Windows の起動時に起動する」をオンにしたときだけ、`HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run` の `ClipStocker` を書き込みます（1 でオフにすると消えます）。

## プライバシー

ClipStocker は**インターネットに接続しません**。コピーした内容が、開発者や第三者に送られることはありません。広告、利用状況の解析、クラッシュ情報の送信も行いません。

- コピーしたテキストと画像、コピー元のアプリ名と時刻、ピン留め、設定は、お使いの PC の中（上の保存場所）にだけ保存します。
- パスワード管理アプリ（KeePass、1Password、Bitwarden など）からのコピーは保存しません。保存しないアプリは設定で追加できます。ほかのアプリが「履歴に残さない」と指定したコピーも保存しません。
- キーボードの操作は Ctrl キーの 2 回押しを見分けるためだけに使い、記録しません。
- 監視の一時停止、保存する件数・期間の設定、ピン留め以外の履歴の一括削除がいつでもできます。

メニューから選んだときに限り、Ko-fi のページ、Microsoft Store、メールソフトを開きます。

## よくある質問

**Windows のクリップボード履歴（Win+V）と何が違いますか？**
Win+V の履歴は 25 件までで、パソコンを再起動すると（ピン留め以外は）消えます。ClipStocker は初期設定で 5,000 件まで残し、再起動しても消えません。画像もテキストと同じ一覧で探せます。

**コピーした画像（スクリーンショット）も残せますか？**
はい。Win+Shift+S などで撮ったスクリーンショットや、ほかのアプリでコピーした画像も履歴に残ります。マウスを乗せると大きく表示して確認できます。

**定型文（よく使う文章）を登録できますか？**
はい。履歴の項目をピン留めするか、ピン留めの画面の「＋」で新しく作れます。見出しを付けて「挨拶」「住所」などのグループに分けられます。

**パスワードもコピー履歴に残ってしまいませんか？**
パスワード管理アプリ（KeePass、1Password、Bitwarden など）からのコピーは保存しません。保存しないアプリは設定で追加できます。

**インストールは必要ですか？**
zip を展開するだけで使えます（インストーラーはありません）。.NET などを別に入れる必要もありません。

## 不具合の報告・お問い合わせ

- [Issues](https://github.com/KeyakiSoftware/ClipStocker-Win32/issues) にお寄せください。Windows のバージョン、ClipStocker のバージョン（ヘルプ →「バージョン情報」）、起きたこと・再現手順を書いていただけると助かります。
- メール: keyakisoftware@gmail.com

## 開発者を支援

ClipStocker は無料です。気に入っていただけたら、[Ko-fi](https://ko-fi.com/keyaki_software) で開発を支援していただけるとうれしいです。

## 使用許諾

無料で使用できます（個人・法人、私用・業務用を問いません）。再配布には許可が必要です。詳しくは [LICENSE](LICENSE) をご覧ください。
ClipStocker が利用しているオープンソースソフトウェアのライセンスは、トレイのメニューの「ヘルプ」→「ライセンス」で確認できます。

Copyright (c) 2026 Keyaki Software. All rights reserved.

---

<a id="english"></a>

## English

**A free clipboard history manager for Windows 10 / 11 that keeps text and images.**

ClipStocker saves everything you copy, so you can paste it again whenever you need it. Press Ctrl twice to open your history and click an item: it is pasted straight into the app you were using. Pin the text and images you use often and organize them into groups.

The built-in Windows clipboard history (Win+V) keeps only 25 items; ClipStocker keeps up to 5,000 by default (you can change this), including screenshots and other images. Free, no ads, and it never connects to the internet.

![Text and images, all in one history. Hover over an item to see a larger preview](docs/images/en-history.png)

### Download

**Microsoft Store (recommended)** — installs and updates automatically:

<a href="https://apps.microsoft.com/detail/9N3JWS1T5QLS"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="200"></a>

**Zip version** — [latest release](https://github.com/KeyakiSoftware/ClipStocker-Win32/releases/latest), `ClipStocker_<version>_x64.zip`. Free, no ads, no installer. Choose this one if you need the "Run as administrator" setting, which the Store version does not have.

This repository hosts the executables only; the source code is not public.

### Features

- Text and images (such as screenshots) are saved to your history automatically when you copy them
- Press Ctrl twice quickly to open the history at the mouse pointer, or set your own key combination (such as Ctrl+Alt+V)
- A single click (or Enter) pastes an item into the app you were using
- Search the text, and filter by text or images
- Hover over a row, or select it with the arrow keys, to preview it right away: images in a larger size, text in full with its line breaks
- Pin your go-to snippets: pinned items are never removed by the history limit. Give them a title, sort them into groups and drag to reorder
- Edit items later: rewrite text, add a title or replace an image
- Light and dark mode; English and Japanese
- Stays in the notification area, and can start with Windows

### Requirements

Windows 10 version 2004 or later, or Windows 11 (x64; there is no ARM64 build). No runtime to install: it is included in the zip.

### Install (zip version)

1. Download the zip from [Releases](https://github.com/KeyakiSoftware/ClipStocker-Win32/releases/latest).
2. Before extracting it, right-click the zip → Properties → tick "Unblock" → OK (the executables are not code-signed).
3. Put the extracted `ClipStocker` folder where it will stay, e.g. `%LOCALAPPDATA%\Programs\ClipStocker` ("Start with Windows" remembers this place).
4. Start `ClipStocker.exe`. Its icon appears in the notification area, and a notification tells you how to open the history.
5. To start it with Windows, right-click the icon → Settings... → General → turn on "Start ClipStocker when Windows starts" (off at first in the zip version).

If Windows SmartScreen says "Windows protected your PC", choose "More info" → "Run anyway". With Smart App Control on (Windows 11), unsigned apps cannot run: please use the [Microsoft Store version](https://apps.microsoft.com/detail/9N3JWS1T5QLS). You can check the download against the SHA-256 in the release notes with `Get-FileHash`.

### Use

Press Ctrl twice or left-click the icon to open the history. Click an item or press Enter to paste it; Esc closes the window. Hover over a row or select it with ↑↓ to preview it; Ctrl+Space shows or hides the preview. Ctrl+P pins an item, F2 edits it and Del deletes it; press F1 in the history window for all the keys. Right-click the icon for the menu: open history or pinned items, pause monitoring, settings, help, exit.

History and settings are kept in `%LOCALAPPDATA%\Keyaki Software\ClipStocker` (Settings → Data → open the folder).

Notes: Windows does not let a normal app paste into apps running as administrator. The item is still on the clipboard, so press Ctrl+V; or turn on "Run as administrator" in Settings (zip version only; Windows asks for confirmation each time ClipStocker starts). The "Rate on Microsoft Store" and "Check for updates (Microsoft Store)" items in the Help menu are meant for the Store version. Use either the zip version or the Store version, not both.

### Update / uninstall

The Microsoft Store version updates automatically and is uninstalled from Windows Settings > Apps. For the zip version there are no automatic updates: watch this repository's releases. To update, exit ClipStocker from its menu, replace the folder's contents, and start it again; your history, pinned items and settings are kept. To uninstall, turn off "Start ClipStocker when Windows starts", exit, and delete the folder (and `%LOCALAPPDATA%\Keyaki Software\ClipStocker` to remove the history and settings).

### Privacy

ClipStocker does not connect to the internet. What you copy is never sent to us or to anyone else. No ads, analytics or crash reports. Your history, pinned items and settings are stored only on your PC. Copies from password managers (KeePass, 1Password, Bitwarden and others) and copies that an app marks as "do not keep in history" are not saved, and you can add more apps to ignore. Keyboard input is used only to detect a double press of Ctrl and is never recorded.

### Support

Report problems in [Issues](https://github.com/KeyakiSoftware/ClipStocker-Win32/issues), or write to keyakisoftware@gmail.com. If you like ClipStocker, you can support its development on [Ko-fi](https://ko-fi.com/keyaki_software).

### License

Free to use, for personal or business use; redistribution requires permission. See [LICENSE](LICENSE). Licenses for the open source software ClipStocker uses are in the notification-area menu under Help → Licenses.

Copyright (c) 2026 Keyaki Software. All rights reserved.
