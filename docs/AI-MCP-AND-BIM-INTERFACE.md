# 亏麻了CAD（LCQCAD）AI MCP 接口与 BIM 建模预留接口使用说明

> 本文档面向希望将 **亏麻了CAD（LCQCAD）** 接入 AI 审图 / 算量 Agent（如 Antigravity、Claude、Cursor、Codex 等支持 MCP 协议的客户端）或对接下游 **BIM 参数化翻模管线**（如 Blender + Bonsai IFC4、Revit API / pyRevit、自研建模引擎）的开发者与工程技术人员。
>
> **数据安全声明**：LCQCAD 100% 本地离线运行；任何 AI / BIM 接口调用均在本地完成，**原图 DWG / DXF 全程只读保护**，不会自动上传本地图纸或 BIM 成果。

---

## 一、整体架构与双通道设计

LCQCAD 为 AI 与 BIM 下游提供了**在线交互（GUI 桥接）**与**无头批处理（Headless CLI）**两条互补通道：

| 通道 | 适用场景 | 交互方式 |
| :--- | :--- | :--- |
| **1. 在线交互桥接（`--mcp` / GUI 一键开启）** | 人机协同审图、实时高亮定位、按当前视野截屏复核、向独立 `.mcnotes` 层回写 AI 试算记录 | 主进程挂载本地安全文件队列（主线程安全执行），由标准 `stdio` MCP Server 转发调用 |
| **2. 无头直读命令行（Headless CLI）** | 批量 DWG 零落盘解析、自动化导出 BIM 语义包、按图框/大样切片高清渲染、CI/后台脚本管线 | 直接调用 `MiniCAD` 可执行文件，零弹窗、零 Dock 跳动、支持 stdout (`-`) 流式输出 JSON |

---

## 二、AI MCP 联机接口使用说明

### 2.1 开启软件内联机桥接

1. **图形界面一键开启（推荐）**：打开 LCQCAD 后，点击标题栏右上角的 **AI 图标**，勾选 **「启用本机 AI 联机桥接（下次启动自动保持，免命令行 --mcp）」**，图标亮起绿点即表示队列已在线就绪。
2. **命令行参数开启**：
   ```bash
   # macOS
   /Applications/LCQCAD.app/Contents/MacOS/MiniCAD --mcp

   # Windows x64（PowerShell / CMD）
   "C:\Program Files\亏麻了CAD\MiniCAD.exe" --mcp
   ```
