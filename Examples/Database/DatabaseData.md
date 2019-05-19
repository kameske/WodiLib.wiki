# DBデータ

## インスタンスの生成

```chsarp
var databaseDat = new WodiLib.Database.DatabaseDat();
```

上記で生成した ```databaseDat``` でDBデータファイルひとつ分のデータを扱います。

この方法でインスタンスを生成した場合、 ```DBKind``` プロパティには null が設定されています。ファイルを読み込んでインスタンスを生成した場合は ```DBKind``` プロパティには対応するDB種別が設定されます。

## DB格納データの管理

DBに格納されたデータは```DatabaseDat.DBDataSettingList[X].SettingValuesList```プロパティで管理されます。

```SettingValuesList```プロパティ（```DBItemValuesList```クラス）は [データID][項目ID]の2次元配列になっています。

### データの追加

```DBItemValuesList```クラスのインスタンスに```DBItemValueList```クラスのインスタンスを追加することでデータの追加が可能ですが、追加しようとする```DBItemValueList```インスタンスの持つ項目リストが```DBItemValuesList```インスタンスの項目リストと異なる場合、追加できません。

例えば以下のようなデータの場合、追加に失敗します。

```csharp
WodiLib.Database.DBItemValuesList valuesList = MakeItemValuesList()
// valuesList の値種別は項目0から順番に [String, Int, Int] とする

var items = new WodiLib.Database.DBItemValueList();
items.AddRange(new List<WodiLib.Database.DBItemValue>{
    (DBValueString) "AAA", (DBValueString)"BBB", (DBValueInt) 10
});
// dstList の値種別は項目0から順番に [String, String, Int] となる

// NG （項目1の値種別が異なるため）
valuesList.Add(items);
```
これを回避するために、また後述の項目追加処理を円滑にするためにも、データ追加用の```DBItemValueList```インスタンスは```DBItemValuesList```インスタンスから生成することをおすすめします。

```csharp
WodiLib.Database.DBItemValuesList valuesList = MakeItemValuesList()
// valuesList の値種別は項目0から順番に [String, Int, Int] とする

WodiLib.Database.IFixedLengthDBItemValueList items = valuesList.CreateValueListInstance();
// items の値種別は項目0から順番に [String, Int, Int] となっている

// OK （項目の値種別が一致するため、追加できる）
valuesList.Add(items);
```

### 項目の追加

項目の追加は```DBItemValuesList```クラスのインスタンスに対して行います。

```csharp
WodiLib.Database.DBItemValuesList valuesList = MakeItemValuesList()
// valuesList の値種別は項目0から順番に [String, Int, Int] とする

valuesList.AddField(DBItemType.String);
// valuesList の値種別は項目0から順番に [String, Int, Int, String] となる。
```

上記の処理で、```valuesList```が保有するすべての```DBItemValueList```インスタンスおよび```valuesList```が生成したすべての```DBItemValueList```インスタンスインスタンスに対して項目が追加されます。

例）
```csharp
WodiLib.Database.DBItemValuesList valuesList = MakeItemValuesList()
// valuesList の値種別は項目0から順番に [String, Int, Int] とする

WodiLib.Database.IFixedLengthDBItemValueList items = valuesList.CreateValueListInstance();
// items の値種別は項目0から順番に [String, Int, Int] となっている

valuesList.AddField(DBItemType.String);
// valuesList, items の値種別はどちらも項目0から順番に [String, Int, Int, String] となる。

var data0 = valuesList[0];
// data0 の値種別も項目0から順番に [String, Int, Int, String] となる。
```

# DBプロジェクト

## インスタンスの生成

```chsarp
var databaseProject = new WodiLib.Database.DatabaseDat();
```

上記で生成した ```databaseProject``` でDBプロジェクトファイルひとつ分のデータを扱います。

# DBタイプファイルデータ

## インスタンスの生成

```chsarp
var dbType = new WodiLib.Database.DBType();
```

上記で生成した ```dbType``` でDBタイプファイルひとつ分のデータを扱います。

# DBデータファイルデータ

## インスタンスの生成

```chsarp
var dbData = new WodiLib.Database.DBData();
```

上記で生成した ```dbData``` でDBデータファイルひとつ分のデータを扱います。

# DBタイプセット

## インスタンスの生成

```chsarp
var dbTypeSet = new WodiLib.Database.DBTypeSet();
```

上記で生成した ```dbTypeSet``` でDBタイプセットファイルひとつ分のデータを扱います。

# マージデータ

ウディタのデータベースは```DatabaseDat```および```DatabaseProject```をセットとして扱います。

WodiLibではこれらのデータを纏めて扱うためのクラスを提供します。

## インスタンス生成

```csharp
var databaseMergedData = new WodiLib.Database.DatabaseMergedData();
```

DBデータファイル、DBプロジェクトファイルを指定してデータを読み込むこともできます。

```csharp
WodiLib.IO.ChangeableDatabaseDatFilePath datFilePath = "読み込む可変DBデータファイルのパス";
WodiLib.IO.ChangeableDatabaseProjectFilePath projectFilePath = "読み込む可変DBプロジェクトファイルのパス";

var reader = new WodiLib.IO.DatabaseMergedDataReader(datFilePath, projectFilePath);
var databaseMergedData = reader.ReadSync();
```
