# 绘制与导出

## Matplotlib 静态图

- 统一用 `fig, ax = plt.subplots(...)` 管理主图，组合图使用 `sharex`、`sharey` 仅在量纲和刻度可共用时启用。需要跨行列时使用 `GridSpec` 或 `subplot2grid`，局部放大时注明范围和尺度。绘制于指定 `ax`，通过 `set`、`tick_params`、`annotate` 和轴线样式调整布局。
- 有方向的数量用顺序色图，有正负或有意义基准的偏差用发散色图，类别用定性色，周期角度用循环色图。多子图比较时共享归一化范围。在确有必要的双轴图上标注两套单位并区分线色。
- 中文标签从运行环境中选择已安装且包含所需字符的字体，优先局部配置。Windows 可检查 Microsoft YaHei、SimHei 等。检查中文和负号是否都能正常渲染，字体缺少 Unicode 负号时可用 `axes.unicode_minus=False`。
- 无显示器的批处理环境可在导入 `pyplot` 前选用 `Agg`。在 `show()` 或关闭图前调用 `fig.savefig(...)`。PNG 根据展示尺寸设置 DPI，适合矢量输出时使用 SVG 或 PDF。版面自动调整后检查图例和长标签，必要时增加画布空间或用 `bbox_inches='tight'`。
- 动画先创建可更新的 Artist，用 `FuncAnimation` 更新每帧的数据或视角。时间尺度和轴范围可固定以便比较。Notebook 可用 `to_jshtml()`，GIF 可用 `PillowWriter`，MP4 需要可用的 FFmpeg。交付前检查起止帧和播放速度。

来源　`Matplotlib绘图基础.ipynb` 单元格 2–48，`时间趋势_notebook.ipynb` 单元格 32–36，`相关性_Notebook.ipynb` 单元格 40–45。

## Seaborn 统计图

- 长表通常最适合映射 `x`、`y`、`hue`、`style` 和分面列。同类变量的分组顺序、颜色和坐标范围应在配套图中保持一致。选择 `set_theme` 的 context、style、palette 时以交付尺寸为准。
- `scatterplot`、`histplot`、`boxplot`、`heatmap` 等可传 `ax`，嵌入既有 Matplotlib Figure。`relplot`、`catplot`、`displot`、`pairplot`、`jointplot` 和 `clustermap` 自己创建 Figure，捕获它们返回的对象，在该对象上设置标题、标签并用其 `savefig` 保存。
- 统计图显式选择统计量和不确定性口径。`lineplot` 在同一横坐标有多条观测时可能聚合并显示误差带。绘制逐条轨迹时使用明确的系列键并设置 `estimator=None`，已有聚合数据先检查横坐标与分组的组合是否唯一。

来源　`使用Seaborn进行数据可视化_notebook.ipynb` 单元格 3–99。

## Pyecharts 交互图

- 从 `pyecharts.charts` 选择类，`InitOpts` 设置画布和主题。轴图按顺序调用 `add_xaxis` 和 `add_yaxis`，确认每个 x 与各序列 y 的索引对齐。Pie、Map、Graph、Sankey 等用各类的 `add` 接收键值对、层级或节点边。多图组合和 `VisualMap` 要核对作用的系列、数值维度和范围。
- 全局标题、坐标、图例、提示框、缩放等放在 `set_global_opts`，数据标签和标记放在 `set_series_opts`。对交互图实际测试提示框、图例切换和缩放。多维量值通过提示框和图例写明单位。
- HTML 用 `render`，Notebook 用 `render_notebook`。Jupyter 前端行为取决于运行环境，检查首次显示及重新打开的效果。HTML 常引用外部 ECharts 和地图资源。需要离线交付时准备本地资源并在断网条件下验证。静态交付可选择 Matplotlib 重绘，或在可用的浏览器内将交互图渲染后导出。

来源　`使用Pyecharts进行数据可视化.ipynb` 单元格 5–22、23–85，`地理特征_notebook.ipynb` 单元格 24–59。

## 移植教学代码

读取用户给出的实际输入，按当前运行环境匹配库版本和接口。教学笔记中的数据文件路径、在线演示数据、安装命令、固定字体、Notebook magic 和已保存输出仅供理解示例。避免复用旧版 GeoPandas 样例数据入口、Matplotlib 直方图的 `normed` 参数和 Seaborn 私有属性。需要确认接口差异时查本地版本及该版本的官方文档。