3. **会话自动发现**：桥接开启后会在本机应用数据目录的 `automation/<session_id>/` 下写入当前存活会话元数据 `session.json` 与请求/响应/截图队列目录（可通过环境变量 `MINICAD_AUTOMATION_DIR` 覆盖）：
   - macOS：`~/Library/Application Support/MiniCAD/automation/<session_id>/`
   - Windows：`%LOCALAPPDATA%\MiniCAD\automation\<session_id>\`

### 2.2 MCP 客户端标准配置模板

在支持 MCP 的客户端（Claude Desktop / Cursor / Antigravity / Codex 等）配置文件中加入 `mcpServers` 项（将 `<path-to>` 替换为您本地 MCP 桥接脚本的实际路径）：

```json
{
  "mcpServers": {
    "kuima-cad": {
      "command": "python3",
      "args": [
        "<path-to>/minicad_mcp_server.py"
      ]
    }
  }
}
```

> 也可以直接在软件内 **AI 联机对话框 → 点击「复制 MCP 配置 JSON」** 获取模板后填入本地脚本路径。

### 2.3 开放的 16 项核心 RPC 接口清单

底层协议定义在 `apps/Common/src/GUI/CadReviewBridge.cpp`，所有接口均遵循统一 JSON 请求/响应结构：

#### A. 上下文、图元查询与画布联动（6 项）
| 方法名 | 功能说明 | 关键参数 / 返回特征 |
| :--- | :--- | :--- |
| `get_context` | 获取当前活动图纸、布局列表、图层表、视口范围与 `revision` 版本戳 | 返回 `document_id`、`revision`、`paper_space`、`physical_units_status` |
| `get_selection` | 读取当前用户在画布中手动选中的图元集合 | 返回图元类型、句柄、图层、文字内容与包围盒 |
| `query_entities` | 按图层、图元类型、文字关键词、空间包围盒 `bbox` 分页检索图元 | 支持 `layer_contains`、`text_contains`、`bbox`、`offset/limit`；自动带尺寸篡改审计字段 |
| `highlight_entities` | 在画布中持久高亮指定 `entity_ids` 供人工核对 | 仅作用于审图覆盖层，不改动原图 |
| `clear_highlights` | 清除审图高亮层 | — |
| `focus_bounds` | 将主视口平滑缩放定位到指定 `[minX, minY, maxX, maxY]` 区域 | 适合 AI 发现问题后一键带人眼定位 |

#### B. 区域切片、图框识别与图纸变更对比（3 项）
| 方法名 | 功能说明 | 关键参数 / 返回特征 |
| :--- | :--- | :--- |
| `list_sheets_and_details` | 自动识别当前图纸中的图框（Sheets）与节点详图/大样（Details）区域 | 返回各区域的编号、标题与世界坐标 `bbox` |
| `render_region` | 按图框、详图、文字关键词、象限/网格或自定义 `bbox` 高清离屏渲染 PNG/PDF | 支持 `theme`（`light_color` / `paper` / `dark`）、`max_px`、`highlight` 红框标示 |
| `compare_drawings` | 对旧版与新版 DWG/DXF 执行几何与文字差异对比 | 支持公共基准两点对齐、按图层过滤、输出新增/删除/修改明细 |

#### C. 独立算量 `.mcnotes` 读写与汇总（6 项）
| 方法名 | 功能说明 | 安全护栏 |
| :--- | :--- | :--- |
| `get_measurements` | 读取当前图纸全部已保存测量与批注记录 | 只读 |
| `quantity_get_context` | 读取当前算量比例、单位口径（`m / mm / ㎡`）与文档绑定状态 | 明确区分图面单位与物理单位校准状态 |
| `quantity_list_categories` | 列出全部算量分类（名称、颜色、显隐状态） | 只读 |
| `quantity_query_records` | 按分类、类型、布局分页检索 `.mcnotes` 算量记录 | 只读 |
| `quantity_summarize` | 按分类或类型汇总长度、周长、平面面积、侧面积与点位数 | 只读 |
| `quantity_create_records` | 将 AI 试算结果（点位计数、长度、多边形面积、审图云线等）写入独立 `.mcnotes` 层 | **强制只写 `.mcnotes` 旁路文件，默认打标 `TRIAL` 待复核，支持软件内撤销与人工删改，绝不修改原 DWG** |

#### D. BIM 建模语义包导出（1 项）
| 方法名 | 功能说明 |
| :--- | :--- |
| `export_modeling_bundle` | 导出原生二维图元 JSON（`.primitives.json`）+ 天正参数化语义边车（`.bim_hints.json`），可选同步导出 AutoCAD 2018 建模 DXF |

---

## 三、BIM 建模预留接口与无头 CLI 规范

为便于下游 BIM 建模引擎（Blender + Bonsai IFC4、Revit pyRevit/API 或自研翻模脚本）**免去转中间 DXF 的精度与语义损失**，LCQCAD 预留了三套标准化无头命令行接口与 JSON 契约。

### 3.1 纯内存直读 DWG / DXF（零落盘临时文件）

```bash
# macOS
/Applications/LCQCAD.app/Contents/MacOS/MiniCAD \
  --dump-dwg --out-json - \
  "/path/to/drawing.dwg"

# Windows x64（PowerShell）
& "C:\Program Files\亏麻了CAD\MiniCAD.exe" `
  --dump-dwg --out-json - `
  "D:\drawings\plan_1F.dwg"
```

- `--out-json -` 直接输出到 `stdout`，全程不落地任何中间 `.dxf` 或临时文件；
- 完整输出：模型空间与全部图纸空间 `layouts`、每个布局下的 `viewports`（含视口边界、`VPLAYER` 冻结图层、比例与旋转角）、展开嵌套块后的图元几何、文字/块属性、以及尺寸重写篡改警告。

### 3.2 一键导出 BIM 建模语义包（`--headless-bundle`）

```bash
# 默认导出原生图元 JSON + 天正 BIM 语义边车（不生成多余 DXF）
/Applications/LCQCAD.app/Contents/MacOS/MiniCAD \
  --headless-bundle --out-dir "./bim_extract" \
  "/path/to/plan_1F.dwg" "/path/to/plan_2F.dwg"

