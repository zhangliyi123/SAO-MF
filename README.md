# NaSC-TG2 5-way 1-shot 多视图少样本分类



## 目录结构

| 文件 | 职责 |
| --- | --- |
| `5way1shot.py` | 主运行文件：参数解析、三阶段流程、episode 循环、结果汇总 |
| `my_class.py` | 兼容层 |
| `nasc_tg2/constants.py` | 9 个骨干网络名称、谱段配置 |
| `nasc_tg2/runtime.py` | 设备解析（无导入期副作用） |
| `nasc_tg2/adapters.py` | 多光谱立方体 → 归一化 RGB 张量 |
| `nasc_tg2/datasets.py` | GeoTIFF 多光谱数据集 |
| `nasc_tg2/spectral_projection.py` | 可学习光谱投影 / 光谱特征提取模块 |
| `nasc_tg2/spectral_features.py` | 单幅图像的光谱特征提取 |
| `nasc_tg2/feature_loader.py` | 支持集 / 查询集各视图的严格对齐加载 |
| `nasc_tg2/fusion.py` | 基于不确定性的动态融合权重 |
| `nasc_tg2/feature_pipeline.py` | 单个 N-way 任务的特征视图组装 |
| `nasc_tg2/models.py` | 多视图注意力分类器（Legacy / Enhanced） |
| `nasc_tg2/optimizers.py` | 多目标协同优化器 |
| `nasc_tg2/augmentation.py` | 特征空间扰动（噪声 / 遮挡 / 衰减） |
| `nasc_tg2/backbones.py` | 骨干网络构建、离线特征与光谱数据提取 |
| `nasc_tg2/training.py` | episode 训练与评测 |
| `nasc_tg2/metrics.py` | 指标聚合与落盘 |

## 运行

```bash
python 5way1shot.py --data /path/to/dataset --imageFolderName NaSC-TG2 \
    --nway 5 --kshot 1 --kquery 15 --num_epochs 100 --n_problems 300
```



