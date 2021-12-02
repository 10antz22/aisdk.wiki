[クイックスタート](https://github.com/10antz22/aisdk/wiki/%E3%82%AF%E3%82%A4%E3%83%83%E3%82%AF%E3%82%B9%E3%82%BF%E3%83%BC%E3%83%88(%E6%97%A5%E6%9C%AC%E8%AA%9E))を最初にお読みになることをお勧めします。このAISDKの基本的な手順を理解したら、このドキュメントをお読みください。
***

　このドキュメントでは、Android AI SDKを使用して、顔認識（マスク認識）、顔比較、物体認識、画像セグメンテーション、および超解像度機能を実現する方法を紹介します。
# 共通部分
　AI機能を統合する前に、Flutter AI SDKをダウンロードし、SDKをプロジェクトに統合する必要があります。
[ここ](https://github.com/10antz22/aisdk/releases/download/v1.0/flutter_aisdk_v1.zip)からFlutter AI SDK圧縮ファイルをダウンロードし、Flutterプロジェクトフォルダーに解凍します。
flutterプロジェクトの`pubspec.yaml`ファイルを開いて，`dependencies`の下部にAI SDKを導入します。pathはSDKを解凍する位置です。
```
  aisdk:
      path: ../aisdk
```
# 顔認識（マスク認識）機能
### 1.必要なAIモデルをダウンロードする
　[モデルファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/facemask_v1.tflite)と[labelファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/facemask_v1.txt)をダウンロードし、プロジェクトの`assets`フォルダーに置いておきます。例えば`assets/models/`フォルダーの中など。<br/>
　flutterプロジェクトの`pubspec.yaml`ファイルを開いて、`assets`の下部にAIモデルファイルの位置を追加します。
```
  assets:
    - assets/facemask_v1.tflite
    - assets/facemask_v1.txt
```
### 2. AI SDKを初期化する
* modelPath:モデルファイルのパス
* labelPath:labelファイルのパス
* modelCateogry:`Aisdk.MODEL_CATEGORY_FACE_DETECTION`
```
  import 'package:aisdk/aisdk.dart';
  @override
  void initState() {
    super.initState();
    initAISDK();
  }

  Future<void> initAISDK() async {
    Map resultMap = await Aisdk.init(
        modelPath: "assets/models/facemask_v1.tflite", modelCateogry: Aisdk.MODEL_CATEGORY_FACE_DETECTION, labelPath: "assets/models/facemask_v1.txt");
    print("initAISDK:$resultMap");
  }
```
### 3. AIモデルを呼び出す
　`inferenceOnImage()`を介してAIモデルを呼び出します。パラメーターは、推論する必要のある画像です。呼び出しが成功すると、画像内のすべての顔の座標位置と、マスクが着用されているかどうかが返されます。
```
    Map resultMap = await Aisdk.inferenceOnImage(path: imageFilePath);
    if (resultMap["error"] != null) {
      print("失敗しました:${resultMap["error"]}");
    } else {
      List<dynamic> resultList = resultMap["result"];
      faceList = [];
      for (dynamic faceInfo in resultList) {
        Map faceMap = faceInfo;
        Face face = Face();
        face.x = faceMap["x"];
        face.y = faceMap["y"];
        face.w = faceMap["w"];
        face.h = faceMap["h"];
        face.confidence = faceMap["confidence"];
        face.hasMask = faceMap["className"] == "mask";

        faceList.add(face);
      }
      setState(() {});
    }
```
# 顔比較機能
　顔比較機能には2つのAI機能が必要です。まず、顔認識機能で顔の座標を認識し、その座標に応じて顔の部分の画像を切り出し、顔の部分の画像を顔特徴値抽出AIモデルに転送します。 その後、顔の特徴値により、2枚の写真の顔が同一人物であるかどうかを判断することができます。<br/>
　前編では顔認識機能について詳しく紹介しましたが、今回は顔特徴抽出機能の使い方のみを紹介します。
### 1.AIモデルをダウンロードする
　[モデルファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/facenet_v1.tflite)をダウンロードし、プロジェクトの`assets`フォルダーに置いておきます。 例えば`assets/models/`フォルダーの中など。<br/>
　flutterプロジェクトの`pubspec.yaml`ファイルを開いて、`assets`の下部にAIモデルファイルの位置を追加します。
```
  assets:
    - assets/facenet_v1.tflite
```
### 2. AI SDKを初期化する
* modelPath:モデルファイルのパス
* labelPath:""
* modelCateogry:`Aisdk.MODEL_CATEGORY_FACE_MOBILENET`
```
  import 'package:aisdk/aisdk.dart';
  @override
  void initState() {
    super.initState();
    initAISDK();
  }

  Future<void> initAISDK() async {
    Map resultMap = await Aisdk.init(modelPath: "assets/models/facenet_v1.tflite", modelCateogry: Aisdk.MODEL_CATEGORY_FACE_MOBILENET, labelPath: "");
    print("initFaceMobileNetModel:$resultMap");
  }
```
### 3. AIモデルを呼び出す
　`inferenceOnImage()`を介してAIモデルを呼び出します。パラメーターは、推論する必要のある画像です。呼び出しが成功すると、顔の特徴値が返されます。
```
  Future<List<double>> callFaceMobileNet(String imagePath) async {
    Map resultMap = await Aisdk.inferenceOnImage(path: imagePath);
    if (resultMap["error"] != null) {
      print("失敗しました:${resultMap["error"]}");
      return null;
    } else {
      List<dynamic> resultList = resultMap["result"];
      List<double> faceFeature = List<double>.from(resultList);
      return faceFeature;
    }
  }
```
### 4. 顔の特徴値を比較する
　`callFaceMobileNet()`メソッドを呼び出すことにより、2つの顔画像の特徴値が取得され、2つの顔特徴値間の距離が計算されます。距離が小さいほど、類似性が高くなります。 一般的に、距離が0.9未満の場合、同じ人物である可能性が高くなります。
```
List<double> face1Vector = await callFaceMobileNet(savedFace1FilePath);
List<double> face2Vector = await callFaceMobileNet(savedFace2FilePath);
if (face1Vector != null && face2Vector != null) {
  double distance = compareTwoFace(face1Vector, face2Vector);
  resultText = "顔距離：$distance";
  if (distance <= 0.9) {
    resultText += ",同じ人である可能性が高い";
  } else {
    resultText += ",違う人である可能性が高い";
  }
} else {
  resultText = "顔の特徴量抽出失敗しました";
}
```
```
double simDistance(List<double> vector1, List<double> vector2) {
  double distance = 0;
  if (vector1.length == vector2.length) {
    for (int i = 0; i < vector1.length; i++) {
      double temp = pow((vector1[i] - vector2[i]), 2);
      distance += temp;
    }
    distance = sqrt(distance);
  }
  return distance;
}

double compareTwoFace(List<double> faceVector, List<double> otherFaceToken) {
  double distance = simDistance(faceVector, otherFaceToken);
  return distance;
}
```

# 物体認識機能
### 1.必要なAIモデルをダウンロードする
　[モデルファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/object_detection_v1.tflite)と[labelファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/object_detection_v1.txt)をダウンロードし、プロジェクトの`assets`フォルダーに置いておきます。例えば`assets/models/`フォルダーの中など。<br/>
　flutterプロジェクトの`pubspec.yaml`ファイルを開いて、`assets`の下部にAIモデルファイルの位置を追加します。
```
  assets:
    - assets/object_detection_v1.tflite
    - assets/object_detection_v1.txt
```
### 2. AI SDKを初期化する
* modelPath:モデルファイルのパス
* labelPath:labelファイルのパス
* modelCateogry:`Aisdk.MODEL_CATEGORY_OBJECT_DETECTION`
```
  import 'package:aisdk/aisdk.dart';
  @override
  void initState() {
    super.initState();
    initAISDK();
  }

  Future<void> initAISDK() async {
    Map resultMap = await Aisdk.init(
        modelPath: "assets/models/object_detection_v1.tflite",
        modelCateogry: Aisdk.MODEL_CATEGORY_OBJECT_DETECTION,
        labelPath: "assets/models/object_detection_v1.txt");
    print("initAISDK:$resultMap");
  }
```
### 3. AIモデルを呼び出す
　`inferenceOnImage()`を介してAIモデルを呼び出します。パラメーターは、推論する必要のある画像です。呼び出しが成功すると、画像内のすべての識別可能なオブジェクトの座標位置、信頼水準、および名前が返されます。
```
Map resultMap = await Aisdk.inferenceOnImage(path: imagePath);
if (resultMap["error"] != null) {
  print("失敗しました:${resultMap["error"]}");
} else {
  List<dynamic> resultList = resultMap["result"];
  objList = [];
  for (dynamic objInfo in resultList) {
    Map objMap = objInfo;
    DetectObject obj = DetectObject();
    obj.x = objMap["x"];
    obj.y = objMap["y"];
    obj.w = objMap["w"];
    obj.h = objMap["h"];
    obj.confidence = objMap["confidence"];
    obj.label = objMap["className"];

    objList.add(obj);
  }
  setState(() {});
}
```

# 画像セグメンテーション機能
### 1.必要なAIモデルをダウンロードする
　[モデルファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/segmentation_v1.tflite)と[labelファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/segmentation_v1.txt)をダウンロードし、プロジェクトの`assets`フォルダーに置いておきます。例えば`assets/models/`フォルダーの中など。<br/>
　flutterプロジェクトの`pubspec.yaml`ファイルを開いて，`assets`の下部にAIモデルファイルの位置を追加します。
```
  assets:
    - assets/segmentation_v1.tflite
    - assets/segmentation_v1.txt
```
### 2. AI SDKを初期化する
* modelPath:モデルファイルのパス
* labelPath:labelファイルのパス
* modelCateogry:`Aisdk.MODEL_CATEGORY_IMAGE_SEGMENTATION`
```
  import 'package:aisdk/aisdk.dart';
  @override
  void initState() {
    super.initState();
    initAISDK();
  }

  Future<void> initAISDK() async {
    Map resultMap = await Aisdk.init(
        modelPath: "assets/models/segmentation_v1.tflite",
        modelCateogry: Aisdk.MODEL_CATEGORY_IMAGE_SEGMENTATION,
        labelPath: "assets/models/segmentation_v1.txt");
    print("initAISDK:$resultMap");
  }
```
### 3. AIモデルを呼び出す
　`inferenceOnImage()`を介してAIモデルを呼び出します。パラメーターは、推論する必要のある画像です。呼び出しが成功すると、各ピクセルに対応するカテゴリが `result`に返され、同時に`overlayImage`が直接表示に使用できるマスク画像を返します。
```
Map resultMap = await Aisdk.inferenceOnImage(path: imagePath);
if (resultMap["error"] != null) {
  print("失敗しました:${resultMap["error"]}");
  return null;
} else {
  this.resultMap = resultMap;
  List<dynamic> overlayImageData = resultMap["overlayImage"];
  img.Image overlayImage = img.decodeImage(overlayImageData);
  String maskFilePath = await saveImageToRandomPath(overlayImage);
  return maskFilePath;
}
```

# 超解像度機能
### 1.必要なAIモデルをダウンロードする
　[モデルファイル](https://github.com/10antz22/aisdk/releases/download/v1.0/sr_v1.tflite)をダウンロードし、プロジェクトの`assets`フォルダーに置いておきます。例えば`assets/models/`フォルダーの中など。<br/>
　flutterプロジェクトの`pubspec.yaml`ファイルを開いて、`assets`の下部にAIモデルファイルの位置を追加します。
```
  assets:
    - assets/sr_v1.tflite
```
### 2. AI SDKを初期化する
* modelPath:モデルファイルのパス
* labelPath:""
* modelCateogry:`Aisdk.MODEL_CATEGORY_SUPER_RESOLUTION`
```
  import 'package:aisdk/aisdk.dart';
  @override
  void initState() {
    super.initState();
    initAISDK();
  }

  Future<void> initAISDK() async {
    Map resultMap = await Aisdk.init(modelPath: "assets/models/sr_v1.tflite", modelCateogry: Aisdk.MODEL_CATEGORY_SUPER_RESOLUTION, labelPath: "");
    print("initAISDK:$resultMap");
  }
```
### 3. AIモデルを呼び出す
　超解像モデルは50x50ピクセルの画像に対してのみ超解像処理を実行できるため、大きな画像の場合、超解像処理のために複数の50x50画像に分割する必要があり、最後にすべての画像をマージして最終的な画像を取得します。
```
Future<String> callSRModel(img.Image oriImage) async {
  int oriImageWidth = oriImage.width;
  int oriImageHeight = oriImage.height;
  int cropImgSize = 50;
  int destSize = cropImgSize * 4;
  int xSplit = (oriImageWidth / cropImgSize).floor() + (oriImageWidth % cropImgSize == 0 ? 0 : 1);
  int ySplit = (oriImageHeight / cropImgSize).floor() + (oriImageHeight % cropImgSize == 0 ? 0 : 1);
  bool xHasEnd = oriImageWidth % cropImgSize == 0 ? false : true;
  bool yHasEnd = oriImageHeight % cropImgSize == 0 ? false : true;

  print("oriImageWidth:$oriImageWidth, oriImageHeight:$oriImageHeight, xSplit:$xSplit, ySplit:$ySplit");

  int destImageWidth = (xSplit - 1) * destSize + (!xHasEnd ? destSize : (oriImageWidth % cropImgSize) * 4);
  int destImageHeight = (ySplit - 1) * destSize + (!yHasEnd ? destSize : (oriImageHeight % cropImgSize) * 4);
  img.Image destImage = img.Image(destImageWidth, destImageHeight, channels: img.Channels.rgb);

  for (int x = 0; x < xSplit; x++) {
    for (int y = 0; y < ySplit; y++) {
      int xStart = x * cropImgSize;
      int xEnd = xStart + cropImgSize;
      if (xHasEnd && x == xSplit - 1) {
        xEnd = oriImageWidth;
      }
      int yStart = y * cropImgSize;
      int yEnd = yStart + cropImgSize;
      if (yHasEnd && y == ySplit - 1) {
        yEnd = oriImageHeight;
      }
      img.Image lrImage = img.copyCrop(oriImage, xStart, yStart, xEnd - xStart, yEnd - yStart);
      if (lrImage.width != cropImgSize || lrImage.height != cropImgSize) {
        lrImage = img.copyResize(lrImage, height: cropImgSize, width: cropImgSize);
      }

      print("lrImage width:${lrImage.width}, height:${lrImage.height}");
      double mean = 0.0;
      double std = 1.0;

      Map resultMap = await Aisdk.inferenceOnBinary(binary: await convertImageLibtoUint8List(lrImage));
      if (resultMap["error"] != null) {
        print("失敗しました:${resultMap["error"]}");
        return null;
      } else {
        List<dynamic> srImageBytes = resultMap["result"];
        img.Image srImage;
        if (Platform.isAndroid) {
          srImage = img.decodeImage(srImageBytes);
        } else {
          srImage = doubleListToImage(srImageBytes, destSize);
          srImage = img.copyRotate(srImage, 90);
          srImage = img.flip(srImage, img.Flip.horizontal);
        }

        print("srImage width:${srImage.width}, height:${srImage.height}, length:${srImageBytes.length}");

        if ((xEnd - xStart != cropImgSize) || ((yEnd - yStart) != cropImgSize)) {
          srImage = img.copyResize(srImage, width: (xEnd - xStart) * 4, height: (yEnd - yStart) * 4);
        }

        destImage = img.drawImage(destImage, srImage, dstX: x * destSize, dstY: y * destSize, dstW: srImage.width, dstH: srImage.height);
      }
    }
  }

  String destImageFilePath = await saveImageToRandomPath(destImage);
  print("sr image dest file path:$destImageFilePath");
  return destImageFilePath;
}

img.Image doubleListToImage(List<dynamic> buffer, int outputSize, {double mean = 0.0, double std = 1.0, bool isFlip = false}) {
  img.Image resultImage = img.Image(outputSize, outputSize);
  print("data length:${buffer.length}");
  int pixelIndex = 0;
  for (var i = 0; i < outputSize; i++) {
    for (var j = 0; j < outputSize; j++) {
      int red = clipColor((buffer[pixelIndex++] * std + mean).round());
      int green = clipColor((buffer[pixelIndex++] * std + mean).round());
      int blue = clipColor((buffer[pixelIndex++] * std + mean).round());
      int color = img.getColor(red, green, blue);
      if (isFlip) {
        resultImage.setPixel(j, i, color);
      } else {
        resultImage.setPixel(i, j, color);
      }
    }
  }
  return resultImage;
}
```