# 若下游工具需要传统 AutoCAD 2018 DXF，可追加 --with-dxf
/Applications/LCQCAD.app/Contents/MacOS/MiniCAD \
  --headless-bundle --out-dir "./bim_extract" --with-dxf \
  "/path/to/plan_1F.dwg"
```

可选控制开关：
- `--with-dxf`：同步生成展开天正对象后的标准 AutoCAD 2018 建模 DXF；
- `--no-bim-hints` / `--no-primitives`：按需只导出其中一种 JSON；
- `--no-overwrite`：存在同名输出文件时跳过覆盖；
- `--max-depth N`：限制嵌套图块最大展开深度（默认 `8`）。

### 3.3 天正语义边车契约（`minicad-bim-hints-1`）

由 `src/Import/CadBimHints.cpp` 生成，输出文件为 `<图纸名>.bim_hints.json`，面向 BIM 参数化重建预留以下结构化字段：

```json
{
  "schema": "minicad-bim-hints-1",
  "source_path": "<drawing.dwg>",
  "units_per_meter": 1000,
  "tch_object_count": 420,
  "counts": {
    "walls": 128,
    "openings": 54,
    "columns": 36,
    "axis_groups": 24,
    "elevations": 18,
    "tampered_dimensions": 0
  },
  "walls": [],
  "openings": [],
  "columns": [],
  "axis_labels": [],
  "elevations": [],
  "tampered_dimensions": []
}
```

各语义数组设计用途：
- **`walls`**：天正墙体中心线起终点/弧段、左右墙厚偏移、材质与图层语义，直接驱动 `IfcWall` / Revit 墙体生成；
- **`openings`**：门窗洞口插入坐标、宽/高/台高与门窗编号，用于自动在宿主墙体上开洞并实例化门窗族；
- **`columns`**：结构柱/建筑柱定位与截面轮廓；
- **`axis_labels`**：轴网轴号（来自天正轴号与 `AXIS` 属性块），用于多楼层平立面自动对齐原点与标高；
- **`elevations`**：标高符号与 `±` 标高文字坐标，用于建立楼层标高体系；
- **`tampered_dimensions`**：自动比对标注文字与真实几何距离，凡发现人为改数（假尺寸）即输出 `override_text`、`measured_value`、`delta` 与 `tampered_warning: true`，防止按错误标注建出错位模型。

### 3.4 图框识别与精准视觉切片（`--list-regions` / `--render-region`）

适用于多模态 AI 审图或 BIM 节点大样（如外墙挑檐、女儿墙、梁柱节点）的自动定位与高清出图复核：

```bash
# 1. 列出图纸中的全部图框与大样区域
/Applications/LCQCAD.app/Contents/MacOS/MiniCAD \
  --list-regions --out-json - "/path/to/detail.dwg"

# 2. 按图框/大样名、文字关键词或坐标框输出高分辨率 PNG（可选同步导出矢量 PDF）
/Applications/LCQCAD.app/Contents/MacOS/MiniCAD \
  --render-region --out-png "./detail_crop.png" \
  --text-query "节点大样" --theme light_color --max-px 2200 \
  "/path/to/detail.dwg"
```

---

## 四、平台支持范围与安全口径说明

| 能力 | macOS Apple Silicon (Metal) | Windows x64 (D3D11 / D3D12) |
| :--- | :---: | :---: |
| 图形界面「批量转建模 DXF」 | ✅ 完整支持 | ✅ 完整支持 |
| 独立 `.mcnotes` 算量层与原图只读保护 | ✅ 完整支持 | ✅ 完整支持 |
| GUI 联机桥接（`--mcp` / 右上角 AI 开关 / `capture_view`） | ✅ 完整支持（16 项接口） | ✅ 完整支持（16 项接口，与 macOS 1:1 协议对齐） |
| 无头 CLI（`--dump-dwg` / `--headless-bundle` / `--list-regions` / `--render-region`） | ✅ 完整支持 | ✅ 完整支持（零弹窗 UTF-8 管道流直出） |

**工程合规提醒**：
1. AI / MCP 接口在未经过用户显式比例校准前，统一返回 `coordinate_units: "drawing_units"` 与 `physical_units_status: "PENDING_CONFIRMATION"`，严禁将未确认单位的图面原始数值直接当作结算工程量；
2. 重要工程造价与 BIM 交付成果请结合原图单位、设计总说明与专业复核流程交叉校验。
