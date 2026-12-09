<div align="center">

<img src="docs/images/logo.png" width="112" alt="亏麻了CAD Logo" />

<h1>亏麻了CAD（LCQCAD）</h1>

<p>
  <strong>LCQ = Loss（亏损）· Cost（成本）· Quantity（工程量）</strong><br />
  面向造价、施工、图纸复核与 AI / BIM 上游数据提取的原生跨平台看图、算量与审图工具
</p>

<p>
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/tag/v2.1.0"><img src="https://img.shields.io/badge/Release-v2.1.0-0969DA?style=flat-square" alt="Latest Release v2.1.0" /></a>
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.1.0/LCQCAD-2.1.0-Windows-x64-Setup.exe"><img src="https://img.shields.io/badge/Windows%20x64-Direct3D%2011%2F12-0078D6?style=flat-square" alt="Windows x64 Direct3D 11/12" /></a>
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.1.0/LCQCAD-2.1.0-macOS-arm64.pkg"><img src="https://img.shields.io/badge/macOS%20Apple%20Silicon-Metal%204%C3%97%20MSAA-24292F?style=flat-square" alt="macOS Apple Silicon Metal" /></a>
  <a href="docs/AI-MCP-AND-BIM-INTERFACE.md"><img src="https://img.shields.io/badge/AI%20%26%20BIM-MCP%20%E4%B8%8E%E6%97%A0%E5%A4%B4%E7%9B%B4%E8%AF%BB-7C3AED?style=flat-square" alt="AI MCP 与 BIM 预留接口" /></a>
  <a href="https://github.com/CHMOSE023/MiniCAD"><img src="https://img.shields.io/badge/Base-%E5%BC%80%E6%BA%90%20MiniCAD-2DA44E?style=flat-square" alt="基于开源 MiniCAD" /></a>
  <img src="https://img.shields.io/badge/%E6%9C%AC%E5%9C%B0%E7%A6%BB%E7%BA%BF-%E5%85%8D%E8%B4%B9%E6%97%A0%E5%B9%BF%E5%91%8A-EA580C?style=flat-square" alt="免费本地无广告" />
</p>

<p>
  <a href="#download"><strong>立即下载</strong></a> ·
  <a href="#promo-video">30 秒宣传片</a> ·
  <a href="#why-lcqcad">痛点对比</a> ·
  <a href="#whats-new">2.1.0 亮点</a> ·
  <a href="#ai-bim-interface">AI MCP &amp; BIM 接口</a> ·
  <a href="#screenshots">界面预览</a> ·
  <a href="#quick-start">上手指南</a> ·
  <a href="#community">交流反馈</a>
</p>

<br />

<img src="docs/images/hero-main.png" width="100%" alt="亏麻了CAD 纯黑 4× MSAA 高对比看图与独立只读算量界面" />

<sub>▲ 亏麻了CAD <strong>v2.0+</strong> 实机界面（脱敏示范图，2560×1600 2× Retina）：全新「算量 | 绘图」双工作区无缝贴边顶栏、纯黑 <code>#000000</code> + 4× MSAA + sRGB 高对比画质，默认原图只读，同屏完成含弧线面积/长度/侧面积/点位计数与审图批注</sub>

</div>

---

<a id="promo-video"></a>

## 30 秒官方宣传动画（v2.0.0）

