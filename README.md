<div align="center">

<img src="docs/images/logo.png" width="112" alt="亏麻了CAD Logo" />

<h1>亏麻了CAD（LCQCAD）</h1>

<p>
  <strong>LCQ = Loss（亏损）· Cost（成本）· Quantity（工程量）</strong><br />
  面向造价、施工与图纸复核人员的原生跨平台看图、算量与审图工具
</p>

<p>
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/tag/v1.4.0"><img src="https://img.shields.io/badge/Release-v1.4.0-0969DA?style=flat-square" alt="Latest Release v1.4.0" /></a>
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v1.4.0/LCQCAD-1.4.0-Windows-x64-Setup.exe"><img src="https://img.shields.io/badge/Windows%20x64-Direct3D%2011%2F12-0078D6?style=flat-square" alt="Windows x64 Direct3D 11/12" /></a>
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v1.4.0/LCQCAD-1.4.0-macOS-arm64.zip"><img src="https://img.shields.io/badge/macOS%20Apple%20Silicon-Metal%204%C3%97%20MSAA-24292F?style=flat-square" alt="macOS Apple Silicon Metal" /></a>
  <a href="https://github.com/CHMOSE023/MiniCAD"><img src="https://img.shields.io/badge/Base-%E5%BC%80%E6%BA%90%20MiniCAD-2DA44E?style=flat-square" alt="基于开源 MiniCAD" /></a>
  <img src="https://img.shields.io/badge/%E6%9C%AC%E5%9C%B0%E7%A6%BB%E7%BA%BF-%E5%85%8D%E8%B4%B9%E6%97%A0%E5%B9%BF%E5%91%8A-EA580C?style=flat-square" alt="免费本地无广告" />
</p>

<p>
  <a href="#download"><strong>立即下载</strong></a> ·
  <a href="#why-lcqcad">痛点对比</a> ·
  <a href="#screenshots">界面预览</a> ·
  <a href="#whats-new">1.4.0 亮点</a> ·
  <a href="#quick-start">上手指南</a> ·
  <a href="#community">交流反馈</a>
</p>

<br />

<img src="docs/images/hero-main.png" width="100%" alt="亏麻了CAD v1.4.0 纯黑 4× MSAA 高对比看图与独立只读算量界面" />

<sub>▲ 亏麻了CAD v1.4.0 实机界面：纯黑 <code>#000000</code> + 4× MSAA + sRGB 高对比画质、默认「算量模式（原图只读）」，同屏完成看图、含弧线面积/长度/侧面积/点位计数与审图批注</sub>

</div>

---

<a id="why-lcqcad"></a>

## 受够了 AutoCAD + 天正 + 快速看图？我们为什么做亏麻了CAD

干造价、施工和图纸复核的人，每天都在三套工具之间反复横跳：**开图嫌重、看天正怕缺墙、量个面积到处要开会员、稍不留神还改坏原图。**  
亏麻了CAD（LCQCAD）就是为了把**高频看图、独立算量、变更审图和轻度改图**装进一个不到 20 MB 的原生跨平台客户端里：

