<img src="i96.png" alt="" width="72" align="left">

# Flutto Filer

**日本語**　|　[English](README.en.md)　·　[公式サイト](https://flutto.shibukawa-pc.com/) · [開発方針・ロードマップ](https://flutto.shibukawa-pc.com/development/) · [マニュアル](https://flutto.shibukawa-pc.com/manual/) · [▶ 32秒の紹介動画](https://flutto.shibukawa-pc.com/#movie)

**今のフォルダーを開いたまま、別のタブからファイルを取り出せます。** Flutto（フルット）は、マウスで軽快に操作できる Windows x64 用の無料ファイラーです。

**[↓ インストーラー版をダウンロード](https://github.com/shibukawa-pc/Flutto/releases/download/v0.9.2/flutto-0.9.2-setup.exe)**　0.9.2 · 22.1 MiB · おすすめ<br>
[↓ ポータブル版（ZIP）](https://github.com/shibukawa-pc/Flutto/releases/download/v0.9.2/flutto-0.9.2-portable.zip)　30.0 MiB<br>
[↓ インストールせずに使う（単体版）](https://github.com/shibukawa-pc/Flutto/releases/download/v0.9.2/flutto-0.9.2.exe)　83.6 MiB

<details>
<summary>インストール方法とWindowsの警告について（発行元署名なし）</summary>

インストーラーを実行するだけで、すぐに使えます。

ポータブル版はZIPをすべて展開し、フォルダー内の flutto.exe を起動してください。更新時は設定が入った data フォルダーを残してください。

Windows の発行元署名がないため、実行時に警告が表示される場合があります。[配布ファイルの SHA-256 と更新内容](https://github.com/shibukawa-pc/Flutto/releases/tag/v0.9.2)を確認できます。アプリ内更新では Minisign 署名を検証します。

</details>

<table>
<tr>
<td width="50%" valign="top"><a href="https://flutto.shibukawa-pc.com/manual/preview/#hover-preview"><img src=".github/demo/hover.gif" width="100%" alt="画像の名前にマウスを合わせると隣に写真が表示される"></a><br><strong>マウスを合わせてプレビュー</strong><br>画像や動画、ZIPの中身を手早く確認できます。</td>
<td width="50%" valign="top"><a href="https://flutto.shibukawa-pc.com/manual/transfer/#transfer-feedback"><img src=".github/demo/copy.gif" width="100%" alt="ピクチャからドキュメントへ転送が進む様子"></a><br><strong>タブの水位で転送状況を確認</strong><br>コピーや移動が進むと、元のタブの水位が下がり、送り先で上がります。</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://flutto.shibukawa-pc.com/manual/tabs/"><img src=".github/demo/tabs.gif" width="100%" alt="グループを開いて複数のタブを表示"></a><br><strong>関連するタブをひとまとめに</strong><br>使わないグループは折りたたんで、必要なときに展開できます。</td>
<td width="50%" valign="top"><a href="https://flutto.shibukawa-pc.com/manual/profiles/#sharing"><img src=".github/demo/profiles.gif" width="100%" alt="配信用の設定でパスの一部を伏せた表示"></a><br><strong>画面共有の前に切り替え</strong><br>配信用プロファイルで、パスに含まれるユーザー名などを伏せられます。</td>
</tr>
</table>

※ 文字列のマスキングは画像・文書の中身や、ほかのアプリの表示には適用されません。

## タブからフォルダーをたどる

別のタブにマウスを合わせると、フォルダーがメニューで開きます。下の階層までたどって、必要なファイルをそのままドラッグできます。

[![タブからフォルダーをたどる](https://flutto.shibukawa-pc.com/tab-hover.png)](https://flutto.shibukawa-pc.com/manual/preview/#folder-hover)

**画像を見比べる**　プレビュー下部のスライダーで画像を送れます。通常の画像と ZIP 内の画像で、送り方向を別々に設定できます。

[すべてのリリース](https://github.com/shibukawa-pc/Flutto/releases) · [質問・不具合報告](https://github.com/shibukawa-pc/Flutto/issues/new/choose) · [脆弱性の報告](SECURITY.md)

Arke と併用する場合、Windows でフォルダを開く連携はどちらか一方だけで有効にしてください。

## ソースコード

本体のソースコードは [flutto-0.9.2-source.zip](https://github.com/shibukawa-pc/Flutto/releases/download/v0.9.2/flutto-0.9.2-source.zip) に収録しています。GitHub が自動生成する「Source code」には配布用の文書などだけが含まれます。[ビルド手順](BUILD-FLUTTO.md)

## お問い合わせ

[Issues](https://github.com/shibukawa-pc/Flutto/issues/new/choose) で、使い方、不具合、改善提案、翻訳のいずれかを選んでください。スクリーンショットやログから、個人名やファイルパスなどの情報を取り除いてください。脆弱性の詳細は Issue に書かず、[報告方法](SECURITY.md)を確認してください。

## ライセンスと原作

Flutto Filer は [Arke](https://github.com/Koimsurai/Arke) をベースに開発した独立したプロジェクトです。Flutto に関するお問い合わせはこのリポジトリで受け付けます。

Arke — Copyright (C) 2026 Koimsurai

[AGPL-3.0-only](LICENSE) · [追加条項と変更履歴](NOTICE) · [第三者の著作権表示](THIRD_PARTY_NOTICES.md) · [依存ライブラリのライセンス](THIRD_PARTY_LICENSES.md)