<table>
  <tr>
    <td width="280" align="center" valign="middle">
      <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.0.0/LCQCAD-2.0-Promo-30s-720p.mp4" title="点击观看 / 下载 720p 60fps 有声高清完整版 MP4">
        <img src="docs/images/promo-preview.gif" width="260" alt="LCQCAD v2.0.0 30秒官方宣传动画预览" />
      </a>
      <br />
      <sub>2× 速动态预览 · 点击画面获取有声完整版</sub>
    </td>
    <td valign="middle">
      <h3>30 秒速览亏麻了CAD 2.0 全面进化</h3>
      <ul>
        <li><strong>告别三大痛点</strong>：体量动辄数 GB 卡成 PPT、天正缺墙空代理框、量面积弹窗开会员。</li>
        <li><strong>渲染提速最高 17.5×</strong>：纯黑 4× MSAA + sRGB 满帧丝滑，480 万线段节点大图拖动仅 ~7.9 ms。</li>
        <li><strong>17 项专业算量 · 绝对只读</strong>：独立 <code>.mcnotes</code> 保存，绝不误改原图轴网，一键导出 CSV 汇总表。</li>
        <li><strong>四色叠图秒查变更</strong>：两点自动对齐轴网，新增/删除/修改前后一目了然。</li>
        <li><strong>免转 T3 直读天正 &amp; 矢量出图</strong>：多比例异形裁剪视口还原，A4–A0 无损打印。</li>
        <li><strong>AI MCP + BIM 语义直读</strong>：16 项本机 MCP 接口 + 零落盘无头 CLI，双端全量打通。</li>
      </ul>
      <p>
        <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.0.0/LCQCAD-2.0-Promo-30s-720p.mp4">
          <img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%20%2F%20%E4%B8%8B%E8%BD%BD-30s%20%E6%9C%89%E5%A3%B0%E9%AB%98%E6%B8%85%E5%AE%A3%E4%BC%A0%E7%89%87%20(720p%2060fps%20MP4)-0969DA?style=for-the-badge" alt="观看/下载 30s 有声高清宣传片 MP4" />
        </a>
      </p>
      <sub>规格：<code>720×1280</code>（9:16 竖屏，适合手机/微信直接转发）· H.264 60fps · AAC 立体声 · 约 13.1 MB</sub>
    </td>
  </tr>
</table>

---

<a id="why-lcqcad"></a>

## 受够了 AutoCAD + 天正 + 快速看图？我们为什么做亏麻了CAD

干造价、施工和图纸复核的人，每天都在三套工具之间反复横跳：**开图嫌重、看天正怕缺墙、量个面积到处要开会员、稍不留神还改坏原图。**  
亏麻了CAD（LCQCAD）就是为了把**高频看图、独立算量、变更审图、轻度改图与 AI/BIM 底层直读**装进一个不到 20 MB 的原生跨平台客户端里：

| 工程人高频痛点 | 传统 AutoCAD | 天正（TArch / T20） | 广联达快速看图 | **亏麻了CAD（LCQCAD）** |
| :--- | :--- | :--- | :--- | :--- |
| **体积与启动速度** | 动辄数 GB，装半小时、启动卡半天，大总图与复杂填充易吃爆内存 | 叠装在 CAD 之上更臃肿，插件冲突频发 | 轻量但常驻弹窗/推广 | **~12–19 MB 原生 C++ 客户端秒开**，隔离内存堆即时归还 OS、GPU 硬件块实例化 |
| **费用、广告与平台** | 正版昂贵、盗版有安全/合规风险；macOS 版残缺且吃内存 | 强绑定 Windows 与指定年份 AutoCAD，Mac 基本无缘 | 测量、统计、图纸对比、批注等高频刚需多需开会员；免费版受限且含广告；Mac 生态弱 | **Windows x64 + macOS Apple Silicon 原生双端，免费、无广告、不绑云账号** |
| **天正图纸兼容** | 没装对应天正插件，墙体、门窗、轴号直接变空代理框 | T3 / T6 / T8 / T20 版本割裂，不转 T3 别人就打不开，导给 BIM/Blender 极折腾 | 看图兼容不错，但不便于把天正转普通 DXF 喂给下游建模工具 | **免转 T3 原生直读常见天正图元**（墙体/门窗/房间/管线等），支持**多图批量转普通建模 DXF** 与 **BIM 语义边车导出** |
| **算量效率与原图安全** | 靠手动 `AA` / `LI` 抄进 Excel，稍不留神 `Delete` 就把原图轴网删了 | 侧重画图，并非独立造价算量流 | 适合看图测量，但不支持本地原生编辑原图，数据相对封闭 | **默认「算量模式（原图只读）」绝不误改 DWG**：内置 **17 项测量 + 点位计数 + 分类统计 + CSV / SVG / 矢量 PDF + `.mcnotes` 交接**，需要时一键切换「绘图/编辑原图」 |
| **画质、流畅度与多窗口** | 传统界面配置繁琐，高分屏细线/字形常需折腾 | 依附宿主 CAD 渲染 | 看图锐利，但多屏自由协作受限 | **纯黑 `#000000` + 4× MSAA + sRGB + GPU 静态宽线流与 24 级 LOD 满帧丝滑**，支持**拖拽标签页拆分独立多窗口 / 拖回合并** |
| **AI 协同与离线隐私** | 封闭桌面环境 | 封闭桌面环境 | 强云账户体系 | **100% 本地离线运行，零云端上传**；原生预留 **本机 MCP 文件队列桥接 + 无头 CLI 直读**，方便接入自研 AI 审图与 BIM 管线 |

