# 成都地铁13号线 3D 模拟驾驶器

> **[进入 3D 模拟驾驶器](https://huangtianyuanlaika.github.io/CDMetro/)**

一个轻量的浏览器 3D 地铁驾驶体验演示。页面使用 Three.js 绘制驾驶室视角、隧道、轨道、站台和站名牌，并提供牵引、制动、紧急制动、站停和开关门操作。

## 在线体验

点击这里直接进入模拟器：

**[https://huangtianyuanlaika.github.io/CDMetro/](https://huangtianyuanlaika.github.io/CDMetro/)**

## 本地运行

页面从 CDN 加载 Three.js，需联网并通过静态 HTTP 服务器运行：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 操作

- 拖动「牵引 / 加速」和「制动」滑杆操作列车。
- `W` / `↑` 增加牵引；`S` / `↓` 增加制动；按住空格施加紧急制动。
- 列车接近站台会自动限速；到站停车后按 `D` 或点击开门按钮，再次操作关门并继续。

## 重要说明

这是非官方的交互演示，不是成都地铁驾驶培训软件。页面中的演示站序、站间距离、限速、车辆模型和运行数据仅用于模拟体验，不代表成都地铁13号线官方资料或真实列车性能。
