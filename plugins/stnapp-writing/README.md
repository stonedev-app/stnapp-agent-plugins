# stnapp-writing

文章を書く・整えるスキル集です。

| スキル | 呼び出し | 内容 |
| --- | --- | --- |
| doc-copyedit | `/stnapp-writing:doc-copyedit` | 文章(とくにAIが書いたもの)を、読み手に分かりやすい日本語に校閲する |

## インストール

Claude Codeでは、次のコマンドでインストールします。

```text
/plugin marketplace add stonedev-app/stnapp-agent-plugins
/plugin install stnapp-writing@stnapp-agent-plugins
```

# doc-copyedit

AIが書いた文章は、内容が正しくても読みにくいことが多くあります。説明しすぎ、ソースの写し、ばらばらな用語、確かめていない断定などです。doc-copyeditは、こうした癖を見つけて、読み手に分かりやすい文章に直すskillです。

- まず、何の文書で、誰が何のために読むかを判断します。直すかどうかは、その読み手を基準に決めます。
- いきなり直さず、問題点と直した後の案を見せ、OKをもらってから直します。
- 文章が説明しているソースや設定を先に読み、理由などの事実を確かめます。確かめられないことは「未確認」と示します。
- 用語を変えたら、関係する文書のほかの箇所も揃えます。

README、設計書、手順書、issue・PRの本文など、文書の種類は問いません。