> [!NOTE]
> **坦诚说清边界**：亏麻了CAD 定位为**日常工程看图、独立算量、图纸对比、轻度二维编辑与 AI/BIM 底层直读引擎**。完整的专业施工图绘制、天正专有对象的深度编辑以及复杂多页批打仍需使用具备对应能力的 CAD / 天正软件；如果您刚需**手机端现场照片批注与跨设备云同步**，推荐使用 [广联达 CAD 快速看图](https://cad.everdrawing.com/)。

---

<a id="whats-new"></a>

## v2.1.0 硬核升级与实测数据

v2.1.0 聚焦大型总平图、景观绿化图与超大管综图「**动辄吃掉 10~20 GB 内存、开图久等、开线宽缩放跌至 1 FPS**」的根源痛点，完成了 **Windows x64（Direct3D 11 / 12）与 macOS Apple Silicon（Metal）双端全链路内存与渲染架构重写**：

### 1. 30 张大型总平 / 景观 / 管综真实图纸实测（内存直降 9.6× ~ 32×，缩放 108 ~ 120 FPS）

在开启线宽显示（`thinLines=0`）与 4× MSAA + sRGB 高画质口径下，v2.1.0 实测全面解决大图爆内存与卡顿问题：

| 真实工程图纸（开启线宽 `thinLines=0`） | 2.0.0 稳态内存 / 缩放帧率 | **2.1.0 稳态内存 / 缩放帧率** | 内存降幅 / 速度提升 |
| :--- | :--- | :--- | :--- |
| **45.5 MB 大型总平图**（4.4 万实体，含 76 实例超级块） | `12.09 ~ 15.31 GB`（峰 `19.0 GB`） / `1.1 FPS` | **`534 ~ 660 MiB`**（峰 `1.07 GB`） / **`8.83 ms`（113 FPS）** | 内存降 **23×**，开图快 **2.6×**，构图快 **22×** |
| **42.6 MB 地下室管综图**（62 万实体 / 1,787 万宽线顶点） | `12.96 GB`（峰 `22.7 GB`） / 超时卡死或 `1.7 FPS` | **`1,351 ~ 1,385 MiB`** / **`9.29 ms`（108 FPS）** | 内存降 **9.6×**，峰值降 **7.1×**，稳跑 **108 FPS** |
| **3.5 MB 展示区绿化图**（3 个外参 + 超密 `ZIGZAG` 复杂线型） | `12.75 GB`（峰 `14.7 GB`） / 构图 `5.6 秒` | **`371 ~ 395 MiB`** / **`8.31 ms`（120 FPS）** | 内存降 **32×**，构图快 **13×**，假字形降 **322×** |
| **4.1 MB 植物施工图变更**（2 个外参 + 复杂线型） | `7.98 GB` / 构图 `3.6 秒` | **`495 MiB`** / **`8.49 ms`（118 FPS）** | 内存降 **16×**，构图快 **5.3×** |
| **20.6 MB 室外家具总平图** | `2.78 GB` | **`490 MiB`** / **`8.73 ms`（115 FPS）** | 内存降 **5.7×** |
| **113 MB 超大景观物料表** | `1.27 GB` / 开图 `2.5 秒` | **`354 MiB`** / 开图 **`1.2 秒`** | 内存降 **3.6×**，开图快 **2.1×** |

> 全部 30 张总平 / 景观 / 植物 / 管综真实工程图纸在开启线宽下缩放实测均稳定在 **`8.30 ~ 10.66 ms`（94 ~ 120 FPS）**，双端全套单元测试 100% 通过。

### 2. 六大底层架构重写（Win + Mac 双端同步生效）

- **DWG 读取提速 2×~3× + 导入隔离堆即时归还 OS**：`CadDatabase` 独立堆导入完毕整块物理释放（62 万实体管综图导入后内存由 **4.06 GB 降至 339 MiB**），另存同版本改为按需重读，不再常驻数百 MB 原图字节。
- **重型图块 GPU 硬件实例化 + 24 级 LOD（Metal / D3D12 / D3D11 全支持）**：高频复杂块与无内遮罩嵌套外参共享块网格池 + 每帧视锥剔除实例化绘制，45.5 MB 基准总图静态线顶点由 **1.55 亿降至 207 万**，GPU 显存由 **3.42 GB 降至 96 MB**。
- **静态 GPU 屏幕像素宽线流（`kSlotSceneWideLine`）**：彻底淘汰旧版“开启线宽时把数百万宽线每帧 CPU 挤出三角形”的瓶颈，按量化线宽分组并按长度降序排布，上传 GPU 后立即释放 CPU 副本，开线宽缩放零重建、稳锁 **100+ FPS**。
- **根治上游复杂线型假字形爆炸 Bug + 视口按需展开**：修复 `DrawContext::DrawPathImpl` 退化分支误重入导致单张绿化图炸出 **1,980 万假字形 / 12 GB 内存**的缺陷；超密复杂线型远景实线零开销，放大后按 2D 视口裁剪仅展开可见段符号。
- **`EntityVertexCache` 瘦身至 80 B + 独立 `VertexCacheHeap` 零滞留**：节点体积缩减 4.8×，静态顶点走独立 `mmap/munmap`（macOS）与独立 LFH 堆（Windows），上传 GPU 后立即批量驱逐并整块归还系统内存，杜绝堆碎片幽灵占用。
- **macOS Metal 显存预算收紧与 TBDR 分片防爆**：多版本槽位 2 帧自动回收，针对 Apple Silicon TBDR 架构将高密细线与宽线分段/分片提交，在不丢一根线、保持 4× MSAA 下将内核态 `Owned physical footprint (unmapped)` 由 **472 MB 降至 136 MB**。

👉 查看完整技术解析与基准明细：**[v2.1.0 完整更新说明](docs/release-notes/v2.1.0.md)**（上一代大版本双端视觉重构与 2.0 特性回顾见 [v2.0.0 完整更新说明](docs/release-notes/v2.0.0.md)）

---

<a id="download"></a>

## 立即下载（v2.1.0）

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Windows x64 安装包</h3>
      <p>适用：Windows 10 / 11（64 位）· 体积约 <strong>12.4 MB</strong></p>
      <p>
        <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.1.0/LCQCAD-2.1.0-Windows-x64-Setup.exe">
          <img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-LCQCAD--2.1.0--Windows--x64--Setup.exe-0078D6?style=for-the-badge" alt="下载 Windows x64 安装包" />
        </a>
      </p>
      <ul>
        <li>双击运行安装器，支持原地覆盖升级与一键关联 <code>.dwg</code> / <code>.dxf</code>。</li>
        <li>默认使用 <strong>Direct3D 11</strong> 硬件加速（4× MSAA + sRGB + GPU 块实例化与静态宽线流），也可用 <code>--gpu d3d12</code> 指定 D3D12，老旧核显/无显卡环境可用 <code>--gpu warp</code> 软件回退。</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>macOS Apple Silicon 安装包</h3>
      <p>适用：macOS 14+（M1 / M2 / M3 / M4）· 体积约 <strong>19 MB</strong></p>
      <p>
        <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.1.0/LCQCAD-2.1.0-macOS-arm64.pkg">
          <img src="https://img.shields.io/badge/%E6%8E%A8%E8%8D%90%E4%B8%8B%E8%BD%BD-LCQCAD--2.1.0--macOS--arm64.pkg-24292F?style=for-the-badge" alt="下载 macOS Apple Silicon .pkg 安装包" />
        </a>
      </p>
      <ul>
        <li><strong>推荐 <code>.pkg</code> 安装包</strong>：双击即可原地覆盖更新 <code>/Applications/LCQCAD.app</code>，自动退出旧版并清理重复分身；首次打开若提示未公证，右键 <code>.pkg</code> → 点「打开」放行即可。</li>
        <li>另提供便携压缩包：<a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.1.0/LCQCAD-2.1.0-macOS-arm64.zip"><code>LCQCAD-2.1.0-macOS-arm64.zip</code></a>（解压拖入「应用程序」）。</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/tag/v2.1.0">v2.1.0 Release 发布页</a> ·
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.1.0/SHA256SUMS.txt">SHA256SUMS.txt 校验文件</a> ·
  <a href="docs/release-notes/v2.1.0.md">2.1.0 完整更新说明</a> ·
  <a href="docs/AI-MCP-AND-BIM-INTERFACE.md">AI MCP &amp; BIM 接口文档</a> ·
  <a href="docs/release-notes/v1.3.0-guide.md">15 章完整图文使用手册</a>
</p>

---

<a id="ai-bim-interface"></a>

## AI MCP 联机与 BIM 建模预留接口

亏麻了CAD 面向 **AI 智能体协同审图/算量** 与 **下游 BIM（IFC / Blender / Revit）参数化翻模**，内置两套完全本地离线、零云端上传的标准化开放接口：

| 接口形态 | 启动/调用方式 | 开放核心能力 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **GUI 实时 MCP 桥接** | 顶栏点击 **AI 桥接按钮**（或 `--mcp` 启动）开启本机私有目录文件队列 | 开放 **16 项 RPC 接口**：图纸上下文、选区读取、按图层/类型/文字/包围盒检索图元、画布高亮与定位、多区域切片截图、新旧图纸差异比对、以及**独立 `.mcnotes` 算量汇总与试算回写（强制带 `TRIAL` 待复核标记，永不改原 DWG）** | Claude Desktop / Cursor / Antigravity / 自研 Agent 边看图、边标亮、边核量 |
| **无头 CLI + BIM 语义预留包** | `MiniCAD --dump-dwg --out-json - <图.dwg>` 或 `--headless-bundle --out-dir <目录> <图.dwg>` | 纯内存直读 DWG/DXF（零落盘），一键产出 **图元几何包 `.primitives.json`** + **天正参数化语义边车 `.bim_hints.json`（`minicad-bim-hints-1`）**，涵盖墙体中心线/厚度、门窗洞口/编号、柱、轴网、标高、**假尺寸篡改报警**及可选 AutoCAD 2018 建模 DXF | 批量解析整套结施/建施图纸、对接 IfcOpenShell / Blender Bonsai / pyRevit 等参数化建模流水线 |

👉 完整协议字段、16 项 MCP 工具列表、通用 stdio 配置模板与 BIM 边车 JSON 示例，请查阅：**[AI MCP 接口与 BIM 建模预留接口使用说明](docs/AI-MCP-AND-BIM-INTERFACE.md)**

---

<a id="screenshots"></a>

## 实机界面预览

> 以下截图均由实机（4× MSAA 纯黑高对比渲染）对脱敏示范施工图直接渲染截取，所见即所得。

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

## 核心功能全景

| 模块 | 能力一览 |
| :--- | :--- |
| **看图、多窗口与查找** | 原生读取 DWG / DXF 模型与多布局，支持**拖拽标签页拆出独立窗口 / 拖回合并**、**全图跨布局文字搜索（画布红旗定位）**、图层管理与细线开关；免转 T3 显示常见天正对象。 |
| **17 项工程测量算量** | 对齐、水平/垂直线性、坐标、弧长、点到直线、连续测量（支持点选整段圆弧）、分段长度、按图层批量计长、**点位计数（编号打点 / 框选同名图块）**；矩形面积、含弧线扣洞面积、填充面积、侧面积、面积偏移，以及圆、半径与角度。 |
| **比例、单位与夹点** | 自动读取布局视口比例并支持**两点校准**；长度支持 `m / mm`，面积默认 `㎡` 三位小数（可切 `mm²`）；选中标注可**直接拖动几何夹点或测量文字**，右侧特性面板即时修改并支持撤销。 |
| **批注、统计与交接** | 引线、文字、云线、矩形、椭圆、手绘批注；按名称或颜色自由分类、分类显隐、汇总统计导出 **CSV**、图面导出 **SVG**；本机自动保存并支持导出同名 **`.mcnotes`** 跨机器无损交接，原图换版自动校验提醒。 |
| **图纸变更对比** | 旧版与新版 DWG / DXF 一键叠图、两点对齐基准轴网、四色差异高亮（新增/删除/修改前后）、按图层筛选定位、覆盖范围复核与差异 CSV 导出。 |
| **打印与矢量 PDF** | 支持 A4 至 A0、横竖方向、纸面实时预览、适合纸张或固定比例输出、Flate 压缩**矢量 PDF 导出**及系统打印。 |
| **批量转建模 DXF 与 BIM 语义** | 多张 DWG / DXF 一键批量转为通用建模 DXF，将已识别的天正对象拆解为标准文字、图块与几何线条；无头 CLI 支持直接导出 `minicad-bim-hints-1` 参数化语义边车。 |
| **AI MCP 实时桥接** | 本机文件队列桥接协议，支持外部 AI Agent 查询实体、高亮区域、多视口截图与受保护的 `.mcnotes` 试算回写。 |
| **基础原图编辑** | 默认算量模式保护原图只读；点击右上角「绘图」或底部「编辑开」即可切入原图二维编辑（多段线、移动、复制、偏移、修剪、图层等），算量模式下也可「另存为图纸」输出纯 DWG 副本。 |

---

<a id="quick-start"></a>

## 快速上手与文档指引

> 📘 想要系统掌握全部 17 项测量工具、快捷键别名表与高频 FAQ？请直达 **[亏麻了CAD 完整 15 章使用说明](docs/release-notes/v1.3.0-guide.md)**（另附 [新手入门指南](docs/release-notes/v1.0.0-guide.md) 与 [AI MCP & BIM 接口说明](docs/AI-MCP-AND-BIM-INTERFACE.md)）。

<details>
<summary><strong>展开查看：5 分钟快速上手步骤（开图校准 · 算量统计 · 图纸对比 · 导出打印）</strong></summary>

### 1. 打开图纸并核对比例
1. 点击 **文件 → 打开** 选择 DWG / DXF（支持把标签页拖出主窗口并排对照看图），底部切换 **模型** 或对应 **布局**，双击鼠标中键可快速「缩放到全图」。
2. 在 **算量模式** 点击 **测量** 打开悬浮测量面板，点击 **标注设置 / 比例** 确认原图模型单位（建筑/精装常用 `mm`，总图常用 `m`）；布局含多个重叠视口时，指定要量的视口。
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

- **既有标注兼容**：历史版本保存的 `.mcnotes` 独立标注文件可直接用 v2.1.0 打开，默认算量模式继续保持原 DWG 只读。
- **天正对象支持范围**：天正专有对象按已实现的对象类型与数据版本逐项支持，未识别对象会在转换或诊断报告中标出；重要结算或工程复核建议与原 CAD / 天正软件交叉对照，或请出图方同步提供转普通图元副本。
- **图纸对比范围**：以已解析的可见二维几何与文字为主；对比前可查看底部「覆盖范围」确认两侧可比较图元数，遇到空布局时请切换至有内容的布局。
- **AI MCP 与 BIM 预留接口范围**：本软件提供底层本机 MCP 文件队列协议、无头 CLI 直读与 `minicad-bim-hints-1` 参数化语义规范，可由任意遵循协议的外部 stdio MCP 包装器或 BIM 建模工具接入；软件本身不内置第三方云端大模型或特定 BIM 平台的专有插件。
- **当前未交付项**：定距测量、手机现场照片批注、跨设备云同步属于当前未交付范围。

</details>

<details>
<summary><strong>展开查看：完整版本演进归档（0.8.5 → 2.1.0）</strong></summary>

| 版本 | 主要更新 | 发布说明 |
| :--- | :--- | :--- |
| **2.1.0** | 大型总平/景观/管综图内存直降 9.6×~32×、开图提速 2×~3×、GPU 硬件块实例化 + 24 级 LOD、静态 GPU 像素宽线流、复杂线型防爆与视口按需展开、隔离内存堆即时归还 OS 与 macOS Metal TBDR 分片防爆（双端满帧 108~120 FPS） | [v2.1.0.md](docs/release-notes/v2.1.0.md) |
| **2.0.0** | Metal 4× MSAA 渲染提速 6.5×~17.5× 全面反超 1.3.0、Win/Mac 视觉美学与圆角隔离、双工作区顶栏、macOS 多窗口拖动重构与标准 `.pkg` 覆盖安装包、AI MCP 与 BIM 预留接口文档 | [v2.0.0.md](docs/release-notes/v2.0.0.md) |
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
