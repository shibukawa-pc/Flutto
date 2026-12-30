# Flutto Filer

[公式サイト](https://flutto.shibukawa-pc.com/) · [マニュアル](https://flutto.shibukawa-pc.com/manual/) · [Website](https://flutto.shibukawa-pc.com/en/) · [User guide (Japanese)](https://flutto.shibukawa-pc.com/manual/)

## [0.9.1](https://github.com/shibukawa-pc/Flutto/releases/tag/v0.9.1)

### 日本語

検索方法を選べるようになり、よく使うフィルターの保存にも対応しました。ポータブル版の終了時の動作を見直し、ダークモードでの視認性も改善しました。

#### 新機能

- 検索パネルで「通常検索」「類似検索」「正規表現」を切り替えられます。
- ファイルの種類やサイズ、更新日時など、よく使う条件を組み合わせて、名前を付けて保存できます。
- 背景画像の白い部分を透明にできます。画像の外周につながる白だけを透明にして、イラストの中の白を残すこともできます。
- PC検索の対象を「ローカルのみ」または「ネットワークのみ」に絞れます。
- 右クリックメニューの「削除」にマウスを合わせると、横に「完全に削除」が表示されます。「削除」をクリックした場合は従来どおりの動作です。「完全に削除」を選ぶと、実行前に必ず確認画面が開きます。

#### 改善

- 検索は「通常検索」で始まります。必要なときだけ「類似検索」に切り替えて、似た名前のファイルを探せます。
- 初期設定では前回のフィルターを次の検索に引き継ぎます。毎回絞り込みなしで始めるには「前回のフィルターを引き継ぐ」をオフにします。
- 検索パネルの外をクリックすると、検索結果を残したままパネルを閉じられます。
- 左右分割時に、設定した段数を超えた側のタブだけをスクロールできるようにしました。
- スクロールバーの先頭・末尾に移動するボタンを、▲と▼に変更しました。
- ダークモードで、スクロールバーや選択中の項目、各種アイコンを見やすくしました。
- 画像や動画のプレビューで、倍率表示や再生位置、操作ボタンを見やすくしました。
- プロファイルが多いときのメニュー表示を改善し、65件以上のプロファイルもまとめてバックアップできるようにしました。
- ポータブル版では、他のアプリのファイル選択画面の置き換え、バックグラウンド常駐、タスクトレイへの表示を無効にしました。
- ポータブル版では、最後のウィンドウを閉じるとFluttoも終了します。コピーや移動の途中なら、処理が終わってから自動で終了します。
- Arkeの設定ファイルの読み込みを終了しました。Flutto 0.9.0で書き出した設定は引き続き読み込めます。

#### 不具合修正

- 類似検索の判定から拡張子を除外しました。「MVP」で検索したときに「MVG.mp4」が候補に混ざる問題を修正しました。
- 一部のファイルを移動できなかったとき、失敗した項目だけが切り取り状態に残り、もう一度貼り付けて移動をやり直せるようにしました。
- ファイルの上書きやZIP書庫の更新前に、コピーしたデータのサイズが元と一致するか確認するようにしました。

### English

You can now choose how Flutto matches file names and save the filters you use often. This release also changes how the portable version closes and makes controls easier to see in dark mode.

#### New features

- Switch between normal search, similar matches and regular expressions in the search panel.
- Save a combination of filters, such as file type, size and date modified, under a name of your choice.
- Make white areas of a background image transparent. You can limit the effect to white areas connected to the edges to preserve white details inside an illustration.
- Limit a PC search to local drives or network locations.
- Hover over Delete in the context menu to reveal Delete permanently. Clicking Delete still works as before. Flutto always asks for confirmation before permanently deleting the selected items.

#### Improvements

- Searches start in normal mode. Switch to similar matches when you want to include files with similar names.
- Flutto reuses your last filters by default. Turn this option off to start each search without filters.
- Click outside the search panel to close it without losing your results.
- In split view, each pane scrolls its tabs independently when it exceeds the configured number of rows.
- The buttons for jumping to the top and bottom of a list now use ▲ and ▼.
- Scrollbars, selections and icons are easier to see in dark mode.
- Zoom levels, playback position and controls are easier to see in image and video previews.
- Long profile menus are easier to navigate, and you can now back up more than 64 profiles at once.
- The portable version no longer replaces file dialogs in other apps, runs in the background or shows a system tray icon.
- The portable version exits when you close the last window. If a copy or move is in progress, Flutto waits for it to finish before exiting.
- Flutto no longer imports Arke settings files. You can still import settings exported by Flutto 0.9.0.

#### Fixes

- Similar matches now ignore file extensions. A search for MVP no longer includes MVG.mp4 just because the extension contains a P.
- If a move succeeds only in part, the remaining items stay cut so you can paste again to retry.
- Flutto checks the size of the copied data against the original before replacing a file or updating a ZIP archive.

## [0.9.0](https://github.com/shibukawa-pc/Flutto/releases/tag/v0.9.0)

- タブを複数段に並べたり、グループで整理したりできます。
- コピーや移動の進み具合を、転送元と転送先のタブに表示します。
- フォルダーや書庫にマウスを合わせると中身を確認できます。フォルダーのプレビューからファイルをドラッグできます。
- 設定をカテゴリー別に共有できます。画面共有用のプロファイルでは、指定した文字列を置き換えられます。

### English

- Flutto Filer now has its own version numbers. It builds on Arke and preserves existing Isark profile imports.
- Organize tabs in rows and groups, and track transfers on the source and destination tabs.
- Browse folders and archives on hover, preview images and videos, and drag files from folder previews.
- Share settings by category and mask selected text on screen with a screen-sharing profile.
