WodiLib内で使用しているロガーについて。

# 基本概念

```WodiLibLogger```クラスに```WodiLibLogHandler```クラスのインスタンスを設定することで、
WodiLib内で出力されるログを処理します。

```WodiLibLogger```に設定されたキー名を切り替えることで複数の設定を使用することが可能です。

ログの種類は以下のとおりです。

- Error
  - 内部で致命的なエラーが発生した場合（現在未使用）
- Warning
  - 致命的なエラーではないが、ウディタの機能に準拠しない値が設定された場合
- Info
  - 何かしらの処理に関する情報
- Debug
  - デバッグ用情報

デフォルトの設定では```Error```、```Warning```、```Info```がコンソールに出力され、```Debug```が無視されるよう設定されています。

# ログハンドラの登録

```WodiLibLogHandler```クラスのインスタンスを生成し、```WodiLibLogger```クラスに登録します。

```csharp
System.Action<string> errorAction = message => DoError(message);
System.Action<string> warningAction = message => DoWarning(message);
System.Action<string> infoAction = message => DoInfo(message);
System.Action<string> debugAction = message => DoDebug(message);

var logHandler = new WodiLib.Sys.Cmn.WodiLibLogHandler(
    errorAction, warningAction, infoAction, debugAction);

WodiLib.Sys.Cmn.WodiLibLogger.SetLogHandler(logHandler);
```

# キー名の管理

複数のログハンドラをキー名によって管理することができます。一度```WodiLibLogger```クラスに登録したログハンドラは、使用するキー名を切り替えることにより即座に反映させることが可能です。

```csharp
// ログハンドラをキー名付きで登録する
var keyName = "MyWodiLibLoggerKey";
var logHandler = MakeWodiLibLogHandler();

WodiLib.Sys.Cmn.WodiLibLogger.SetLogHandler(logHandler, keyName);

// 使用するキー名を切り替える
WodiLib.Sys.Cmn.WodiLibLogger.ChangeTargetKey(keyName);
```
