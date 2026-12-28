<img src="i96.png" alt="" width="72" align="left">

# Flutto Filer

Windows 向けのタブ型ファイルマネージャーです。フォルダやファイルにマウスを合わせると、今の場所を開いたまま中身を確認できます。

[リリース一覧](https://github.com/shibukawa-pc/Flutto/releases) · [質問・不具合報告・改善提案](https://github.com/shibukawa-pc/Flutto/issues/new/choose) · [脆弱性の報告](SECURITY.md)

## 使い方

- **フォルダをたどる**　フォルダにポインターを合わせると、展開メニューから下の階層をたどれます。中のファイルを別のタブにドラッグすることもできます。
- **画像を見比べる**　プレビュー下部のスライダーで画像を送れます。通常の画像と ZIP 内の画像で、送り方向を別々に設定できます。
- **転送の進み具合を見る**　コピーや移動の進捗に合わせて、転送元のタブの水位が下がり、転送先の水位が上がります。
- **画面共有の準備をする**　配信用のプロファイルで指定した文字列の表示を置き換えられます。画像や文書の中身、ほかのアプリの表示は対象外です。

## Windows x64 版の入手方法

**[Flutto Filer 0.9.0 をインストールする](https://github.com/shibukawa-pc/Flutto/releases/download/v0.9.0/flutto-0.9.0-setup.exe)**

0.9.0 は Flutto Filer の初回公開版です。通常は上のインストーラーだけで使えます。インストールせずに試す場合は [単体版](https://github.com/shibukawa-pc/Flutto/releases/download/v0.9.0/flutto-0.9.0.exe) を選んでください。

この版には Windows の発行元署名が付いていないため、実行時に警告が表示される場合があります。[リリースページ](https://github.com/shibukawa-pc/Flutto/releases/tag/v0.9.0)で配布元と SHA-256 を確認できます。アプリ内の更新時には Minisign 署名を検証します。

本体のソースコードは [flutto-0.9.0-source.zip](https://github.com/shibukawa-pc/Flutto/releases/download/v0.9.0/flutto-0.9.0-source.zip) に収録しています。GitHub が自動生成する「Source code」には配布用の文書などだけが含まれます。[ビルド手順](BUILD-FLUTTO.md)

ポータブルモードで使う場合は、初回起動前に実行ファイルと同じフォルダに空の `portable.txt` を作成してください。Arke と併用する場合、Windows のフォルダを開く連携はどちらか一方で有効にしてください。

## お問い合わせ

[Issues](https://github.com/shibukawa-pc/Flutto/issues/new/choose) で、使い方、不具合、改善提案、翻訳のいずれかを選んでください。スクリーンショットやログから、個人名やファイルパスなどの情報を取り除いてください。脆弱性の詳細は Issue に書かず、[報告方法](SECURITY.md)を確認してください。

## ライセンスと原作

Flutto Filer は [Arke](https://github.com/Koimsurai/Arke) をベースに開発した独立したプロジェクトです。Flutto に関するお問い合わせはこのリポジトリで受け付けます。

Arke — Copyright (C) 2026 Koimsurai

[AGPL-3.0-only](LICENSE) · [追加条項と変更履歴](NOTICE) · [第三者の著作権表示](THIRD_PARTY_NOTICES.md) · [依存ライブラリのライセンス](THIRD_PARTY_LICENSES.md)
