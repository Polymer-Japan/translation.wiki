## 201812 Polymerプロジェクト関連 翻訳概要

そろそろlit-htmlやLitElementのv1.0がリリースされそうですね。
ガラっと変ることはないでしょうが、日本でもできるだけ早く多くの人に興味をもってもらいたいです。

### 翻訳作業について

[進捗管理表](/Polymer-Japan/translation/projects/2)を元に、各自でゆるく自由に

* Ideas: 要望など思いつきを入れる
* ToDo: やろうと思ったらまずToDoにいれる
* WIP: 実際に作業しはじめたら作業中とする
* Review: レビュー中
* Done or Published: 作業済み、公開済み

現状原文はコメントアウト等でそのまま残すようにしていますが、よい方法があれば適当に(本家`master`が更新された時にうまく取り込めるように)お願いします。

- `jp-translate`ブランチの各Markdownを更新すれば自動でビルド、デプロイされます。
- そのままPushでも`jp-translate`へプルリクエストでもなんでもOKです。

### クイックスタート

1. GitHubのWeb上でlit-htmlのトップページの[index.md](https://github.com/Polymer-Japan/lit-html-docs-jp/edit/jp-translate/docs/index.md)を編集
2. `commit changes`ボタンをクリックすれば、数分後に[lit-html-jpのトップページ](https://lit-html.polymer-jp.org/)が更新されます!

### ローカルでの確認方法

各サイトの生成にはほぼ[Jekyll](https://jekyllrb-ja.github.io/)が使われており、JPサイトでは[Google Cloud Build](https://cloud.google.com/cloud-build/?hl=ja)(例: li-html-jpの[cloudbuild.yaml](/Polymer-Japan/lit-html-docs-jp/blob/jp-translate/docs/cloudbuild.yaml))にてビルドやデプロイしてます。

```sh
cd [project_dir]/docs
jekyll build # or jekyll serve -w -P 8080
```
