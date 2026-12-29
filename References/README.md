# 校园建模数据

这里保存供多个建模脚本共用的输入。打开 Unity 和构建 Windows 游戏时无需运行这些脚本。

| 文件 | 生成脚本 | 使用方 |
| --- | --- | --- |
| [Survey/surface.json](Survey/surface.json) | [Survey/plan.py](../Art/Rebuild/Survey/plan.py) | 校园地表、翡翠湖公园、地铁接驳、图书馆庭院校验 |
| [Littoral/plants.json](Littoral/plants.json) | [Littoral/plan.py](../Art/Rebuild/Littoral/plan.py) | 励人湖植物模型、图书馆庭院校验 |

两个 JSON 随项目保存。调整路网或种植方案后，按[校园总平面](../Art/Rebuild/Survey/README.md)和[湖岸种植](../Art/Rebuild/Littoral/README.md)的说明更新。总平面脚本还会改写 Unity 岸线源码及预览图。

## 本地校验

在仓库根目录使用 Python 3.14。首次准备环境时可将依赖装到本地目录。

```powershell
python -m pip install --target References/.packages -r References/requirements.txt
$env:PYTHONPATH = (Resolve-Path 'References/.packages').Path
python -X utf8 -B Art/Rebuild/GardenWater/verify.py
```

`.packages/` 和 `searched-images/` 仅供本地使用。核对过的参考照片见 [Survey 资料目录](../Art/Rebuild/Survey/research/photos/)。

地图数据 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，按 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 提供。植物种类、位置和密度包含美术估算。
