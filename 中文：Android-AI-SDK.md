建议您首先阅读[快速开始](https://github.com/10antz22/aisdk/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B(%E4%B8%AD%E6%96%87))后，理解了本AI SDK的基本步骤后，再来阅读本文档。
***

本文档将介绍如何使用iOS AI SDK来实现人脸识别（口罩识别），人脸比对，物体识别，图像分割，超分辨率功能。
# 共通部分
集成任意AI功能前，需要下载Android AI SDK并且将SDK集成到项目中。
从[这里](https://github.com/10antz22/aisdk/releases/download/v1.0/android_sdk_v1.zip)下载Android AI SDK压缩包，将压缩包解压到Android项目文件夹。
<br/><br/>
其次，在Android AI SDK中，AI模型的调用结果是采用delegate的方式返回的，所以调用AI功能的页面需要继承`AntzModelDelegate`, 当AI模型调用成功后， 会在`inferenceSuccess()`方法中返回推理结果。 当AI模型调用失败时，会在`modelError()`方法中返回失败的原因。
```
public class MainActivity extends AppCompatActivity implements AntzModelDelegate {

  @Override
  public void modelError(ModelErrorType errorType, String message) {
      Log.e("aisdk", "model error:"+message);
  }

  @Override
  public void inferenceSuccess(ModelResult result) {
      Log.i("aisdk", "inference success:"+result.inferenceTime);
      // Do something
  }
}
```

# 人脸识别（口罩识别）功能
### 1.下载所需要的AI模型
下载[模型文件](https://github.com/10antz22/aisdk/releases/download/v1.0/facemask_v1.tflite)和[label文件](https://github.com/10antz22/aisdk/releases/download/v1.0/facemask_v1.txt)，然后将这两个文件导入到项目中的assets文件夹中。<br/>
### 2. 初始化AI SDK
* modelCateogry:`AntzModelCategory.MODEL_CATEGORY_FACE_DETECTION`
```
public class MainActivity extends AppCompatActivity implements AntzModelDelegate {

  private AntzModelHelper modelHelper;

  @Override
  protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);

      modelHelper = new AntzModelHelper(
            context,
            AntzModelCategory.MODEL_CATEGORY_FACE_DETECTION,
            this
    )
  }
}
```
### 3. 调用AI模型
通过`inference()`异步调用AI模型，参数为需要推理的图片。
调用成功后，会在`inferenceSuccess()`方法中返回推理结果。 当AI模型调用失败时，会在`modelError()`方法中返回失败的原因。
```
modelHelper.inference(bitmap);
```

# 人脸比对功能
人脸比对功能需要用到两个AI功能，首先需要通过人脸识别功能识别出图片中的人脸坐标，然后根据坐标将人脸部分图片切出，将人脸部分图片传人脸特征值提取的AI模型，得到人脸对应的特征值。 之后就可以根据人脸的特征值来判断两张图片中的人脸是否是同一个人。<br/>
上一部分已经详细的介绍了人脸识别的功能，本部分只介绍如何使用人脸特征提取功能。
### 1.下载所需要的AI模型
下载[模型文件](https://github.com/10antz22/aisdk/releases/download/v1.0/facenet_v1.tflite)，然后将文件导入到项目中的assets文件夹中。<br/>
### 2. 初始化AI SDK
* modelCateogry:`MODEL_CATEGORY_FACE_MOBILENET`
```
public class MainActivity extends AppCompatActivity implements AntzModelDelegate {

  private AntzModelHelper modelHelper;

  @Override
  protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);

      modelHelper = new AntzModelHelper(
            context,
            AntzModelCategory.MODEL_CATEGORY_FACE_MOBILENET,
            this
    )
  }
}
```
### 3. 调用AI模型
通过`inference()`异步调用AI模型，参数为需要推理的图片。
调用成功后，会在`inferenceSuccess()`方法中返回推理结果。当AI模型调用失败时，会在`modelError()`方法中返回失败的原因。
对于两张人脸图片分别调用`inference()`后，能得到两张人脸的特征值，然后计算两个特征值的欧几里得距离，距离越小代表两张人脸的的相似度越高。一般来说，如果距离小于0.9，是同一个人的可能性较高。
```
modelHelper.inference(bitmap);
```

# 物体识别功能
### 1.下载所需要的AI模型
下载[模型文件](https://github.com/10antz22/aisdk/releases/download/v1.0/object_detection_v1.tflite)和[label文件](https://github.com/10antz22/aisdk/releases/download/v1.0/object_detection_v1.txt)，然后将这两个文件导入到项目中的assets文件夹中。<br/>
### 2. 初始化AI SDK
* modelCateogry:`MODEL_CATEGORY_OBJECT_DETECTION`
```
public class MainActivity extends AppCompatActivity implements AntzModelDelegate {

  private AntzModelHelper modelHelper;

  @Override
  protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);

      modelHelper = new AntzModelHelper(
            context,
            AntzModelCategory.MODEL_CATEGORY_OBJECT_DETECTION,
            this
    )
  }
}
```
### 3. 调用AI模型
通过`inference()`异步调用AI模型，参数为需要推理的图片。
调用成功后，会在`inferenceSuccess()`方法中返回推理结果。 当AI模型调用失败时，会在`modelError()`方法中返回失败的原因。
```
modelHelper.inference(bitmap);
```

# 图像分割功能
### 1.下载所需要的AI模型
下载[模型文件](https://github.com/10antz22/aisdk/releases/download/v1.0/segmentation_v1.tflite)和[label文件](https://github.com/10antz22/aisdk/releases/download/v1.0/segmentation_v1.txt)，然后将这两个文件导入到项目中的assets文件夹中。<br/>
### 2. 初始化AI SDK
* modelCateogry:`MODEL_CATEGORY_IMAGE_SEGMENTATION`
```
public class MainActivity extends AppCompatActivity implements AntzModelDelegate {

  private AntzModelHelper modelHelper;

  @Override
  protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);

      modelHelper = new AntzModelHelper(
            context,
            AntzModelCategory.MODEL_CATEGORY_IMAGE_SEGMENTATION,
            this
    )
  }
}
```
### 3. 调用AI模型
通过`inference()`异步调用AI模型，参数为需要推理的图片。
调用成功后，会在`inferenceSuccess()`方法中返回推理结果。 当AI模型调用失败时，会在`modelError()`方法中返回失败的原因。
```
modelHelper.inference(bitmap);
```

# 超分辨率功能
### 1.下载所需要的AI模型
下载[模型文件](https://github.com/10antz22/aisdk/releases/download/v1.0/sr_v1.tflite)，然后将这个文件导入到项目中的assets文件夹中。<br/>
### 2. 初始化AI SDK
* modelCateogry:`MODEL_CATEGORY_SUPER_RESOLUTION`
```
public class MainActivity extends AppCompatActivity implements AntzModelDelegate {

  private AntzModelHelper modelHelper;

  @Override
  protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);

      modelHelper = new AntzModelHelper(
            context,
            AntzModelCategory.MODEL_CATEGORY_SUPER_RESOLUTION,
            this
    )
  }
}
```
### 3. 调用AI模型
通过`inference()`异步调用AI模型，参数为需要推理的图片。
调用成功后，会在`inferenceSuccess()`方法中返回推理结果。 当AI模型调用失败时，会在`modelError()`方法中返回失败的原因。
```
modelHelper.inference(bitmap);
```