| 工程人高频痛点 | 传统 AutoCAD | 天正（TArch / T20） | 广联达快速看图 | **亏麻了CAD（LCQCAD）** |
| :--- | :--- | :--- | :--- | :--- |
| **体积与启动速度** | 动辄数 GB，装半小时、启动卡半天，大总图与复杂填充易吃爆内存 | 叠装在 CAD 之上更臃肿，插件冲突频发 | 轻量但常驻弹窗/推广 | **~12–19 MB 原生 C++ 客户端秒开**，GPU 缓存控压与空闲内存自动回收 |
| **费用、广告与平台** | 正版昂贵、盗版有安全/合规风险；macOS 版残缺且吃内存 | 强绑定 Windows 与指定年份 AutoCAD，Mac 基本无缘 | 测量、统计、图纸对比、批注等高频刚需多需开会员；免费版受限且含广告；Mac 生态弱 | **Windows x64 + macOS Apple Silicon 原生双端，免费、无广告、不绑云账号** |
| **天正图纸兼容** | 没装对应天正插件，墙体、门窗、轴号直接变空代理框 | T3 / T6 / T8 / T20 版本割裂，不转 T3 别人就打不开，导给 BIM/Blender 极折腾 | 看图兼容不错，但不便于把天正转普通 DXF 喂给下游建模工具 | **免转 T3 原生直读常见天正图元**（墙体/门窗/房间/管线等），支持**多图批量转普通建模 DXF** |
| **算量效率与原图安全** | 靠手动 `AA` / `LI` 抄进 Excel，稍不留神 `Delete` 就把原图轴网删了 | 侧重画图，并非独立造价算量流 | 适合看图测量，但不支持本地原生编辑原图，数据相对封闭 | **默认「算量模式（原图只读）」绝不误改 DWG**：内置 **17 项测量 + 点位计数 + 分类统计 + CSV / SVG / 矢量 PDF + `.mcnotes` 交接**，需要时一键切换「编辑原图」 |
| **画质与多图对照** | 传统界面配置繁琐，高分屏细线/字形常需折腾 | 依附宿主 CAD 渲染 | 看图锐利，但多屏自由协作受限 | **纯黑 `#000000` + 4× MSAA + sRGB 线性光空间 + 高分屏自适应微细线**，支持**拖拽标签页拆分独立多窗口 / 拖回合并** |
| **图纸隐私与离线可控** | 本地运行 | 本地运行 | 强云账户体系 | **100% 本地离线运行，零云端上传**，敏感施工图与算量底稿完全留在自己硬盘 |

