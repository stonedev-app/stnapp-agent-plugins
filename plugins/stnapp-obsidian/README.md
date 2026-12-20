# stnapp-obsidian

Obsidianのノートを扱うスキル集です。

| スキル | 呼び出し | 内容 |
| --- | --- | --- |
| knowledge-note | `/stnapp-obsidian:knowledge-note` | 作業中に出てきた知識を、出典付きの短いノートにしてvaultに残す |

## インストール

Claude Codeでは、次のコマンドでインストールします。

```text
/plugin marketplace add stonedev-app/stnapp-agent-plugins
/plugin install stnapp-obsidian@stnapp-agent-plugins
```

## 設定

プラグインを有効にするときに、次の値を設定します。  
値は`settings.json`の`pluginConfigs`に保存され、  
このプラグインのスキルで共通に使います。  
あとから変更するときは`/config`で変更します。

| 項目 | 内容 | 初期値 |
| --- | --- | --- |
| `vault_path` | Obsidianのvaultの絶対パス | なし |
| `notes_dir` | ノートを置くフォルダ。vaultからの相対パス | `notes` |

`vault_path`は空のままでも有効にできます。空のときは、初めて使うときにClaudeがObsidianのvaultの一覧から候補を出し、選んだパスを設定に保存します。

# knowledge-note

Claude Codeの作業中に出てきた知識のうち、後でまた使えそうなもの(設定方法、仕組み、手順など)を、出典付きの短いノートにしてObsidianのvaultに残すskillです。

- ノートに残すよう頼むと、会話から下書きを作ります。
- セッションの終わりに、その日に出てきた、また使えそうな話題を一覧にして、Claudeからノートに残すか提案します(任意の設定)。
- 下書きに書く事実はすべて出典で確かめ、確かめたページのリンクを載せます。
- 保存の前に必ず下書きを見せ、OKをもらってから保存します。

## セッションの終わりに提案させる

`~/.claude/CLAUDE.md`に次の文面を足すと、セッションの終わりにClaudeが話題を一覧にして、ノートに残すか聞いてくるようになります。足さなければ、頼んだときだけ動きます。

```markdown
## Obsidianノート
- 作業中に出てきた知識のうち、後でまた使えそうなもの(設定方法、仕組み、手順、ツールの使い方など)を覚えておく。作業中は提案しない。
- 「ありがとう」「今日はここまで」など、セッションが終わりそうだと判断できたときだけ、たまった話題を一覧にして、/stnapp-obsidian:knowledge-noteでノートに残すかを一度だけ聞く。一覧には、話題ごとにどんな場面で使えそうかを1行で添える。判断できなければ聞かない。
- 断られた話題は再提案しない。
- ユーザーがノートに残すよう頼んだとき、または提案を承諾したときはstnapp-obsidian:knowledge-note skillを使う。
```

## ノートの書式

例: `2026-12-04-gitattributes-binary.md`

````markdown
---
created: 2026-12-04
aliases:
  - gitattributesのbinary指定
tags:
  - git
summary: binaryを指定すると、text=autoによる改行変換・テキスト差分・マージが無効になる
context: Obsidian vaultをgit管理する準備で.gitattributesを書いていたとき
---

# gitattributesのbinary指定

## 設定例

`.gitattributes`に書く内容:

```gitattributes
* text=auto eol=lf

# 画像は改行変換しない
*.png binary
*.jpg binary
```

## binaryとは

- **`binary`を付けたファイルは、改行変換・テキスト差分・マージの対象外になる。**
- 3つの属性をまとめてオフにする省略形で、次の2行は同じ意味になる。属性名の前の`-`は、その属性をオフにする。

```gitattributes
*.png binary
*.png -text -diff -merge
```

## 画像に付ける理由

- `text=auto`は、Gitがテキストと判定したファイルの改行を変換する。
- 画像がテキストと誤判定されると、中身が書き換わって壊れる。

## テキストかどうかの判定

ファイル全体を見て、次のどれかがあればバイナリとみなす。

- NULバイトがある
- 単独のCR(直後がLFでないCR)がある
- 制御文字が、印字できる文字の1/128より多い

## 出典
- [gitattributes](https://git-scm.com/docs/gitattributes)
- [git/convert.c](https://raw.githubusercontent.com/git/git/master/convert.c)
````

ファイル名は`2026-12-04-gitattributes-binary.md`のように、日付と英小文字の短い題をつなげます。日本語の題は`#`の見出しと`aliases`に入れるので、Obsidianのクイックスイッチャーで日本語でも探せます。

`obsidian:obsidian-markdown` skillが入っていれば、Obsidian形式の書き方はそれに従います。
