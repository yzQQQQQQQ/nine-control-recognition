# 九控件识别历史验证版

来自“具身比赛”聊天的 2026-12-10 离线识别与复测版本，识别 B1、B2、R1–R6、E1。包含原识别源码、YOLO 权重、标注图片和逐图检测记录。

已验证的是 **RGB 图像上的二维检测位置与编号**，不是九目标的深度三维坐标定位，也不包含机械臂控制。

## 历史结果

| 样例 | 检出情况 |
|---|---|
| field45 正面全景 | 9/9 |
| 四张原图复测 | 5/5、7/7、7/7、7/7，共 26/26 个可见控件 |

其他斜视和遮挡样例存在未检出，详见 `full_panel_verified.json`。以上为历史记录，本次上传未重新运行模型推理。

![全景检测结果](full_panel.jpg)

![四图复测](overview.jpg)

## 运行

安装 Python 依赖：

```bash
python -m pip install ultralytics opencv-python numpy
```

对一张原始 RGB 图片检测并保存标注：

```bash
python cabinet_controls.py input.jpg --weights cabinet_yolo11n_v3_best.pt --output result.jpg
```

程序在终端输出各控件的 `[x, y, width, height]` 像素框。
`cabinet_controls.py` 依赖同目录的 `cabinet_button_pair.py`。
这里的全景和汇总 JPG 已有标注，用于查看历史结果；复测应传入未标注原图。

## 文件

- `cabinet_controls.py`：九控件识别、布局复核和标注入口。
- `cabinet_button_pair.py`：红绿按钮对识别。
- `cabinet_yolo11n_v3_best.pt`：该版本的模型权重。
- `full_panel_verified.json`：包括失败样例的逐图结果。
- `four_photos_results.json`：四张原图的检测与编号结果。
- `SHA256SUMS.json`：上传文件摘要。
