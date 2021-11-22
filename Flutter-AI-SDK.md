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
### 1.下载人脸识别功能所需要的AI模型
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