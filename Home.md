## code sandboxと連携してNextjsのテンプレからblogにする工程を記録

### Nextjsテンプレ👉レイアウト再現

解説記事：[ノーマルなcreate-next-appから本家のレイアウトを再現_Blog learn](https://herohoro.com/blog/blog-learn-layout_start)

| No. | branch | description | リンク | PR |
| --- | --- | --- | --- | --- |
| 01 | 035iff | pageNation | https://github.com/herohoro/Blog_learn/pull/3 | #3 |
| 02 | p3b04x | easy-notion仕様にディレクトリ分け_ここでは途中/次のPRで完成してる | https://github.com/herohoro/Blog_learn/pull/2 | #2 |
| 03 | nods6y | typescript化 | https://github.com/herohoro/Blog_learn/pull/4 | #4 |
| 04 | xkt4in | contentを色分け_CSSで再現 | https://github.com/herohoro/Blog_learn/pull/6 | #6 |
| 05 | e9r66s | 全レイアウトの色分け+easy-notion仕様の見た目 | https://github.com/herohoro/Blog_learn/pull/7 | #7 |
| 06 | e8mfr5 | component化 footerとheader | https://github.com/herohoro/Blog_learn/pull/8 | #8 |

### 【予定】　NotionAPIを使ってデータを取り込む

...格闘中Σ(ﾟДﾟ)

| No. | branchName | description | リンク | PR |
| --- | --- | --- | --- | --- |
| 07 | rseo19 | API routing _入力フォーム | https://github.com/herohoro/Blog_learn/pull/9 | #9 |
| 08 | rw064k | Data fetching _収納したディレクトリからテキストデータを表示 | https://github.com/herohoro/Blog_learn/pull/10 | #10 |
| 08 |  | NotionAPIを確認 |  |  |
| 09 |  | APIからNotionDBのテキスト読み込む |  |  |
| 10 |  | APIからblog用NotionDB列プロパティを読み込む |  |  |
| 11 |  | 初期化scriptを実装 |  |  |

### 【予定】　取り込んだデータをlibで調整👉propsで活用

---
詳細は[herohoroブログ_blog learnタグ](https://herohoro.com/blog/tag/Blog%20learn)より