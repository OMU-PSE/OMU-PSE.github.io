# 装置工学グループ Webサイト

大阪公立大学 化学工学分野 装置工学グループのWebサイトです。
[Jekyll](https://jekyllrb.com/) で作られており，GitHub Pages で公開します。

元サイト（https://www.omu.ac.jp/eng/chemeng3/ ，英語版 /eng/chemeng3e/ ）の内容を，Web Archive に保存されていた2026年6月時点のものから移しました。

## 公開のしかた（GitHub Pages）

1. このフォルダを GitHub のリポジトリに push する。
2. リポジトリの Settings → Pages で，Source に「Deploy from a branch」，Branch に `main` / `(root)` を選ぶ。
3. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開される。
4. リポジトリ名の付いたURLで公開する場合は，`_config.yml` の `baseurl` を `"/<リポジトリ名>"` にする。

## よくある更新

| 更新したい内容 | 編集するファイル |
| --- | --- |
| 論文の追加 | `_data/publications.yml`（該当年の `items` の先頭に追加。新しい年は先頭に `- year:` ブロックを追加） |
| 受賞の追加 | `_data/awards.yml`（先頭に追加） |
| Lab News の追加 | `_posts/YYYY-MM-DD-名前.html` を新規作成（下の例を参照） |
| メンバーの変更 | `members/index.html`（日本語），`en/members/index.html`（英語） |
| 教員のプロフィール | `members/*.html`，`en/members/*.html` |
| 研究内容 | `research.html` |
| メニュー | `_data/navigation.yml` |
| 色やレイアウト | `assets/css/site.css` |
| 画像 | `assets/img/` に置き，`{{ '/assets/img/ファイル名' \| relative_url }}` で参照 |

GitHub の Web 画面上でファイルを編集して保存（Commit）するだけで，数分後にサイトへ反映されます。

### Lab News の例

`_posts/2026-12-04-award.html`：

```html
---
title: ○○(M2)が△△学会で優秀発表賞を受賞
---
<p>○○(M2)が△△学会で優秀発表賞を受賞しました。</p>
```

ファイル名の日付が掲載日になります。URL はファイル名から自動で決まります。

### 論文の例（`_data/publications.yml`）

```yaml
- year: 2026
  items:
  - title: 論文タイトル
    url: https://doi.org/10.xxxx/xxxxx
    authors: A. Author, S. Ohsaki*, H. Nakamura, S. Watano
    source: Adv. Powder Technol., 37, 123456 (2026)
```

## 臨時サイトの表示

全ページの上部に「臨時サイトです」というお知らせと正式サイトへのリンクを表示しています。文言は `_config.yml` の `notice` / `notice_en` で変えられます。不要になったら，`_config.yml` の `notice` から `official_url_en` までの4行を消してください。

## 手元で表示を確認するには

Ruby をインストールしたうえで：

```
bundle install
bundle exec jekyll serve
```

http://localhost:4000/ で確認できます。

## 移行時に補えなかったもの

Web Archive に残っていなかった画像は，旧サイト用の画像（府大時代のもの）で補いました。アクセスマップ（`map_jp.jpg`）は「大阪府立大学」表記のままです。

研究内容「スケールアップ」の図（`img_02.jpg`）だけは見つからず，`research.html` に `TODO` コメントが入っています。

また，Lab News は Web Archive に残っていた19件のみ移しています（うち本文が残っていたのは6件で，残りはタイトルのみです）。
