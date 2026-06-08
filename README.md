## **普及几个数据集使用的几个常用知识点**

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/64c35b98e59545ad82b6e8c9adcc0f5c.png)

## 一，yolo数据集 对于yolov5 yolov7 yolov8 yolov11算法都是通用的 xml等于voc txt等于yolo

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1273fd91938040979b8a62edd556b93c.png)

## 二.训练数据集 只需更改路径

1、环境配置
首先，你需要从YOLOX的GitHub仓库克隆代码，并设置好相应的开发环境。确保你的机器上已经安装了Python、PyTorch等必要的依赖库。![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/14eb28e7dbdb4e32948c122b22673e76.png)


克隆YOLOX仓库：

```bash
git clone https://github.com/Megvii-BaseDetection/YOLOX.git
cd YOLOX
```


安装依赖：
在YOLOX目录下，运行以下命令来安装所需的依赖库：

```bash
pip3 install -U pip && pip3 install -r requirements.txt
python3 setup.py develop
```


下载预训练权重：
从YOLOX的GitHub页面下载预训练权重，并将其放置在YOLOX目录下的weights文件夹中（如果文件夹不存在，请自行创建）。

2、数据集准备
YOLOX支持多种数据集格式，如VOC、COCO等。你需要根据自己的数据集格式进行相应的准备。

数据集格式：

VOC格式：包含Annotations（xml标签数据）、JPEGImages（图片数据）、ImageSets（训练、验证、测试的txt文件）三个文件夹。
COCO格式：包含annotations（JSON标注文件）和train/val（图像文件）两个主要部分。
数据集组织：
将你的数据集按照上述格式组织好，并放置在YOLOX/datasets目录下。

3、配置文件修改
在训练之前，你需要修改YOLOX的配置文件，以适配你的数据集。

修改数据集路径和类别数：
在YOLOX/exps/example/yolox_voc/yolox_voc_s.py（或对应你数据集格式的配置文件）中，修改数据集路径、标注文件路径以及类别数。

修改网络结构：
根据需要，你可以修改网络结构的深度（depth）和宽度（width），以及其他相关参数。

其他修改：
根据数据集的特点和需求，你可能还需要修改其他配置文件中的参数，如训练轮次（epochs）、批量大小（batch size）等。

4、训练过程
一切准备就绪后，你可以开始训练YOLOX模型了。

终端训练：
打开终端，确保已经进入到YOLOX目录下。然后运行以下命令开始训练：

```bash
python tools/train.py -f exps/example/yolox_voc/yolox_voc_s.py -d 0 -b 64 -c weights/yolox_s.pth
```

其中，-d指定使用的GPU编号，-b指定批量大小，-c指定预训练权重的路径。

PyCharm训练：
如果你更喜欢使用IDE进行开发，也可以在PyCharm中配置运行参数，并启动训练。

5、常见问题及解决
在训练过程中，你可能会遇到一些常见问题。以下是一些常见的解决方法：

数据集格式错误：
确保你的数据集格式与YOLOX要求的格式一致。如果格式不正确，可能会导致训练失败。

依赖库版本冲突：
有时候，由于依赖库版本不兼容，可能会导致训练过程中出现错误。此时，你可以尝试更新或降级相关依赖库。

GPU资源不足：
如果你的GPU资源不足，可以尝试减小批量大小或降低网络结构的复杂度。

**

‌训练数据集的YAML配置文件‌是深度学习模型训练中非常重要的一部分，它包含了数据集的路径、类别信息等关键参数。以下是创建和配置训练数据集YAML文件的具体步骤和示例：

## ‌数据集目录结构‌：说明

‌images‌：存放图片文件。
‌Annotations‌：存放标注文件（如XML文件）。
‌ImageSets/Main‌：存放训练集、验证集和测试集的文件列表（如train.txt、val.txt、test.txt）。
‌创建YAML文件‌：

‌新建一个YAML文件‌，例如traffic.yaml，并放置在合适的位置（例如在detect文件夹下新建一个mydata文件夹，将traffic.yaml放入该文件夹）。
‌配置YAML文件内容‌，例如：
yaml
Copy Code

```bash
train: /root/autodl-tmp/datasets/Traffic/train/images
val: /root/autodl-tmp/datasets/Traffic/valid/images
test: /root/autodl-tmp/datasets/Traffic/test/images
```

nc: 4  # 类别数量
names:

```bash
  0: bus
  1: car
  2: truck
  3: undefined
```

‌使用绝对路径‌，确保路径正确无误。
‌修改YOLOv8的配置文件‌：

‌修改yolov8.yaml文件‌，将类别数量nc改为实际类别数，例如：
yaml
Copy Code

