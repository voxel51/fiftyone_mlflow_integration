# <span style="color: #ff6D04; font-weight: bold;">MLflow + FiftyOne Integration</span>

<div align="center">

[![Discord](https://img.shields.io/badge/Discord-7289DA?logo=discord&logoColor=white)](https://discord.gg/fiftyone-community)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-purple?style=flat&logo=huggingface)](https://huggingface.co/Voxel51)
[![Voxel51 Blog](https://img.shields.io/badge/Voxel51_Blog-ff6d04?style=flat)](https://voxel51.com/blog)
[![Newsletter](https://img.shields.io/badge/Newsletter-BE5B25?logo=mail.ru&logoColor=white)](https://share.hsforms.com/1zpJ60ggaQtOoVeBqIZdaaA2ykyk)
[![LinkedIn](https://img.shields.io/badge/In-white?style=flat&label=Linked&labelColor=blue)](https://www.linkedin.com/company/voxel51)
[![Twitter](https://img.shields.io/badge/Twitter-000000?logo=x&logoColor=white)](https://x.com/voxel51)
[![Medium](https://img.shields.io/badge/Medium-12100E?logo=medium&logoColor=white)](https://medium.com/voxel51)

</div>

![MLflow](./assets/mlflow.gif)

Welcome to the demo repoistory of an example workflow of MLflow integrated into the FiftyOne App!

The demo consists of two main parts: 
1. The `mlflow_fiftyone_workflow.ipynb` notebook. It will guide you through an example workflow of training with YOLOv9 using FiftyOne, Ultralytics, and MLflow!

2. [The FiftyOne + MLflow plugin](https://github.com/voxel51/fiftyone_mlflow_plugin), a FiftyOne plugin that brings MLflow UI in the app as a panel, as well as track experiments and runs across your FiftyOne datasets as seen below!

<img src="./assets/view_mlflow_run.gif" alt="MLFLow Monitoring">

## Helpful Links

Here are some helpful links to resources or tools used within the notebook.

### Plugins
- [Find image quality issues](https://github.com/jacobmarks/image-quality-issues)
- [Find exact and approximate duplicates](https://github.com/jacobmarks/image-deduplication-plugin)
- [Find outliers in your dataset](https://github.com/danielgural/outlier_detection) 
- [Compare one model to another](https://github.com/allenleetc/model-comparison)

Find all the other FiftyOne Plugins [here](https://github.com/voxel51/fiftyone-plugins)!

### FiftyOne Brain
- [Visualize embeddings with FiftyOne Brain](https://docs.voxel51.com/user_guide/brain.html#visualizing-embeddings)
- [Search your datasets with text prompts or sort by similarity](https://docs.voxel51.com/user_guide/brain.html#similarity)
- [Sort by uniqueness](https://docs.voxel51.com/user_guide/brain.html#image-uniqueness)

### YOLOv9

- [Original Yolov9 Repo](https://github.com/WongKinYiu/yolov9)