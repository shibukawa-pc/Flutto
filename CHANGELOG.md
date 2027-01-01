# Flutto Filer

[公式サイト](https://flutto.shibukawa-pc.com/) · [マニュアル](https://flutto.shibukawa-pc.com/manual/) · [Website](https://flutto.shibukawa-pc.com/en/) · [User guide (Japanese)](https://flutto.shibukawa-pc.com/manual/)

## [0.9.2](https://github.com/shibukawa-pc/Flutto/releases/tag/v0.9.2)

### 日本語

フォルダーを一覧で展開し、複数のプレビューを固定したままファイルを見比べられるようになりました。

#### 新機能

- 詳細表示でフォルダーを開き、親と子を同じ一覧で操作できるようになりました。親子を一緒に選んだ場合のコピー、移動、削除の重複を防ぎます。
- フォルダーごとに拡張子、縮小表示、行間などを指定できます。マウスオーバーで開く一覧にも、開いた先の拡張子や縮小表示の設定を反映します。
- プレビューを標準で4枚まで固定でき、固定したまま別のファイルを確認できます。動画は2枚まで音声付きで同時再生できます。ウィンドウごとの色分けにも対応しました。
#### 改善

- コピーと移動で、転送先に直接書き込むように変更しました。転送後の検証はドライブをまたぐ移動にも使えます。中止後に停止を確認できないときは「ファイル操作」の履歴に警告を表示し、結果が判明すると更新します。再実行前に転送先をご確認ください。
- プロファイルの書き出しで「バックアップ」と「別PCへの移行」を選べます。復元前にパスの変換や重複を確認できます。新しい形式のフォルダー別設定を復元するには対応版が必要です。
- 設定の読み込みや保存に失敗したときの保護と通知を改善しました。ネットワーク上の一覧や画像プレビューの処理負荷も軽減しました。

#### 不具合修正

- 復元したタブやツリーの中で名前を変更するときの不具合を修正しました。拡張子を隠しているファイルは元の拡張子を維持します。
- プロファイルの複製や新規復元で、履歴の記録をオフにした設定を引き継ぐようにしました。保存済みの検索フィルターは、置き換える前後の件数を確認できます。
- ごみ箱で選んだ表示形式を次に開いたときも維持します。

### English

Expand folders in the file list and compare pinned previews while you browse.

#### New features

- Expand folders in Details view. Selecting a folder and its children together no longer processes the same items twice during copy, move or delete.
- Set file extensions, thumbnails and row spacing per folder. Hover menus respect the destination folder’s extension and thumbnail settings.
- Pin up to four previews and keep browsing. Two videos can play with sound at once. You can also assign a color to each window.
#### Improvements

- Copies and moves write directly to the destination. Verification also covers moves across drives. If a cancellation cannot be confirmed, File Operations shows a warning and updates the entry when the result arrives. Check the destination before retrying.
- Choose a full backup or a transfer to another PC when exporting a profile. Review path changes and duplicates before restoring. Restoring the new folder settings format requires a compatible version.
- Improved safeguards and notifications for settings read and write errors. Reduced overhead when browsing network folders and previewing images.

#### Fixes

- Fixed renaming in restored tabs and expanded folders. Renaming a file with a hidden extension keeps the extension.
- New and duplicated profiles retain disabled history settings. Check the number of saved search filters before and after a replacement.
- The Recycle Bin remembers its view mode.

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
