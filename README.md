<div align="center">

<img src="docs/images/logo.png" width="112" alt="亏麻了CAD Logo" />

<h1>亏麻了CAD（LCQCAD）</h1>

<p>
  <strong>LCQ = Loss（亏损）· Cost（成本）· Quantity（工程量）</strong><br />
  基于 MiniCAD 源码持续重构的独立 CAD 引擎，面向工程看图、测量算量、图纸复核与 BIM 数据提取
</p>

<p>
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/tag/v2.2.0"><img src="https://img.shields.io/badge/Release-v2.2.0-0969DA?style=flat-square" alt="Latest Release v2.2.0" /></a>
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.2.0/LCQCAD-2.2.0-Windows-x64-Setup.exe"><img src="https://img.shields.io/badge/Windows%2010%2F11%20x64-Direct3D%2011-0078D6?style=flat-square" alt="Windows 10/11 x64 Direct3D 11" /></a>
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.2.0/LCQCAD-2.2.0-macOS-arm64.pkg"><img src="https://img.shields.io/badge/macOS%20Apple%20Silicon-Metal%204%C3%97%20MSAA-24292F?style=flat-square" alt="macOS Apple Silicon Metal" /></a>
  <a href="docs/AI-MCP-AND-BIM-INTERFACE.md"><img src="https://img.shields.io/badge/AI%20%26%20BIM-MCP%20%E4%B8%8E%E6%97%A0%E5%A4%B4%E7%9B%B4%E8%AF%BB-7C3AED?style=flat-square" alt="AI MCP 与 BIM 预留接口" /></a>
  <a href="https://github.com/CHMOSE023/MiniCAD"><img src="https://img.shields.io/badge/Base-%E5%BC%80%E6%BA%90%20MiniCAD%20(MIT)-2DA44E?style=flat-square" alt="基于开源 MiniCAD" /></a>
  <a href="#font-compliance"><img src="https://img.shields.io/badge/%E5%AD%97%E4%BD%93%E5%90%88%E8%A7%84-100%25%20%E7%BA%AF%E5%BC%80%E6%BA%90%E5%AD%97%E5%BA%93-16A34A?style=flat-square" alt="100% 纯开源字库合规" /></a>
  <img src="https://img.shields.io/badge/%E6%9C%AC%E5%9C%B0%E7%A6%BB%E7%BA%BF-%E5%85%8D%E8%B4%B9%E6%97%A0%E5%B9%BF%E5%91%8A-EA580C?style=flat-square" alt="免费本地无广告" />
</p>

<p>
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/latest"><strong>更新与下载</strong></a> ·
  <a href="#download">安装说明</a> ·
  <a href="#whats-new">2.2.0 新特性</a> ·
  <a href="#version-history">版本迭代史</a> ·
  <a href="#font-compliance">字体合规说明</a> ·
  <a href="#copyright-and-license">版权声明</a> ·
  <a href="#why-lcqcad">痛点对比</a> ·
  <a href="#ai-bim-interface">AI MCP &amp; BIM</a> ·
  <a href="#screenshots">界面预览</a> ·
  <a href="#quick-start">上手指南</a>
</p>

<br />

<img src="docs/images/hero-main.png" width="100%" alt="亏麻了CAD 纯黑 4× MSAA 高对比看图与独立只读算量界面" />

<sub>▲ 亏麻了CAD <strong>v2.2.0</strong> 实机界面（脱敏示范图，2560×1600 2× Retina）：「算量 | 绘图」双工作区顶栏、纯黑 <code>#000000</code> + 4× MSAA + sRGB 高对比画质，默认原图只读，同屏完成含弧线面积/长度/侧面积/点位计数与审图批注</sub>

</div>

---

