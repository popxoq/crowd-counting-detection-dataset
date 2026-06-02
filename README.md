# 人群计数与行人检测数据集（9000 张图片已划分、已标注）| 目标检测

> 面向人群检测与计数的高质量数据集，共 9000 张图片，覆盖街道、商场、地铁口、校园等多样场景，YOLO 格式标注，可无缝对接主流检测框架。

## 数据集获取

> 链接：<https://pan.baidu.com/s/1yfbf0t7odPujSi04H5YIYA?pwd=eqks>
>
> 提取码：`eqks`（复制后打开百度网盘 App 操作更方便）

## 效果展示

![人群计数效果图](https://i-blog.csdnimg.cn/direct/9ae5ad07b58747198864fee1cd9120c6.png)

## 数据集概述

| 数据项 | 说明 |
| --- | --- |
| 样本总数 | 9000 张 |
| 标注类别（中文） | 人 |
| 标注类别（英文） | person |
| 类别数量 | 1 类 |
| 训练集 | 7200 张（约 80%） |
| 验证集 | 1800 张（约 20%） |
| 数据格式 | YOLO 格式 |

### dataset.yaml 示例

```yaml
train: ./images/train
val: ./images/val

nc: 1
names: ['person']
```

## 数据特点

- 多样化场景：街道、商场、地铁口、校园等
- 精确边界框标注，适用于密集场景分析
- 已完成标注与划分，可直接导入 YOLO、RT-DETR 等框架

## 适用场景

- 行人检测（Pedestrian Detection）
- 人群计数（Crowd Counting）
- 视频监控异常检测
- 智慧城市人流分析
- 商场与地铁出入口流量监测
- 密集目标检测算法验证

## 快速开始（YOLOv8）

```bash
pip install ultralytics
yolo detect train data=dataset.yaml model=yolov8n.pt epochs=100 imgsz=640
```

## 结语

本数据集样本多样、结构清晰、标注精准，适用于行人检测、人群统计、智慧安防与视频监控分析，是人群检测与计数任务的高质量起点。
