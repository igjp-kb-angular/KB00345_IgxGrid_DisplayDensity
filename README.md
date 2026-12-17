# IgxGrid 表示密度を変更する

IgxGrid の表示密度 (セルやヘッダーの余白の大きさ) を、ボタンで切り替えるサンプルです。
最新版では、旧 `displayDensity` オプションの代わりに、CSS 変数 `--ig-size` でコンポーネントのサイズを指定します。
このサンプルでは、旧 `compact`、`cosy`、`comfortable` に相当する `small`、`medium`、`large` を、グリッドの `--ig-size` に設定しています。

詳しい解説は、KB 記事「[IgxGrid 表示密度を変更する](https://kb.jp.infragistics.com/?p=345)」を参照してください。

## ポイント

- [src/app/home/home.ts](src/app/home/home.ts): 現在のサイズを `signal` で保持し、3 つのボタンのハンドラーで `small`、`medium`、`large` に切り替えています。
- [src/app/home/home.html](src/app/home/home.html): `igx-grid` の `--ig-size` スタイルを、現在のサイズに応じて `var(--ig-size-small)` などに設定しています。

## 実行方法

Node.js と npm が必要です。以下のコマンドで実行できます。

```powershell
npm ci
npm run dev
```

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
