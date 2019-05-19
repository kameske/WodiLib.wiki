# イベントコマンドリスト

## インスタンス生成

```chsarp
var commands = new WodiLib.Event.EventCommand.EventCommandList();
```

上記で生成した ```commands``` でマップイベント1ページ/コモンイベントひとつ分のイベントコマンドリストを扱います。

## 制限

マップファイル、またはコモンイベントをファイルに書き出す際に、EventCommandListの最終要素が ```WodiLib.Event.EventCommand.Blank```（空白行を示すイベントコマンド）である必要があります。