> [!IMPORTANT]
> **LCQCAD 由 HJX 工程数字化团队独立开发、维护和发布。** 团队基于 MiniCAD 源码，持续改造 DWG 数据处理、图形渲染和布局视口，并开发工程测量、独立批注与图纸比对功能。
>
> 本仓库提供免费安装包、校验文件和使用文档。LCQCAD 的新增与改写源码未在此公开。详见[版权声明](#copyright-and-license)和[字体说明](#font-compliance)。

---

<a id="download"></a>

## 更新下载与安装

**[下载最新正式版](https://github.com/449556701he-tech/KuimaliaoCAD/releases/latest)** · [全部版本与校验文件](https://github.com/449556701he-tech/KuimaliaoCAD/releases) · [版权声明](https://github.com/449556701he-tech/KuimaliaoCAD#copyright-and-license)

请按系统和处理器选择安装包。下列链接固定指向 v2.2.0，内部测试版用户请先核对版本号，避免覆盖较新的版本。

### v2.2.0 安装包

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Windows 10 / 11（64 位 x64）</h3>
      <p>适用：Windows 10 / Windows 11（64 位）· 原生 Direct3D 11</p>
      <p>
        <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.2.0/LCQCAD-2.2.0-Windows-x64-Setup.exe">
          <img src="https://img.shields.io/badge/%E6%8E%A8%E8%8D%90%E4%B8%8B%E8%BD%BD-LCQCAD--2.2.0--Windows--x64--Setup.exe-0078D6?style=for-the-badge" alt="下载 Windows x64 安装包" />
        </a>
      </p>
      <ul>
        <li><strong>安装版（推荐）</strong>：双击安装，支持原地覆盖升级、开始菜单快捷方式及一键关联 <code>.dwg</code> / <code>.dxf</code>。</li>
        <li><strong>绿色便携版</strong>：<a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.2.0/LCQCAD-2.2.0-Windows-x64-Portable.zip"><code>LCQCAD-2.2.0-Windows-x64-Portable.zip</code></a>（解压即用，不写系统注册表）。</li>
        <li>默认使用 <strong>Direct3D 11</strong> 硬件加速（4× MSAA + sRGB + GPU 块实例化与静态宽线流），无独立显卡或远程桌面环境可使用 <code>--gpu warp</code> 软件渲染回退。</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>macOS Apple Silicon（M1–M4）</h3>
      <p>适用：macOS 14+（Apple Silicon arm64）· 原生 Metal 4× MSAA</p>
      <p>
        <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.2.0/LCQCAD-2.2.0-macOS-arm64.pkg">
          <img src="https://img.shields.io/badge/%E6%8E%A8%E8%8D%90%E4%B8%8B%E8%BD%BD-LCQCAD--2.2.0--macOS--arm64.pkg-24292F?style=for-the-badge" alt="下载 macOS Apple Silicon .pkg 安装包" />
        </a>
      </p>
      <ul>
        <li><strong><code>.pkg</code> 安装版（推荐）</strong>：双击原地覆盖更新 <code>/Applications/LCQCAD.app</code>，自动退出旧版并清理重复分身。</li>
        <li><strong>绿色便携版</strong>：<a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.2.0/LCQCAD-2.2.0-macOS-arm64.zip"><code>LCQCAD-2.2.0-macOS-arm64.zip</code></a>（解压拖入「应用程序」）。</li>
        <li>若首次打开触发 Gatekeeper 提示，请右键 <code>.pkg</code> → 点「打开」，或在终端执行 <code>xattr -dr com.apple.quarantine /Applications/LCQCAD.app</code>。</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/tag/v2.2.0">v2.2.0 Release 发布页</a> ·
  <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.2.0/SHA256SUMS.txt">SHA256SUMS.txt 校验文件</a> ·
  <a href="docs/release-notes/v2.2.0.md">v2.2.0 完整更新说明</a> ·
  <a href="docs/AI-MCP-AND-BIM-INTERFACE.md">AI MCP &amp; BIM 接口文档</a> ·
  <a href="docs/release-notes/v1.3.0-guide.md">15 章完整图文使用手册</a>
</p>

---

<a id="whats-new"></a>

## v2.2.0 核心更新：商业级稳定性、字体合规与看图体验打磨

在 v2.1.0 将大型总平/景观/管综图内存压低 **9.6× ~ 32×**、稳跑 **108 ~ 120 FPS** 的基础上，v2.2.0 面向真实工程一线做了全面体检与商业级加固：

1. **全缩放文字始终显示 & SHX 测量标注修复**：彻底移除视口与 GPU 着色器中的亚像素微字误剔除逻辑，根治缩小时文字必须放大很大才显示、以及大坐标系 SHX 字体导致测量标注文字消失的问题。
2. **AutoCAD 规范对齐的布局视口显示与测量**：修复视口落在 `DEFPOINTS` 等关闭/冻结图层时布局内容空白、对象捕捉失效、布局测量第二点退回的缺陷——关闭/冻结图层仅隐藏视口边框，视口内模型内容与测量照常精准生效。
3. **模型与布局开图「防飞点智能居中」**：采用「递归最大区间断层切分（>45% 纯黑虚空）+ P5–P95 核心 2.5 倍去飞点」算法，彻底解决远方飞点或废弃空视口导致开图缩成一个小点或纯黑空白的问题，并排多图框绝不误切；双击中键或 `ZOOM S` 秒回主体，`ZOOM A` 查看含飞点全图。
4. **双窗口并行渲染与双击标题栏放大零卡死**：Metal 与 D3D11 共享字形/块网格库升级为 **4 版本 LRU 多文档缓存池**，多窗口活跃时互不踢缓存；Metal 采用每窗口独立 3-in-flight 门控，macOS 双击标题栏放大改为异步派发并加入 `CADisplayLink` 切屏自愈看门狗，彻底根治双窗卡死与全屏卡死。
5. **缩放和平移零图元消失闪烁**：移除交互期间粗线强行归零变细再回弹的跳变，精绘与交互亚像素阈值压至 `<1px`，消除圆弧/家具短折线整格蒸发与 25 万段门槛整屏闪跳，百万顶点大图交互全程丝滑。
6. **标签拖拽重写 & 开图拖动标题栏修复**：重构 `TabView` 拖拽排序与视觉跟随（宽窄标签对称防抖、标题栏横向滑移不误拆窗、拆窗精准跟手、零无谓重绘），并修复打开图纸后常驻测量悬浮条误拦截标题栏空白处拖动窗口的缺陷。
7. **原生 `.ctb` / `.stb` 打印样式表与批量矢量出图**：原生解析 AutoCAD PIA+zlib 打印样式表，内置 `monochrome`、`acad`、`Grayscale`、`Screening50`，支持逐线段独立笔宽、异尺寸多页矢量 PDF 及 `--plot` 按图框无头批打。
8. **数据安全与 100% 开源字体合规**：全保存路径统一原子落盘（临时文件 + `fsync` + `.bak` + 原子替换）与崩溃自动恢复；公开发布包彻底剥离第三方商业字体，内置自研 MIT 西文字体 + 开源中日韩字库 + 228 条设计院字体别名字典，并支持一键导入自有字体。

👉 查阅完整技术明细与修复清单：**[v2.2.0 完整更新说明](docs/release-notes/v2.2.0.md)**

---

<a id="version-history"></a>

## 完整版本迭代路线（v0.8.5 → v2.2.0）

从最早的个人算量小工具到今天双端原生 120 FPS、支持 AI MCP 与 BIM 语义直读的工程看图算量软件，每一次大版本迭代均对应真实工程痛点的系统级攻关：

| 版本 | 迭代主题 | 核心里程碑与技术演进 | 详细说明 |
| :--- | :--- | :--- | :--- |
| **v2.2.0** | **商业级稳定性 · 字体合规 · 交互精修** | **100% 开源合规字体公开版**（自研 MIT `minicad_ascii.shx` / `minicad_ltypeshp.shx` + 228 条设计院别名 + 拖入热装 + 自动扫描正版 CAD 字体）；**全缩放文字始终显示**；`DEFPOINTS` 冻结视口与布局测量修复；模型/布局**防飞点智能居中**；**双窗口 4 版本 LRU 池 & 双击标题栏零卡死**；**缩放平移零消失闪烁**；标签拖拽重写与开图拖标题栏修复；**原生 `.ctb`/`.stb` 打印样式表与多页矢量 PDF**；原子落盘与崩溃恢复；收敛聚焦 Win10/11(D3D11) + macOS(Metal) | [v2.2.0.md](docs/release-notes/v2.2.0.md) |
| **v2.1.0** | **大图内存直降 9.6×~32× · 120 FPS 引擎重写** | DWG 读取提速 2×~3× 与导入隔离堆即时归还 OS；**重型图块 GPU 硬件实例化 + 24 级 LOD**；**静态 GPU 屏幕像素宽线流**告别开线宽 1 FPS 卡顿；根治上游复杂线型假字形爆炸 Bug 并实现视口按需展开；`EntityVertexCache` 瘦身至 80 B + 独立隔离堆零碎片；Metal TBDR 分片防爆（45.5 MB 总平图内存由 15.3 GB 降至 **534 MiB / 113 FPS**） | [v2.1.0.md](docs/release-notes/v2.1.0.md) |
| **v2.0.0** | **渲染提速 17.5× · 双工作区 · AI MCP & BIM** | Metal 4× MSAA 渲染提速 **6.5×~17.5×**；Win/Mac 平台视觉美学与圆角解耦；全新「算量 \| 绘图」无缝贴边双工作区顶栏；macOS 多窗口拖动重构与标准 `.pkg` 覆盖安装器；正式开放 **16 项本机 AI MCP 接口**与 **`minicad-bim-hints-1` 无头 BIM 语义直读协议** | [v2.0.0.md](docs/release-notes/v2.0.0.md) |
| **v1.4.0** | **纯黑 4× MSAA 画质 · 原生多窗口** | Win + Mac 双端升级纯黑 `#000000` + 4× MSAA + sRGB 高对比画质；支持**拖拽标签页拆出独立多窗口 / 拖回合并**；32 视口切布局提速 14×；渐变总图内存降 99.5%；完成 350 张实景工程图显示体检修复 | [v1.4.0.md](docs/release-notes/v1.4.0.md) |
| **v1.3.0** | **离电低功耗 · 全图查找 · 完整手册** | macOS 离电按需渲染重构；巨型嵌套图块与多视口缩放提速；**全图跨布局文字搜索（红旗定位）**；双模式右键菜单与天正墙体兼容增强；配套推出 15 章图文使用手册 | [v1.3.0.md](docs/release-notes/v1.3.0.md) |
| **v1.2.3** | **天正批量转建模 DXF** | 支持多张 DWG/DXF 一键批量转为通用建模 DXF，恢复更多天正参数化对象，修复梁图反向 `XCLIP` 裁剪异常 | [v1.2.3.md](docs/release-notes/v1.2.3.md) |
| **v1.2.0** | **夹点编辑 · 点位计数 · 矢量 PDF 压缩** | 独立算量体系完善，新增选中标注**直接拖动夹点/文字**、**点位计数**（手动打点 / 框选同名图块）与 Flate 压缩矢量 PDF | [Releases](https://github.com/449556701he-tech/KuimaliaoCAD/releases) |
| **v1.1.0** | **专业出图与定比例矢量 PDF** | 新增 A4–A0 图纸打印、纸面实时预览、适合纸张与固定比例矢量 PDF 输出 | [v1.1.0.md](docs/release-notes/v1.1.0.md) |
| **v1.0.2** | **自动备份 · `.mcnotes` 跨机交接** | 本机测量自动备份、同名 `.mcnotes` 跨机防误配校验、开图定位主体与系统文件关联 | [v1.0.2.md](docs/release-notes/v1.0.2.md) |
| **v1.0.1** | **算量/绘图一键切换** | 绘图与修改页切换原图编辑模式、状态栏编辑开关、拆分图纸另存与标注另存 | [v1.0.1.md](docs/release-notes/v1.0.1.md) |
| **v1.0.0** | **独立算量与四色图纸对比成型** | 全部测量工具统一放置交互、连续测量整段圆弧预览、原创测量图标、新旧图纸四色叠图对比、D3D11 兼容启动 | [v1.0.0.md](docs/release-notes/v1.0.0.md) |
| **v0.8.5–0.8.11** | **雏形起步** | 原生 macOS / Windows 测量批注起步、默认原图只读算量模式、分类汇总统计与双平台安装包首次交付 | [Releases](https://github.com/449556701he-tech/KuimaliaoCAD/releases) |

---

<a id="font-compliance"></a>

## 字体架构与版权合规说明（为什么公开版既合规又不乱码）

工程行业中，大量图纸依赖 AutoCAD 专有 `.shx`（`simplex.shx`、`romans.shx`、`txt.shx`、`gbenor.shx`）、天正专有字库（`TSSDCHN.SHX`、`tssdeng.shx`）或中易商业字库（`GB2312.ttf`、`HZTXT.SHX`）。**这些字体均属于各自厂商的专有版权资产，软件公开发布包依法不得私自打包再分发。**

为兼顾 **100% 法律合规** 与 **开箱看图不乱码、不缺符号**，亏麻了CAD v2.2.0 采用 **四层工程字体引擎**：

| 层级 | 来源与合规性质 | 覆盖能力 |
| :--- | :--- | :--- |
| **第 1 层：自研 + 开源内置字库**（公开包 100% 内置） | **MIT 原创自研**（`minicad_ascii.shx`、`minicad_ltypeshp.shx`、原创工程矢量符号库）+ **开源公众授权**（`minicad_sc/tc/jp/kr.shx`，文鼎 `ARPHICPL`）+ **SIL OFL 1.1**（`NotoSansSC-UI.ttf`、`NotoSansKR-UI.otf`） | 开箱即完整显示 ASCII 字母数字、简繁日韩单线工程字、常用复杂线型符号，以及钢筋等级 `%%130`–`%%134`、型钢、标高、坡度、焊缝等国标工程符号 |
| **第 2 层：228 条国内设计院字体别名字典**（内置 `font_alias_cn.json`） | 原创映射规则（零第三方字体文件） | 当图纸引用 `tssdeng`、`tssdchn`、`hztxt`、`hzfs`、`romans`、`simplex`、`gbcbig`、`fangsong_gb2312` 等常见设计院字体名而本机未装原字体时，自动智能映射至风格与字宽接近的合规替代字库，彻底告别满屏问号与乱码 |
| **第 3 层：本机正版 CAD 字体自动探测** | 只读读取用户本机已合法安装的字体 | 自动扫描系统字体目录以及本机已安装的正版 AutoCAD / 天正 / 探索者 / 中望 / 浩辰字体目录，无需手动拷贝即可自动命中原版字形 |
| **第 4 层：用户自有字体拖入热安装** | 仅存放在用户本机用户数据目录 | 如需 100% 像素级还原特定设计院专有字形，可将您**合法持有的** `.shx` / `.ttf` / `.otf` / `.ttc` 文件：<br />① **直接拖入 LCQCAD 主窗口**，软件自动拷贝并即时重载刷新当前图纸；<br />② 或手动放入用户字体目录：<br />• Windows：`%LOCALAPPDATA%\LCQCAD\Fonts\`<br />• macOS：`~/Library/Application Support/LCQCAD/Fonts/` |

> [!TIP]
> **开图字体诊断**：打开图纸后若存在缺失或触发替代的字体，底部状态栏会显示克制的诊断徽标，点击即可一目了然查看「图纸要求的字体名 → 实际使用的替代字体」，方便按需补充。

---

<a id="copyright-and-license"></a>

## 版权声明与引擎来源

[LCQCAD 官方仓库](https://github.com/449556701he-tech/KuimaliaoCAD) · [更新与下载](https://github.com/449556701he-tech/KuimaliaoCAD/releases/latest) · [第三方许可](THIRD_PARTY_NOTICES.md)

亏麻了CAD（LCQCAD）是一款独立开发和维护的 CAD 引擎。我们以 [MiniCAD](https://github.com/CHMOSE023/MiniCAD) 源码为基础，持续重构核心模块，并独立管理版本、测试与发布。

团队围绕工程图纸的实际使用，逐步改写了 DWG 解析与对象建库、图块显示、布局视口裁剪和图形渲染等模块。测量与批注可独立于原图保存，图纸比对、按图框出图及 BIM 数据提取由 LCQCAD 持续迭代。

1. **LCQCAD 原创部分 © 2026 HJX 工程数字化团队**
   - 版权声明涵盖团队独立编写的程序、对既有代码改写中形成的原创部分及原创文档。项目由 HJX（大胖爱吃肉）维护。
   - 公开版免费供个人及企业工程从业者看图、算量与复核。欢迎分享官方发布页链接。禁止将 LCQCAD 发行包收费倒卖、去除署名后重新打包、冒充官方发行或捆绑推广软件分发。
2. **MiniCAD 与第三方组件**
   - MiniCAD © 2026 CHMOSE023，采用 [MIT 许可证](LICENSE)。感谢原作者和贡献者。LCQCAD 由本团队独立发布，不代表 MiniCAD 上游项目。
   - 上游代码、第三方组件和字体的版权归各自权利人所有。上述声明和发行限制不改变其原有许可授予的权利。具体见[第三方声明](THIRD_PARTY_NOTICES.md)和[随附许可证](licenses/)。
3. **商标与免责声明**
   - `AutoCAD`、`DWG` 为 Autodesk, Inc. 在美国和/或其他国家或地区的注册商标或商标；`天正`、`TArch` 为北京天正软件股份有限公司注册商标。本软件为独立工具，与上述厂商无任何隶属、授权或官方合作关系。
   - 本软件按“现状（AS IS）”免费提供；在正式工程结算、招投标清标与商务交付前，请务必结合图纸原单位、视口比例与现场资料交叉复核。

---

<a id="promo-video"></a>

## 30 秒官方宣传动画

<table>
  <tr>
    <td width="280" align="center" valign="middle">
      <a href="https://github.com/449556701he-tech/KuimaliaoCAD/releases/download/v2.0.0/LCQCAD-2.0-Promo-30s-720p.mp4" title="点击观看 / 下载 720p 60fps 有声高清完整版 MP4">
        <img src="docs/images/promo-preview.gif" width="260" alt="LCQCAD 30秒官方宣传动画预览" />
      </a>
      <br />
      <sub>2× 速动态预览 · 点击画面获取有声完整版</sub>
    </td>
    <td valign="middle">
      <h3>30 秒速览亏麻了CAD 核心体验</h3>
      <ul>
        <li><strong>告别三大痛点</strong>：体量动辄数 GB 卡成 PPT、天正缺墙空代理框、量面积弹窗开会员。</li>
        <li><strong>120 FPS 大图满帧</strong>：纯黑 4× MSAA + sRGB + GPU 块实例化，45.5 MB 总平图内存仅 ~534 MiB、113 FPS。</li>
        <li><strong>17 项专业算量 · 绝对只读</strong>：独立 <code>.mcnotes</code> 保存，绝不误改原图轴网，一键导出 CSV 汇总表。</li>
        <li><strong>四色叠图秒查变更</strong>：两点自动对齐轴网，新增/删除/修改前后一目了然。</li>
        <li><strong>免转 T3 直读天正 &amp; CTB 矢量出图</strong>：多比例异形裁剪视口还原，A4–A0 无损打印。</li>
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
| **体积与启动速度** | 动辄数 GB，装半小时、启动卡半天，大总图与复杂填充易吃爆内存 | 叠装在 CAD 之上更臃肿，插件冲突频发 | 轻量但常驻弹窗/推广 | **~10–16 MB 原生 C++ 客户端秒开**，隔离内存堆即时归还 OS、GPU 硬件块实例化 |
| **费用、广告与平台** | 正版昂贵、盗版有安全/合规风险；macOS 版残缺且吃内存 | 强绑定 Windows 与指定年份 AutoCAD，Mac 基本无缘 | 测量、统计、图纸对比、批注等高频刚需多需开会员；免费版受限且含广告；Mac 生态弱 | **Windows 10/11 x64 + macOS Apple Silicon 原生双端，免费、无广告、不绑云账号** |
| **天正图纸与字体** | 没装对应天正插件与字库，墙体、门窗、轴号直接变空代理框或乱码 | T3 / T6 / T8 / T20 版本割裂，不转 T3 别人就打不开 | 看图兼容不错，但不便于把天正转普通 DXF 喂给下游建模工具 | **免转 T3 原生直读常见天正图元** + **228 条设计院字体别名与拖入热装**，支持批量转建模 DXF 与 BIM 语义导出 |
| **算量效率与原图安全** | 靠手动 `AA` / `LI` 抄进 Excel，稍不留神 `Delete` 就把原图轴网删了 | 侧重画图，并非独立造价算量流 | 适合看图测量，但不支持本地原生编辑原图，数据相对封闭 | **默认「算量模式（原图只读）」绝不误改 DWG**：内置 **17 项测量 + 点位计数 + 分类统计 + CSV / SVG / 矢量 PDF + `.mcnotes` 交接**，需要时一键切换「绘图/编辑原图」 |
| **画质、流畅度与多窗口** | 传统界面配置繁琐，高分屏细线/字形常需折腾 | 依附宿主 CAD 渲染 | 看图锐利，但多屏自由协作受限 | **纯黑 `#000000` + 4× MSAA + sRGB + GPU 静态宽线流与全缩放清晰文字**，支持**流畅拖拽标签拆出独立多窗口 / 拖回合并** |
| **AI 协同与离线隐私** | 封闭桌面环境 | 封闭桌面环境 | 强云账户体系 | **100% 本地离线运行，零云端上传、零遥测**；原生预留 **本机 MCP 文件队列桥接 + 无头 CLI 直读** |

> [!NOTE]
> **坦诚说清边界**：亏麻了CAD 定位为**日常工程看图、独立算量、图纸对比、轻度二维编辑与 AI/BIM 底层直读引擎**。完整的专业施工图绘制、天正专有对象的深度编辑仍需使用具备对应能力的 CAD / 天正软件；如果您刚需**手机端现场照片批注与跨设备云同步**，推荐使用 [广联达 CAD 快速看图](https://cad.everdrawing.com/)。

---

## 大型真实工程图纸性能实测（30 张总平 / 景观 / 管综大图）

在开启线宽显示（`thinLines=0`）与 4× MSAA + sRGB 高画质口径下，v2.1+ 引擎架构（v2.2.0 完整继承并加固双窗与缩放稳定性）实测表现：

| 真实工程图纸（开启线宽 `thinLines=0`） | 旧版 2.0.0 稳态内存 / 帧率 | **当前引擎稳态内存 / 缩放帧率** | 内存降幅 / 速度提升 |
| :--- | :--- | :--- | :--- |
| **45.5 MB 大型总平图**（4.4 万实体，含 76 实例超级块） | `12.09 ~ 15.31 GB` / `1.1 FPS` | **`534 ~ 660 MiB`** / **`8.83 ms`（113 FPS）** | 内存降 **23×**，开图快 **2.6×**，构图快 **22×** |
| **42.6 MB 地下室管综图**（62 万实体 / 1,787 万宽线顶点） | `12.96 GB` / 超时或 `1.7 FPS` | **`1,351 ~ 1,385 MiB`** / **`9.29 ms`（108 FPS）** | 内存降 **9.6×**，峰值降 **7.1×**，稳跑 **108 FPS** |
| **3.5 MB 展示区绿化图**（3 个外参 + 超密 `ZIGZAG` 线型） | `12.75 GB` / 构图 `5.6 秒` | **`371 ~ 395 MiB`** / **`8.31 ms`（120 FPS）** | 内存降 **32×**，构图快 **13×** |
| **20.6 MB 室外家具总平图** | `2.78 GB` | **`490 MiB`** / **`8.73 ms`（115 FPS）** | 内存降 **5.7×** |
| **113 MB 超大景观物料表** | `1.27 GB` / 开图 `2.5 秒` | **`354 MiB`** / 开图 **`1.2 秒`** | 内存降 **3.6×**，开图快 **2.1×** |
| **207.8 万线段大型精装平面图**（v2.2.0 零闪烁压测） | — | **`8.37 ms/帧`（119 FPS，零重建/零闪跳）** | 缩放平移全图元稳定无闪烁 |

---

<a id="ai-bim-interface"></a>

## AI MCP 联机与 BIM 建模预留接口

亏麻了CAD 面向 **AI 智能体协同审图/算量** 与 **下游 BIM（IFC / Blender / Revit）参数化翻模**，内置两套完全本地离线、零云端上传的标准化开放接口：

| 接口形态 | 启动/调用方式 | 开放核心能力 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **GUI 实时 MCP 桥接** | 顶栏点击 **AI 桥接按钮**（或 `--mcp` 启动）开启本机私有目录文件队列 | 开放 **16 项 RPC 接口**：图纸上下文、选区读取、按图层/类型/文字/包围盒检索图元、画布高亮与定位、多区域切片截图、新旧图纸差异比对、以及**独立 `.mcnotes` 算量汇总与试算回写（强制带 `TRIAL` 待复核标记，永不改原 DWG）** | Claude Desktop / Cursor / Antigravity / 自研 Agent 边看图、边标亮、边核量 |
| **无头 CLI + BIM 语义预留包** | `MiniCAD --dump-dwg --out-json - <图.dwg>` 或 `--headless-bundle --out-dir <目录> <图.dwg>` | 纯内存直读 DWG/DXF（零落盘），一键产出 **图元几何包 `.primitives.json`** + **天正参数化语义边车 `.bim_hints.json`（`minicad-bim-hints-1`）**，涵盖墙体中心线/厚度、门窗洞口/编号、柱、轴网、标高、**假尺寸篡改报警**、可选 AutoCAD 2018 建模 DXF 与 `--plot` 批量出图 | 批量解析整套结施/建施图纸、对接 IfcOpenShell / Blender Bonsai / pyRevit 等参数化建模流水线 |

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
      <strong>4. 多视口布局精准裁剪 &amp; CTB 矢量出图</strong><br />
      完整还原纸空间多比例视口（1:100 总平面 + 1:50 / 1:75 节点放大详图）与工程图签，支持矩形与任意异形裁剪视口、布局视口比例自动算量，以及原生 <code>.ctb</code>/<code>.stb</code> 笔宽样式与 A4–A0 多页矢量 PDF 导出。
    </td>
  </tr>
</table>

---

## 核心功能全景

| 模块 | 能力一览 |
| :--- | :--- |
| **看图、多窗口与查找** | 原生读取 DWG / DXF 模型与多布局，支持**拖拽标签页拆出独立窗口 / 拖回合并**、**防飞点智能居中**、**全缩放文字始终显示**、**全图跨布局文字搜索（画布红旗定位）**、图层管理与细线开关；免转 T3 显示常见天正对象。 |
| **17 项工程测量算量** | 对齐、水平/垂直线性、坐标、弧长、点到直线、连续测量（支持点选整段圆弧）、分段长度、按图层批量计长、**点位计数（编号打点 / 框选同名图块）**；矩形面积、含弧线扣洞面积、填充面积、侧面积、面积偏移，以及圆、半径与角度。 |
| **比例、单位与夹点** | 自动读取 `$INSUNITS` 与布局视口比例并支持**两点校准**；长度支持 `m / mm`，面积默认 `㎡` 三位小数（可切 `mm²`）；选中标注可**直接拖动几何夹点或测量文字**，右侧特性面板即时修改并支持撤销。 |
| **批注、统计与交接** | 引线、文字、云线、矩形、椭圆、手绘批注；按名称或颜色自由分类、分类显隐、汇总统计导出 **CSV**、图面导出 **SVG**；原子落盘自动备份并支持导出同名 **`.mcnotes`** 跨机器无损交接，原图换版自动校验提醒。 |
| **图纸变更对比** | 旧版与新版 DWG / DXF 一键叠图、两点对齐基准轴网、四色差异高亮（新增/删除/修改前后）、按图层筛选定位、覆盖范围复核与差异 CSV 导出。 |
| **CTB/STB 打印与多页矢量 PDF** | 原生解析 AutoCAD `.ctb`/`.stb` 打印样式表，内置 `monochrome` / `acad` / `Grayscale` / `Screening50`；支持 A4 至 A0、逐线段独立笔宽、异尺寸多页 Flate 压缩**矢量 PDF 导出**、系统打印及 `--plot` 无头批量出图。 |
| **批量转建模 DXF 与 BIM 语义** | 多张 DWG / DXF 一键批量转为通用建模 DXF，将已识别的天正对象拆解为标准文字、图块与几何线条；无头 CLI 支持直接导出 `minicad-bim-hints-1` 参数化语义边车。 |
| **AI MCP 实时桥接** | 本机文件队列桥接协议，支持外部 AI Agent 查询实体、高亮区域、多视口截图与受保护的 `.mcnotes` 试算回写。 |
| **基础原图编辑与安全落盘** | 默认算量模式保护原图只读；点击右上角「绘图」或底部「编辑开」切入原图二维编辑，全路径原子落盘防损坏、崩溃自动草稿恢复。 |

---

<a id="quick-start"></a>

## 快速上手与文档指引

> 📘 想要系统掌握全部 17 项测量工具、快捷键别名表与高频 FAQ？请直达 **[亏麻了CAD 完整 15 章使用说明](docs/release-notes/v1.3.0-guide.md)**（另附 [新手入门指南](docs/release-notes/v1.0.0-guide.md) 与 [AI MCP & BIM 接口说明](docs/AI-MCP-AND-BIM-INTERFACE.md)）。

<details>
<summary><strong>展开查看：5 分钟快速上手步骤（开图校准 · 算量统计 · 图纸对比 · 导出打印）</strong></summary>

### 1. 打开图纸并核对比例
1. 点击 **文件 → 打开** 选择 DWG / DXF（支持把标签页拖出主窗口并排对照看图），底部切换 **模型** 或对应 **布局**；双击鼠标中键或执行 `ZOOM S` 秒回主体核心图区（`ZOOM A` 查看含飞点全图）。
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

### 5. CTB/STB 打印图纸或导出矢量 PDF
- 点击 **文件 → 打印图纸**，选择纸张（A4–A0）、打印样式表（`monochrome` / `acad` / 自定义 `.ctb`、`.stb`）、方向与范围；预览确认后可一键导出 Flate 压缩矢量 PDF 或调用系统打印。

</details>

<details>
<summary><strong>展开查看：兼容性说明与已知范围</strong></summary>

- **既有标注兼容**：历史版本保存的 `.mcnotes` 独立标注文件可直接用 v2.2.0 打开，默认算量模式继续保持原 DWG 只读。
- **天正对象支持范围**：天正专有对象按已实现的对象类型与数据版本逐项支持，未识别对象会在转换或开图诊断面板中标出；重要结算或工程复核建议与原 CAD / 天正软件交叉对照，或请出图方同步提供转普通图元副本。
- **图纸对比范围**：以已解析的可见二维几何与文字为主；对比前可查看底部「覆盖范围」确认两侧可比较图元数。
- **AI MCP 与 BIM 预留接口范围**：本软件提供底层本机 MCP 文件队列协议、无头 CLI 直读与 `minicad-bim-hints-1` 参数化语义规范，可由任意遵循协议的外部 stdio MCP 包装器或 BIM 建模工具接入；软件本身不内置第三方云端大模型或特定 BIM 平台的专有插件。
- **当前未交付项**：定距测量、手机现场照片批注、跨设备云同步属于当前未交付范围。

</details>

---

<a id="community"></a>

## 交流反馈与版本归档

- **项目维护**由 HJX（大胖爱吃肉）负责。
- **问题反馈与交流**：遇到异常显示图纸、算量需求建议或技术交流，欢迎前往 [GitHub Issues](https://github.com/449556701he-tech/KuimaliaoCAD/issues) 提交反馈，或通过 QQ 联系作者：**`449556701`**。
- **历史版本归档**：所有历史版本的双平台安装包与校验文件均归档在 [Releases 页面](https://github.com/449556701he-tech/KuimaliaoCAD/releases)。

<div align="center">
<sub>亏麻了CAD（LCQCAD）· 让造价、施工与图纸复核少一点折腾，多一点从容</sub>
</div>
