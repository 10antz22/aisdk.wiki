建议您首先阅读[快速开始](https://github.com/10antz22/aisdk/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)后，理解了本AI SDK的基本步骤后，再来阅读本文档。
***

本文档将介绍如何使用flutter AI SDK来实现人脸识别（口罩识别），人脸比对，物体识别，图像分割，超分辨率功能。
# 共通部分
集成任意AI功能前，需要下载Flutter AI SDK并且将SDK集成到项目中。
从[这里](https://github.com/10antz22/aisdk/releases/download/v1.0/flutter_aisdk_v1.zip)下载Flutter AI SDK压缩包，将压缩包解压到flutter项目文件夹。
打开flutter项目的`pubspec.yaml`文件，在`dependencies`下方导出AI SDK， path为SDK压缩包解压的路径。
```
  aisdk:
      path: ../aisdk
```
# 人脸识别（口罩识别）功能
### 1.下载所需要的AI模型
下载[模型文件](https://github.com/10antz22/aisdk/releases/download/v1.0/facemask_v1.tflite)和[label文件](https://github.com/10antz22/aisdk/releases/download/v1.0/facemask_v1.txt)，然后将这两个文件放到项目目录的`assets`目录下， 如`assets/models/`目录下。<br/>
打开flutter项目的`pubspec.yaml`文件，在`assets`下方声明新加入的两个文件。
```
  assets:
    - assets/facemask_v1.tflite
    - assets/facemask_v1.txt
```
### 2. 初始化AI SDK
* modelPath:人脸识别模型对应的路径
* labelPath:人脸识别的label文件路径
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
### 3. 调用AI模型
　　通过inferenceOnImage调用AI模型，参数为推理图片的路径。
　　调用成功后，返回了图片中所有的人脸的坐标位置，以及是否佩戴了口罩。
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
# 人脸比对功能
　　人脸比对功能需要用到两个AI功能，首先需要通过人脸识别功能识别出图片中的人脸坐标，然后根据坐标将人脸部分图片切出，将人脸部分图片传人脸特征值提取的AI模型，得到人脸对应的特征值。 之后就可以根据人脸的特征值来判断两张图片中的人脸是否是同一个人。<br/>
　　上一部分已经详细的介绍了人脸识别的功能，本部分只介绍如何使用人脸特征提取功能。
### 1.下载所需要的AI模型
下载[模型文件](https://github.com/10antz22/aisdk/releases/download/v1.0/facenet_v1.tflite)，然后将文件放到项目目录的`assets`目录下， 如`assets/models/`目录下。<br/>
打开flutter项目的`pubspec.yaml`文件，在`assets`下方声明新加入的两个文件。
```
  assets:
    - assets/facenet_v1.tflite
```
### 2. 初始化AI SDK
* modelPath:人脸特征提取模型对应的路径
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
### 3. 调用AI模型
通过inferenceOnImage调用AI模型，参数为人脸图片的路径。
调用成功后，返回了人脸的特征值。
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
### 4. 比较人脸特征值
通过调用`callFaceMobileNet()`方法，得到了两张人脸图片的特征值，然后计算得出两张人脸特征值的距离，距离越小代表相似度越高。一般来说，如果距离小于0.9，是同一个人的可能性较高。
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

# 物体识别功能
### 1.下载所需要的AI模型
下载[模型文件](https://github.com/10antz22/aisdk/releases/download/v1.0/object_detection_v1.tflite)和[label文件](https://github.com/10antz22/aisdk/releases/download/v1.0/object_detection_v1.txt)，然后将这两个文件放到项目目录的`assets`目录下， 如`assets/models/`目录下。<br/>
打开flutter项目的`pubspec.yaml`文件，在`assets`下方声明新加入的两个文件。
```
  assets:
    - assets/object_detection_v1.tflite
    - assets/object_detection_v1.txt
```
### 2. 初始化AI SDK
* modelPath:模型文件对应的路径
* labelPath:label文件路径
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
### 3. 调用AI模型
　　通过inferenceOnImage调用AI模型，参数为推理图片的路径。
　　调用成功后，返回了图片中所有的可识别物体的坐标位置，置信度以及物体的名称。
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

# 物体识别功能
### 1.下载所需要的AI模型
下载[模型文件](https://github.com/10antz22/aisdk/releases/download/v1.0/object_detection_v1.tflite)和[label文件](https://github.com/10antz22/aisdk/releases/download/v1.0/object_detection_v1.txt)，然后将这两个文件放到项目目录的`assets`目录下， 如`assets/models/`目录下。<br/>
打开flutter项目的`pubspec.yaml`文件，在`assets`下方声明新加入的两个文件。
```
  assets:
    - assets/object_detection_v1.tflite
    - assets/object_detection_v1.txt
```
### 2. 初始化AI SDK
* modelPath:模型文件对应的路径
* labelPath:label文件路径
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
### 3. 调用AI模型
　　通过inferenceOnImage调用AI模型，参数为推理图片的路径。
　　调用成功后，返回了图片中所有的可识别物体的坐标位置，置信度以及物体的名称。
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