> [!NOTE]
> **坦诚说清边界**：亏麻了CAD 定位为**日常工程看图、独立算量、图纸对比与轻度二维编辑**工具。完整的专业施工图绘制、天正专有对象的深度编辑以及复杂多页批打仍需使用具备对应能力的 CAD / 天正软件；如果您刚需**手机端现场照片批注与跨设备云同步**，推荐使用 [广联达 CAD 快速看图](https://cad.everdrawing.com/)。

---

<a id="screenshots"></a>

## 实机界面预览（v1.4.0）

> 以下截图均由 **v1.4.0 实机（4× MSAA 纯黑高对比渲染）** 对脱敏示范施工图直接渲染截取，所见即所得。

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/hero-main.png" width="100%" alt="纯黑 4× MSAA 看图与独立只读算量界面" /><br />
      <strong>1. 纯黑高对比看图 &amp; 独立只读算量</strong><br />
      纯黑 <code>#000000</code> 画布配合 4× MSAA 与高分屏微细线，彩色图层、拼花暗纹与中文批注锐利通透；默认原图只读，同屏完成含弧线面积、侧面积、连续踢脚线、点位计数与云线/引线审图。
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/feature-statistics.png" width="100%" alt="按分类测量统计与 CSV 导出" /><br />
      <strong>2. 分类汇总统计 &amp; 一键导出 CSV</strong><br />
      按「地面地砖 / 踢脚线 / 墙面涂料 / 机电点位」等自定义分类或颜色实时汇总平面面积、长度、周长、侧面积与点位数，支持双击明细定位画布原处并一键导出 CSV 对接造价表。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/feature-compare.png" width="100%" alt="新旧图纸四色叠图差异对比" /><br />
      <strong>3. 新旧图纸叠图对比 &amp; 变更定位</strong><br />
      旧版与变更版 DWG/DXF 直接叠图，支持两点对齐基准轴网；<strong>绿（新增）· 红（删除）· 橙→蓝（修改前后）</strong>四色一目了然，右侧列齐差异、图层与图元类型，支持复核后导出差异 CSV。
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/feature-print-or-layout.png" width="100%" alt="A2 多视口布局精准裁剪与专业出图" /><br />
      <strong>4. 多视口布局精准裁剪 &amp; 矢量出图</strong><br />
      完整还原纸空间多比例视口（1:100 总平面 + 1:50 / 1:75 节点放大详图）与工程图签，支持矩形与任意异形裁剪视口、布局视口比例自动算量，以及 A4–A0 矢量 PDF 导出与系统打印。
    </td>
  </tr>
</table>

---

<a id="whats-new"></a>

## v1.4.0 硬核升级与实测数据

v1.4.0 是发布以来规模最大的一次全链路升级，**macOS（Metal）与 Windows（Direct3D 11 / 12）双平台同步落地**：

| 升级维度 | 升级前 | **v1.4.0 实测** | 实际工程体感 |
| :--- | :---: | :---: | :--- |
| 高分屏复杂立面图画质与帧率（`2560×1600`） | 1× 零抗锯齿、灰底泛雾 | **纯黑 `#000000` + 4× MSAA + sRGB，> 115 FPS** | 细线斜线锐利通透、石材/波浪暗纹层次分明且满帧丝滑 |
| 32 视口复杂图纸首次切换布局 | `734.8 ms` | **`51.0 ms`（提速 14×）** | 多视口切布局几乎秒开，告别半秒卡顿 |
| 非线性渐变总图内存（`01、总平面图.dwg`） | `9.16 GB`（极端可达 `47.6 GB`） | **`43.8 MB`（降幅 99.5%）** | 彻底根治开总图吃爆内存卡死 |
| 350 张真实施工图：`XCLIP` 旋转底图裁空 | `51 / 591` 处裁空 | **`0 / 591`（100% 清零）** | 6,012 实体园建底图等整片缺失底图完整找回 |
| 350 张真实施工图：`ACAD_TABLE` 表格丢失 | `18` 处丢失 | **`0` 处（100% 复活）** | 物料表、工程量表边框与单元格文字完整可读 |
| 超复杂拼花砖（`CT-方格拼花砖`，7,451 线族） | 主砖缝 `0` 条（被碎花饿死） | **连续主缝 `203` 条 + 拼花框 `19,872` 条** | 地砖主分格与精细拼花大样完整呈现 |

- **画质大升级**：纯黑 `#000000` 画布 + 4× MSAA 硬件抗锯齿 + sRGB 线性光空间渲染 + 高分屏屏幕空间微细线与自适应 SHX 汉字笔画 + 视口物理像素 1:1 对齐，消除灰雾、斜线锯齿、细线发暗与小字粘连。
- **原生多窗口与内存控压**：标签页可直接拖出成独立浮动窗口（支持多屏/并排对照看图）、拖回标签栏自动合并；重构 GPU 512 MB 多版本 LRU 缓冲上限与空闲内存自动回收；彻底根治非线性渐变爆内存、极窄 `MTEXT` 99.7% CPU 死循环与测绘千万级大坐标扫描死循环。
- **7 项 CAD 显示架构能力补齐**：新增**非矩形裁剪视口**与已关闭视口支持、**`HATCH` 孤岛样式（`Outer`/`Ignore`）与双交叉**（真图命中 17,966 处）、**`MULTILEADER` 块标号与旋转文字**、**`MTEXT` 背景遮罩（797 处）与多栏排版**、**`IMAGECLIP` 任意多边形裁剪**、**非均匀缩放块文字校正**、**扭转视口大字精细裁剪（403 处）**及 **`SHAPE` 形字体渲染闭环**。

👉 查看完整技术明细与修复清单：**[v1.4.0 完整更新说明](docs/release-notes/v1.4.0.md)**

---

<a id="download"></a>

## 立即下载（v1.4.0）

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Windows x64 安装包</h3>
      <p>适用：Windows 10 / 11（64 位）· 体积约 <strong>12.1 MB</strong></p>
      <p>
        <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v1.4.0/LCQCAD-1.4.0-Windows-x64-Setup.exe">
          <img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-LCQCAD--1.4.0--Windows--x64--Setup.exe-0078D6?style=for-the-badge" alt="下载 Windows x64 安装包" />
        </a>
      </p>
      <ul>
        <li>双击运行安装器，安装后可一键前往系统设置关联 <code>.dwg</code> / <code>.dxf</code>。</li>
        <li>默认使用 <strong>Direct3D 11</strong> 硬件加速（4× MSAA + sRGB），也可用 <code>--gpu d3d12</code> 指定 D3D12，老旧核显/无显卡环境可用 <code>--gpu warp</code> 软件回退。</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>macOS Apple Silicon 安装包</h3>
      <p>适用：macOS 14+（M1 / M2 / M3 / M4）· 体积约 <strong>18.7 MB</strong></p>
      <p>
        <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v1.4.0/LCQCAD-1.4.0-macOS-arm64.zip">
          <img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-LCQCAD--1.4.0--macOS--arm64.zip-24292F?style=for-the-badge" alt="下载 macOS Apple Silicon 安装包" />
        </a>
      </p>
      <ul>
        <li>解压后将 <code>LCQCAD.app</code> 拖入「应用程序」文件夹即可使用。</li>
        <li>原生 Cocoa + <strong>Metal</strong>（零显存开销 Memoryless 4× MSAA）与离电按需帧渲染；首次打开若提示未公证，右键 <code>LCQCAD.app</code> → 点「打开」放行即可。</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/tag/v1.4.0">v1.4.0 Release 发布页</a> ·
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v1.4.0/SHA256SUMS.txt">SHA256SUMS.txt 校验文件</a> ·
  <a href="docs/release-notes/v1.4.0.md">1.4.0 完整更新说明</a> ·
  <a href="docs/release-notes/v1.3.0-guide.md">15 章完整图文使用手册</a>
</p>

---

## 核心功能全景

| 模块 | 能力一览 |
| :--- | :--- |
| **看图、多窗口与查找** | 原生读取 DWG / DXF 模型与多布局，支持**拖拽标签页拆出独立窗口 / 拖回合并**、**全图跨布局文字搜索（画布红旗定位）**、图层管理与细线开关；免转 T3 显示常见天正对象。 |
| **17 项工程测量算量** | 对齐、水平/垂直线性、坐标、弧长、点到直线、连续测量（支持点选整段圆弧）、分段长度、按图层批量计长、**点位计数（编号打点 / 框选同名图块）**；矩形面积、含弧线扣洞面积、填充面积、侧面积、面积偏移，以及圆、半径与角度。 |
| **比例、单位与夹点** | 自动读取布局视口比例并支持**两点校准**；长度支持 `m / mm`，面积默认 `㎡` 三位小数（可切 `mm²`）；选中标注可**直接拖动几何夹点或测量文字**，右侧特性面板即时修改并支持撤销。 |
| **批注、统计与交接** | 引线、文字、云线、矩形、椭圆、手绘批注；按名称或颜色自由分类、分类显隐、汇总统计导出 **CSV**、图面导出 **SVG**；本机自动保存并支持导出同名 **`.mcnotes`** 跨机器无损交接，原图换版自动校验提醒。 |
| **图纸变更对比** | 旧版与新版 DWG / DXF 一键叠图、两点对齐基准轴网、四色差异高亮（新增/删除/修改前后）、按图层筛选定位、覆盖范围复核与差异 CSV 导出。 |
| **打印与矢量 PDF** | 支持 A4 至 A0、横竖方向、纸面实时预览、适合纸张或固定比例输出、Flate 压缩**矢量 PDF 导出**及系统打印。 |
| **批量转建模 DXF** | 多张 DWG / DXF 一键批量转为通用建模 DXF，将已识别的天正对象拆解为标准文字、图块与几何线条，方便对接 Blender / BIM 建模流程。 |
| **基础原图编辑** | 默认算量模式保护原图只读；点击「绘图 / 修改」或底部「编辑开」即可切入原图二维编辑（多段线、移动、复制、偏移、修剪、图层等），算量模式下也可「另存为图纸」输出纯 DWG 副本。 |

---

<a id="quick-start"></a>

## 快速上手与文档指引

> 📘 想要系统掌握全部 17 项测量工具、快捷键别名表与高频 FAQ？请直达 **[亏麻了CAD 完整 15 章使用说明](docs/release-notes/v1.3.0-guide.md)**（另附 [新手入门指南](docs/release-notes/v1.0.0-guide.md)）。

<details>
<summary><strong>展开查看：5 分钟快速上手步骤（开图校准 · 算量统计 · 图纸对比 · 导出打印）</strong></summary>

### 1. 打开图纸并核对比例
1. 点击 **文件 → 打开** 选择 DWG / DXF（支持把标签页拖出主窗口并排对照看图），底部切换 **模型** 或对应 **布局**，双击鼠标中键可快速「缩放到全图」。
2. 在 **测量与批注 → 常用测量 → 悬浮测量工具** 打开面板，点击底部 **工具与比例设置…** 确认原图模型单位（建筑/精装常用 `mm`，总图常用 `m`）；布局含多个重叠视口时，指定要量的视口。
3. 按 **F3** 打开对象捕捉，候选点重叠时按 **Tab** 轮换；先试量一段已知门洞尺寸，如有偏差可用 **两点校准**（如输入 `0.9` 米取两端）一次拉齐。

### 2. 量房间、灯带、墙面与机电点位
- **矩形面积 / 面积（含弧线）**：点选对角或沿边界顺序取点，右键或回车闭合，移动鼠标放置面积文字；含弧线面积支持拾取闭合边界、添加区域与扣减孔洞。
- **连续测量**：直线逐点取端点，遇可识别圆弧时点击弧中段自动计入整段弧长（也可按 `A` 手动取弧），`Backspace` / `Ctrl+Z` 退点，回车确认路径。
- **按图层批量计长**：指定目标图层（如灯带/管线）并框选区域，复核高亮图元（可点击剔除或恢复），回车一键汇总总长。
- **侧面积与面积偏移**：侧面积按路径长度或周长乘以层高/净高（例如 `20 m × 2.8 m = 56.000 ㎡`）；面积偏移直接输出外扩新增面积。
- **点位计数**：支持手动编号打点，也可选取样本图块后框选同名参照批量计数。

### 3. 分类管理、统计导出与 `.mcnotes` 交接
1. 选中任意标注后，可直接拖动几何夹点或把结果文字拖到空白处，右侧 **特性** 面板即时调整分类、颜色、单位与精度。
2. 打开 **标注分类** 建立「地面地砖 / 踢脚线 / 墙面涂料 / 机电点位」等分组；打开 **测量统计** 按分类或颜色核对汇总，双击任意明细跳回图面，点击 **导出 CSV** 直接进算量表。
3. 已命名图纸的算量记录会自动在本机备份；给同事交接时点 **文件 → 另存为当前测量文件**，将同名 `.mcnotes` 与原 DWG 放在同一目录即可，重开原图自动校验防误配。

### 4. 新旧图纸变更对比
1. 点击顶部 **图纸对比**，分别选择磁盘上的旧版与新版 DWG / DXF 及对应模型或布局。
2. 若两版坐标偏移，点 **两点对齐**，先在旧图选两个相距较远的公共轴线交点 A、B，再在新图按同顺序拾取对应点。
3. 按四色高亮（**绿=新增 · 红=删除 · 橙=修改前 · 蓝=修改后**）逐条点击右侧差异列表定位复核，确认覆盖范围后可按筛选条件导出差异 CSV。

### 5. 打印图纸或导出矢量 PDF
- 点击 **文件 → 打印图纸**，设置纸张（A4–A0）、方向与范围；勾选「适合纸张」自动满幅缩放，取消后模型按固定比例、布局按纸面 1:1 输出。预览确认后可一键导出 Flate 压缩矢量 PDF 或调用系统打印。

</details>

<details>
<summary><strong>展开查看：兼容性说明与已知范围</strong></summary>

- **既有标注兼容**：历史版本保存的 `.mcnotes` 独立标注文件可直接用 v1.4.0 打开，默认算量模式继续保持原 DWG 只读。
- **天正对象支持范围**：天正专有对象按已实现的对象类型与数据版本逐项支持，未识别对象会在转换或诊断报告中标出；重要结算或工程复核建议与原 CAD / 天正软件交叉对照，或请出图方同步提供转普通图元副本。
- **图纸对比范围**：以已解析的可见二维几何与文字为主；对比前可查看底部「覆盖范围」确认两侧可比较图元数，遇到空布局时请切换至有内容的布局。
- **当前未交付项**：定距测量、手机现场照片批注、跨设备云同步与标准外部 MCP 客户端公开联调属于当前未交付范围。

</details>

<details>
<summary><strong>展开查看：完整版本演进归档（0.8.5 → 1.4.0）</strong></summary>

| 版本 | 主要更新 | 发布说明 |
| :--- | :--- | :--- |
| **1.4.0** | 纯黑 `#000000` + 4× MSAA + sRGB 高清画质双端升级、原生多窗口拖拽拆分合并、32 视口切布局提速 14×、渐变总图内存降 99.5%、350 张真图显示体检修复与 7 项 CAD 显示架构能力补齐 | [v1.4.0.md](docs/release-notes/v1.4.0.md) |
| **1.3.0** | macOS 离电低功耗按需渲染重构、巨型嵌套图块/多视口缩放极致提速、全图文字查找红旗标示、双模式右键菜单与天正墙体兼容增强 | [v1.3.0.md](docs/release-notes/v1.3.0.md) |
| **1.2.3** | 批量转建模 DXF、更多天正图元恢复，以及梁图反向 `XCLIP` 显示修复 | [v1.2.3.md](docs/release-notes/v1.2.3.md) |
| **1.2.0** | 独立算量改进、标注夹点拖动编辑、点位计数（打点/同名图块框选）与矢量 PDF 压缩 | [Releases](https://github.com/449556701he-tech/KuimaliaoCAD/releases) |
| **1.1.0** | 图纸打印、纸面实时预览及定比例矢量 PDF 导出 | [v1.1.0.md](docs/release-notes/v1.1.0.md) |
| **1.0.2** | 测量本机自动保存、跨机器同名 `.mcnotes` 匹配复核、开图定位主体、LCQCAD 文件关联 | [v1.0.2.md](docs/release-notes/v1.0.2.md) |
| **1.0.1** | 绘图/修改页切换原图编辑模式、状态栏开关、拆分图纸另存与标注另存 | [v1.0.1.md](docs/release-notes/v1.0.1.md) |
| **1.0.0** | 全部测量工具统一放置阶段、顶部操作提示、连续测量整段弧预览、原创测量图标、顶部图纸对比、D3D11 兼容启动 | [v1.0.0.md](docs/release-notes/v1.0.0.md) |
| **0.8.5–0.8.11** | 原生 Mac 测量批注起步、独立算量模式、分类统计、图纸对比、直接拖动测量文字、双平台安装包交付 | [Releases](https://github.com/449556701he-tech/KuimaliaoCAD/releases) |

</details>

---

<a id="community"></a>

## 项目定位、署名致谢与交流反馈

- **作者与维护**：由 **大胖爱吃肉（HJX）** 个人为爱发电维护，基于 [CHMOSE023 / 开源 MiniCAD](https://github.com/CHMOSE023/MiniCAD) 深度定制改版；原 MiniCAD 项目及第三方开源组件保留其原有版权与开源许可。
- **问题反馈与交流**：遇到异常显示图纸、算量需求建议或想投喂支持 UP 主，欢迎前往 [GitHub Issues](https://github.com/449556701he-tech/KuimaliaoCAD/issues) 提交反馈，或通过 QQ 联系作者：**`449556701`**。
- **下载归档**：所有历史版本的双平台安装包与校验文件均归档在 [Releases 页面](https://github.com/449556701he-tech/KuimaliaoCAD/releases)。

<div align="center">
<sub>亏麻了CAD（LCQCAD）· 让造价、施工与图纸复核少一点折腾，多一点从容</sub>
</div>