```bash
nc: 4
```

‌指定数据集的YAML文件‌，例如：
bash
Copy Code

```bash
data: models/yolo/detect/mydata/traffic.yaml
```

‌开始训练‌：

使用命令行启动训练过程，例如：
bash

```bash
Copy Code
yolo task=detect mode=train model=yolov8s.yaml data=models/yolo/detect/mydata/traffic.yaml epochs=10 batch=8
```


‌参数解释‌：
task: 选择任务类型，如detect。
mode: 选择任务类型，如train、val、test。
model: 选择YOLOv8的不同模型配置文件，如yolov8s.yaml、yolov8m.yaml、yolov8x.yaml等。
data: 选择数据集的配置文件。
epochs: 训练过程中整个数据集将被迭代多少次。
batch: 一次看完多少张图片才进行权重更新。

# 三.voc转换yolo代码 仅作参考

**
VOC（Pascal VOC）数据集使用XML文件来存储标注信息，而YOLO格式要求每个图像对应一个文本文件，文本文件中的每一行代表一个目标，格式为 `class_id x_center y_center width height`，其中坐标和尺寸都是相对于图像宽度和高度的归一化值。下面是一个Python代码示例，用于将VOC格式的标注转换为YOLO格式。

### 代码思路
1. **解析XML文件**：使用`xml.etree.ElementTree`库解析VOC格式的XML标注文件，提取图像尺寸和目标的边界框信息。
2. **归一化边界框坐标**：将边界框的坐标转换为相对于图像宽度和高度的归一化值。
3. **保存为YOLO格式**：将归一化后的边界框信息保存为YOLO格式的文本文件。

### 代码示例
```python
import os
import xml.etree.ElementTree as ET

# 定义类别列表
classes = ['your_class_1', 'your_class_2', ...]  # 替换为实际的类别名称

def convert(size, box):
    dw = 1. / size[0]
    dh = 1. / size[1]
    x = (box[0] + box[1]) / 2.0
    y = (box[2] + box[3]) / 2.0
    w = box[1] - box[0]
    h = box[3] - box[2]
    x = x * dw
    w = w * dw
    y = y * dh
    h = h * dh
    return (x, y, w, h)

def convert_annotation(xml_file_path, output_dir):
    tree = ET.parse(xml_file_path)
    root = tree.getroot()
    size = root.find('size')
    w = int(size.find('width').text)
    h = int(size.find('height').text)

    image_name = os.path.splitext(os.path.basename(xml_file_path))[0]
    txt_file_path = os.path.join(output_dir, image_name + '.txt')

    with open(txt_file_path, 'w') as out_file:
        for obj in root.iter('object'):
            difficult = obj.find('difficult').text
            cls = obj.find('name').text
            if cls not in classes or int(difficult) == 1:
                continue
            cls_id = classes.index(cls)
            xmlbox = obj.find('bndbox')
            b = (float(xmlbox.find('xmin').text), float(xmlbox.find('xmax').text), float(xmlbox.find('ymin').text), float(xmlbox.find('ymax').text))
            bb = convert((w, h), b)
            out_file.write(str(cls_id) + " " + " ".join([str(a) for a in bb]) + '\n')

def voc_to_yolo(voc_xml_dir, output_dir):
    if not os.path.exists(output_dir):
        os.makedirs(output_dir)
    for xml_file in os.listdir(voc_xml_dir):
        if xml_file.endswith('.xml'):
            xml_file_path = os.path.join(voc_xml_dir, xml_file)
            convert_annotation(xml_file_path, output_dir)

# 使用示例
voc_xml_dir = 'path/to/voc/xml/files'  # 替换为实际的VOC XML标注文件所在目录
output_dir = 'path/to/output/yolo/labels'  # 替换为实际的输出YOLO标注文件的目录
voc_to_yolo(voc_xml_dir, output_dir)
```

### 代码说明
1. **`classes`列表**：需要将其替换为实际的类别名称列表，这些类别名称应与VOC XML标注文件中的`name`标签对应。
2. **`convert`函数**：用于将边界框的坐标转换为相对于图像宽度和高度的归一化值。
3. **`convert_annotation`函数**：解析单个XML文件，提取目标信息，并将其转换为YOLO格式保存为文本文件。
4. **`voc_to_yolo`函数**：遍历指定目录下的所有XML文件，调用`convert_annotation`函数进行转换。

### 使用方法
1. 将代码保存为一个Python文件，例如`voc_to_yolo.py`。
2. 修改`voc_xml_dir`和`output_dir`为实际的目录路径。
3. 运行脚本：`python voc_to_yolo.py`。

运行脚本后，YOLO格式的标注文件将保存在`output_dir`指定的目录中。
