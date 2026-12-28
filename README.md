<img src="i96.png" alt="" width="72" align="left">

# Flutto Filer

**日本語**　|　[English](README.en.md)

Flutto（フルット）は、Windows 用の無料ファイラーです。別のタブにマウスを合わせると、今の場所を開いたままフォルダーの中をたどり、ファイルをプレビューして、そのままドラッグできます。

[公式サイト](https://flutto.shibukawa-pc.com/) · [マニュアル](https://flutto.shibukawa-pc.com/manual/)

## ダウンロード · Windows x64

**[↓ インストーラー版をダウンロード](https://github.com/shibukawa-pc/Flutto/releases/download/v0.9.0/flutto-0.9.0-setup.exe)**　0.9.0 · 21.6 MiB · おすすめ

インストーラーを実行するだけで、すぐに使えます。

[↓ インストールせずに使う（単体版）](https://github.com/shibukawa-pc/Flutto/releases/download/v0.9.0/flutto-0.9.0.exe)　81.7 MiB

単体版で設定も持ち運ぶには、初回起動前に実行ファイルと同じフォルダに空の `portable.txt` を作成してください。

Windows の発行元署名がないため、実行時に警告が表示される場合があります。[配布ファイルの SHA-256 と更新内容](https://github.com/shibukawa-pc/Flutto/releases/tag/v0.9.0)を確認できます。アプリ内更新では Minisign 署名を検証します。

[すべてのリリース](https://github.com/shibukawa-pc/Flutto/releases) · [質問・不具合報告](https://github.com/shibukawa-pc/Flutto/issues/new/choose) · [脆弱性の報告](SECURITY.md)

## 使い方

[![Flutto Filerでタブにマウスを合わせ、別のフォルダーの中身を表示した画面](https://flutto.shibukawa-pc.com/tab-hover.png)](https://flutto.shibukawa-pc.com/#movie)

[▶ 32秒の紹介動画を見る](https://flutto.shibukawa-pc.com/#movie)

- **フォルダをたどる**　フォルダにポインターを合わせると、展開メニューから下の階層をたどれます。中のファイルを別のタブにドラッグすることもできます。
- **画像を見比べる**　プレビュー下部のスライダーで画像を送れます。通常の画像と ZIP 内の画像で、送り方向を別々に設定できます。
- **転送の進み具合を見る**　コピーや移動の進捗に合わせて、転送元のタブの水位が下がり、転送先の水位が上がります。
- **画面共有の準備をする**　配信用のプロファイルで指定した文字列の表示を置き換えられます。画像や文書の中身、ほかのアプリの表示は対象外です。

Arke と併用する場合、Windows でフォルダを開く連携はどちらか一方だけで有効にしてください。

## ソースコード

本体のソースコードは [flutto-0.9.0-source.zip](https://github.com/shibukawa-pc/Flutto/releases/download/v0.9.0/flutto-0.9.0-source.zip) に収録しています。GitHub が自動生成する「Source code」には配布用の文書などだけが含まれます。[ビルド手順](BUILD-FLUTTO.md)

## お問い合わせ

[Issues](https://github.com/shibukawa-pc/Flutto/issues/new/choose) で、使い方、不具合、改善提案、翻訳のいずれかを選んでください。スクリーンショットやログから、個人名やファイルパスなどの情報を取り除いてください。脆弱性の詳細は Issue に書かず、[報告方法](SECURITY.md)を確認してください。

## ライセンスと原作

Flutto Filer は [Arke](https://github.com/Koimsurai/Arke) をベースに開発した独立したプロジェクトです。Flutto に関するお問い合わせはこのリポジトリで受け付けます。

Arke — Copyright (C) 2026 Koimsurai

[AGPL-3.0-only](LICENSE) · [追加条項と変更履歴](NOTICE) · [第三者の著作権表示](THIRD_PARTY_NOTICES.md) · [依存ライブラリのライセンス](THIRD_PARTY_LICENSES.md)
