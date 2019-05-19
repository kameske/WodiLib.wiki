ファイルデータの扱い方について。

# 基本概念

ファイルの読み込み/書き出しは、操作したいデータを扱う XXXFile クラス（以下"ファイルクラス”と呼ぶ）のインスタンスを介して行います。

これらのクラスは名前空間 ```WodiLib.IO``` に配置されています。

例えば、マップファイルを操作する場合、 ```WodiLib.IO.MpsFile``` クラスを介して操作します。

# ファイル読み込み

ファイルの読み込みはファイルクラスの ```ReadSync()``` メソッドまたは ```ReadAsync()``` メソッドを呼び出します。

```csharp
const filePath = "読み込むファイルのパス";
var mpsFile = new MpsFile(filePath);

// 同期処理で読み込む場合
var data = mpsFile.ReadSync();
// 非同期処理で読み込む場合
// var data = await mpsFile.ReadAsync();
```

一度読み込んだデータはファイルインスタンスのプロパティにも登録されます。

```csharp
mpsFile.ReadSync();
// ...(中略)...
var data = mpsFile.MapData;
```

同じファイルインスタンスに対して複数回``ReadSync()``` メソッドまたは ```ReadAsync()``` メソッドを実行した場合、エラーが発生することに注意してください。

```csharp
const filePath = "読み込むファイルのパス";
var mpsFile = new MpsFile(filePath);

// OK
var data = mpsFile.ReadSync();

// NG (thrown InvalidOperationException)
var data2 = mpsFile.ReadSync();
```

コンストラクタに指定するファイルパスは、そのデータにとって適切なファイル名である必要があります。
例えばマップファイルの場合、ファイル名は拡張子が ```.mps``` である必要があります。

```csharp
// OK
var titleMap = new MpsFile("./Data/MapData/TitleMap.mps");

// NG (thrown ArgumentException)
var unknownMap = new MpsFile("./Data/BasicData/DataBase.dat");
```

# ファイル書き出し

ファイルの書き出しはファイルクラスの ```WriteSync()``` メソッドまたは ```WriteAsync()``` メソッドを呼び出します。

```csharp
var outputData = new CommonFileData();
// ...（出力用にoutputDataにデータを設定）...
var filePath = "書き出すファイルパス";
var commonFile = new CommonFile(filePath);
// 同期処理で書き出す場合
commonFile.WriteSync(outputData);
// 非同期処理で書き出す場合
// await commonFile.WriteAsync();
```

# ファイルパスの制限

各ファイルクラスのコンストラクタに渡すことのできるファイルパスの条件は、正規表現の形で各ファイルクラスが公開しています。

```csharp
// DBタイプセットのファイルパス正規表現を取得
var regex = DBTypeSetFilePath.FilePathRegex;
```
