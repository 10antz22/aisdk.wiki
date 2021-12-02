[クイックスタート](https://github.com/10antz22/aisdk/wiki/%E3%82%AF%E3%82%A4%E3%83%83%E3%82%AF%E3%82%B9%E3%82%BF%E3%83%BC%E3%83%88(%E6%97%A5%E6%9C%AC%E8%AA%9E))を最初にお読みになることをお勧めします，このAISDKの基本的な手順を理解したら、このドキュメントを読んでください。
***

　このドキュメントでは、iOS AI SDKを使用して、顔認識（マスク認識）、顔比較、物体認識、画像セグメンテーション、および超解像度機能を実現する方法を紹介します。
# 共通部分
　AI機能を統合する前に、iOS AI SDKをダウンロードし、SDKをプロジェクトに統合する必要があります。
[ここ](https://github.com/10antz22/aisdk/releases/download/v1.0/ios_aisdk_v1.zip)からiOS AI SDK圧縮ファイルをダウンロードし、iOSプロジェクトファオルだーに解凍します。次に、Xcodeでプロジェクトを右クリックし、`Add Files to`を選択して、iOS AI SDKフォルダーの参照をプロジェクトに追加します。
<br/><br/>
　次に、iOS AI SDKでは、AIモデルの呼び出し結果がデリゲートとして返されるため、AI関数を呼び出すページは`AntzModelDelegate`継承する必要があります。AIモデルが正常に呼び出されたとき、`inferenceSuccess()`メソッドで推論結果を返します。 AIモデルの呼び出しが失敗したとき、失敗の理由は`modelError()`メソッドで返されます。
```
extension ViewController: AntzModelDelegate{
    func inferenceSuccess(modelResult: ModelResult) {
        // Do something
        
    }
    
    func modelError(error: ModelError) {
        switch error{
        case let .modelFileLoadFailed(message):
            print(message)
        case let .labelFileLoadFailed(message):
            print(message)
        case let .interpreterInitializeFailed(message):
            print(message)
        case let .loadInputImageFailed(message):
            print(message)
        case let .modelInferenceError(message):
            print(message)
        case let .modelResultParseError(message):
            print(message)
        }
    }
}
```


# 顔認識（マスク認識）機能
### 1.必要なAIモデルをダウンロードする
　[モデルファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/facemask_v1.tflite)と[labelファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/facemask_v1.txt)をダウンロードし、ダウンロードされたファイルをプロジェクトに追加します。<br/>
### 2. AI SDKを初期化する
* modelCateogry:`MODEL_CATEGORY_FACE_DETECTION`
```
class ViewController: UIViewController {
  private var modelHandler: AntzModelHelper?
  
  override func viewDidLoad() {
    super.viewDidLoad()
    modelHandler =  AntzModelHelper(
        modelCategory: .MODEL_CATEGORY_FACE_DETECTION, modelDelegate: self
  )
}
```
### 3. AIモデルを呼び出し
　`inference()`を介してAIモデルを非同期的に呼び出します。パラメーターは、推論する必要のある画像です。
呼び出しが成功すると、推論結果が`inferenceSuccess()`メソッドに返されます。 AIモデルの呼び出しが失敗すると、失敗の理由が`modelError()`メソッドに返されます。
```
self.modelHandler?.inferenceAsync(onImage: image!)
```

# 顔比較機能
　顔比較機能には2つのAI機能が必要です。まず、顔認識機能で顔の座標を認識し、その座標に応じて顔の部分の画像を切り出し、顔の部分の画像を顔特徴値抽出AIモデルに転送します。 その後、顔の特徴値により、2枚の写真の顔が同一人物であるかどうかを判断することができます。<br/>
前編では顔認識機能について詳しく紹介しましたが、今回は顔特徴抽出機能の使い方のみを紹介します。
### 1.必要なAIモデルをダウンロードする
　[モデルファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/facenet_v1.tflite)をダウンロードし、ダウンロードされたファイルをプロジェクトに追加します。<br/>
### 2. AI SDKを初期化する
* modelCateogry:`MODEL_CATEGORY_FACE_MOBILENET`
```
class ViewController: UIViewController {
  private var modelHandler: AntzModelHelper?
  
  override func viewDidLoad() {
    super.viewDidLoad()
    modelHandler =  AntzModelHelper(
        modelCategory: .MODEL_CATEGORY_FACE_MOBILENET, modelDelegate: self
  )
}
```
### 3. AIモデルを呼び出し
　`inference()`を介してAIモデルを非同期的に呼び出します。パラメーターは、推論する必要のある画像です。
呼び出しが成功すると、推論結果が`inferenceSuccess()`メソッドに返されます。 AIモデルの呼び出しが失敗すると、失敗の理由が`modelError()`メソッドに返されます。
2つの顔画像に対して`inference()`を呼び出した後、2つの顔の特徴値を取得し、2つの特徴値のユークリッド距離を計算します。距離が小さいほど、2つの類似性が高くなります。高い方を向いています。 一般的に、距離が0.9未満の場合、同じ人物である可能性が高くなります。
```
self.modelHandler?.inferenceAsync(onImage: image!)
```

# 物体認識機能
### 1.必要なAIモデルをダウンロードする
　[モデルファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/object_detection_v1.tflite)と[labelファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/object_detection_v1.txt)をダウンロードし、ダウンロードされたファイルをプロジェクトに追加します。<br/>
### 2. AI SDKを初期化する
* modelCateogry:`MODEL_CATEGORY_OBJECT_DETECTION`
```
class ViewController: UIViewController {
  private var modelHandler: AntzModelHelper?
  
  override func viewDidLoad() {
    super.viewDidLoad()
    modelHandler =  AntzModelHelper(
        modelCategory: .MODEL_CATEGORY_OBJECT_DETECTION, modelDelegate: self
  )
}
```
### 3. AIモデルを呼び出し
　`inference()`を介してAIモデルを非同期的に呼び出します。パラメーターは、推論する必要のある画像です。
呼び出しが成功すると、推論結果が`inferenceSuccess()`メソッドに返されます。 AIモデルの呼び出しが失敗すると、失敗の理由が`modelError()`メソッドに返されます。
```
self.modelHandler?.inferenceAsync(onImage: image!)
```

# 画像セグメンテーション機能
### 1.必要なAIモデルをダウンロードする
　[モデルファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/segmentation_v1.tflite)と[labelファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/segmentation_v1.txt)をダウンロードし、ダウンロードされたファイルをプロジェクトに追加します。<br/>
### 2. AI SDKを初期化する
* modelCateogry:`MODEL_CATEGORY_IMAGE_SEGMENTATION`
```
class ViewController: UIViewController {
  private var modelHandler: AntzModelHelper?
  
  override func viewDidLoad() {
    super.viewDidLoad()
    modelHandler =  AntzModelHelper(
        modelCategory: .MODEL_CATEGORY_IMAGE_SEGMENTATION, modelDelegate: self
  )
}
```
### 3. AIモデルを呼び出し
　`inference()`を介してAIモデルを非同期的に呼び出します。パラメーターは、推論する必要のある画像です。
呼び出しが成功すると、推論結果が`inferenceSuccess()`メソッドに返されます。 AIモデルの呼び出しが失敗すると、失敗の理由が`modelError()`メソッドに返されます。
```
self.modelHandler?.inferenceAsync(onImage: image!)
```

# 超解像度機能
### 1.必要なAIモデルをダウンロードする
　[モデルファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/sr_v1.tflite)をダウンロードし、ダウンロードされたファイルをプロジェクトに追加します。<br/>
### 2. AI SDKを初期化する
* modelCateogry:`MODEL_CATEGORY_SUPER_RESOLUTION`
```
class ViewController: UIViewController {
  private var modelHandler: AntzModelHelper?
  
  override func viewDidLoad() {
    super.viewDidLoad()
    modelHandler =  AntzModelHelper(
        modelCategory: .MODEL_CATEGORY_SUPER_RESOLUTION, modelDelegate: self
  )
}
```
### 3. AIモデルを呼び出し
　`inference()`を介してAIモデルを非同期的に呼び出します。パラメーターは、推論する必要のある画像です。
呼び出しが成功すると、推論結果が`inferenceSuccess()`メソッドに返されます。 AIモデルの呼び出しが失敗すると、失敗の理由が`modelError()`メソッドに返されます。
```
self.modelHandler?.inferenceAsync(onImage: image!)
```