# stnapp-agent-plugins

AIエージェント向けのプラグイン集です。

## プラグイン

| プラグイン | 内容 |
| --- | --- |
| [stnapp-obsidian](plugins/stnapp-obsidian/) | Obsidianのノートを扱うスキル集 |
| [stnapp-writing](plugins/stnapp-writing/) | 文章を書く・整えるスキル集 |

使い方と設定は、各プラグインのREADMEを見てください。

## インストール

Claude Codeでは、次のコマンドでインストールします。

```text
/plugin marketplace add stonedev-app/stnapp-agent-plugins
/plugin install stnapp-obsidian@stnapp-agent-plugins
/plugin install stnapp-writing@stnapp-agent-plugins
```

更新を取り込むときは、次のコマンドを実行します。

```text
/plugin marketplace update stnapp-agent-plugins
```
