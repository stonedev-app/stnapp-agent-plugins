# stnapp-obsidian

Obsidianのノートを扱うスキル集です。

| スキル | 呼び出し | 内容 |
| --- | --- | --- |
| knowledge-note | `/stnapp-obsidian:knowledge-note` | 作業中に出てきた知識を、出典付きの短いノートにしてvaultに残す |
| note-lookup | `/stnapp-obsidian:note-lookup` | 頼まれたときにvaultのノートを読み、その内容をもとに答える |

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
- 「今日はここまで」のようにセッションを終えると伝えると、その日に出てきた、また使えそうな話題を一覧にして、Claudeからノートに残すか提案します。
- 下書きに書く事実はすべて出典で確かめ、確かめたページのリンクを載せます。
- 保存の前に必ず下書きを見せ、OKをもらってから保存します。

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

# note-lookup

vaultに残したノートを、Claudeに読ませて答えさせるskillです。「vault見て」「Obsidian見て」のように頼んだときだけ動き、頼まなければ使われません。

- まずノートの`summary`と`context`を見て候補を絞り、合うノートだけ本文を読みます。
- 答えには、根拠にしたノートの題とファイル名を示します。
- ノートに書いてあることと、Claudeが補ったことは分けて示します。
- 合うノートがなければ、見つからなかったと伝えます。
- ノートは読むだけで、書き換えません。
