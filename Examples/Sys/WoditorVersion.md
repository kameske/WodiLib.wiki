WodiLibで対象にするウディタのバージョンについて。

# 基本概念

使用するウディタのバージョンは```VersionConfig```クラスで管理されています。

```VersionConfig```に設定されたキー名を切り替えることで複数の設定を使用することが可能です。

デフォルトではウディタの最新バージョンが設定されています。

# バージョン変更

```VersionConfig```クラスに```WoditorVersion```クラスのインスタンスを設定します。

```csharp
var setVersion = WodiLib.Sys.WoditorVersion.Ver2_00;

// バージョン変更
WidiLib.Sys.Cmn.VersionConfig.SetConfigWoditorVersion(setVersion);
```

# キー名の管理

複数のバージョン設定をキー名によって管理することができます。一度```VersionConfig```クラスに登録した設定は、使用するキー名を切り替えることにより即座に反映させることが可能です。

```csharp
// バージョン設定をキー名付きで登録する
var keyName = "MyVersionKye";
var setVersion = WodiLib.Sys.WoditorVersion.Ver2_02;

WidiLib.Sys.Cmn.VersionConfig.SetConfigWoditorVersion(setVersion, keyName);

// 使用するキー名を切り替える
WidiLib.Sys.Cmn.VersionConfig.ChangeTargetKey(keyName);
```
