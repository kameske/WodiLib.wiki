WodiLib内で使用するリストについて。

# 基本概念

WodiLibが外部公開するリストはいずれも "XXXList" の名称で定義されたクラスです。

これらのクラスは、いずれも ```IList<T>``` をインタフェースとして持つ独自クラスになっています。
ただし、使用方法については標準APIの ```List<T>```と変わりありません。

各リストは要素数の上限/下限が設けられています。例えばコモンイベントを扱う ```CommonEventList``` の場合、要素数の上限は10000、下限は1となっています。
この設定はウディタの機能に準拠しています。

# ```List<T>``` にはない独自メソッド

各リストは ```List<T>``` にはない独自のメソッドを持っています。

以下に該当するメソッドと使用例を紹介します。

## ```AdjustLength(int length)```

リストの要素数を、引数で指定された数に合わせます。

この操作によって要素数を増やす必要に迫られた場合は要素のデフォルト値を充足します。要素数を減らす必要に迫られた場合はリストの末尾から要素を除去します。

例）
```csharp
var list = new DBItemValueList(new List<DBValueInt> { 1, 2, 3 }); // list = [1, 2, 3]
list.AdjustLength(5); // list = [1, 2, 3, 0, 0]

var list2 = new DBItemValueList(new List<DBValueInt> { 1, 2, 3, 4 }); // list2 = [1, 2, 3, 4]
list.AdjustLength(2); // list2 = [1, 2]
```

## ```Overwrite(int index, IReadonlyList<T> list)```

引数で指定されたインデックスを起点に、引数で与えられたリストを set または add します。

```csharp
var list = new DBItemValueList(new List<DBValueInt> { 1, 2, 3, 4 }); // list = [1, 2, 3, 4]
var dstList = new DBItemValueList(new List<DBValueInt> { 10, 11, 12, 13 }); // dstList = [10, 11, 12, 13]

list.Overwrite(2, list); 
// list = [1, 2, 10, 11, 12, 13]
//               ^^^^^^  ¯¯¯¯¯¯
// ^^部：set
// ¯¯部：add
```

# リストイベントハンドラ

リストに対して操作を行った場合に呼び出されるイベントを設定することができます。

設定できるイベントハンドラと呼び出される契機は以下のとおりです。

- ```OnSetItemHandler```
  - インデクサによる要素のセット
  - ```Overwrite()```メソッドによる要素の上書き
- ```OnInsertItemHandler```
  - ```Add()```、```AddRange```メソッドによる要素の追加
  - ```Insert()```、```InsertRange```メソッドによる要素の挿入
  - ```AdjustLength()```メソッドによる要素の追加
  - ```Overwrite()```メソッドによる要素の追加
- ```OnRemoveItemHandler```
  - ```Remove()```、```RemoveAt()```、```RemoveRange()```メソッドによる要素の除去
  - ```AdjustLength()```メソッドによる要素の除去
- ```OnClearItemHandler```
  - ```Clear()```メソッドによるクリア

## ハンドラ生成

```csharp
var tag = "イベントタグ";
var canDelete = true;
var enabled = true;
var canChangeEnabled = true;
var handler = new WodiLib.Sys.OnSetItemHandler<string>(
    (index, item) => { 
        System.Console.WriteLine($"list[{index}] setted {item}.");
    },
    tag, canDelete, enabled, canChangeEnabled
)
```

## イベント登録

イベントを登録するには、各リストクラスが持つ ```XXXItemHandlerList```プロパティにイベントハンドラを追加してください。

## イベント無効化

イベントハンドラの```Enabled```プロパティに```false```を設定することでイベントを一時的に無効化できます。

ただし、```CanChangeEnabled```プロパティが```false```の場合、```Enabled```プロパティに```false```を設定することはできません。

## イベントの解除

イベントハンドラリストから除去することでイベントを解除することができます。

ただし、```CanDelete```が```false```の場合、そのイベントを解除することはできません。