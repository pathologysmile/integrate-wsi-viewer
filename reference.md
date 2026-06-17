# wsi-viewer 集成参考手册

本文档是 `integrate-wsi-viewer` 技能的补充参考，包含完整的 API 端点表、配置字段说明和详细代码示例。

## 1. wsi-viewer API 端点完整列表

wsi-viewer 运行在 `http://localhost:8010`，所有端点均为 GET 请求。

### 目录与导航

| 端点 | 参数 | 返回 | 说明 |
|------|------|------|------|
| `GET /api/tree` | 无 | `Node[]` | 返回配置的根目录列表，每个节点含 `path`、`label`、`is_dir: true`、`has_children`、`children: null`。**不含文件列表** |
| `GET /api/dir` | `path: str` | `FileItem[]` | 返回指定目录下所有切片文件，每个含 `id`（即 slide_id）、`name`、`path`、`size`、`mtime` |
| `GET /api/expand` | `path: str` | `Node[]` | 展开目录一层（浅扫描），用于嵌套目录浏览 |

**Node 结构：**
```json
{
  "path": "D:/wsi-viewer/data",
  "name": "data",
  "label": "My Slides",
  "is_dir": true,
  "has_children": true,
  "children": null
}
```

**FileItem 结构：**
```json
{
  "id": "a1b2c3d4e5f67890",
  "name": "slide-001.svs",
  "path": "D:/wsi-viewer/data/slide-001.svs",
  "size": 524288000,
  "mtime": 1718500000.0
}
```

### 切片内容

| 端点 | 参数 | 返回 | 说明 |
|------|------|------|------|
| `GET /api/meta/{slide_id}` | slide_id (path) | `SlideMeta` | 切片元数据 |
| `GET /api/thumb/{slide_id}` | slide_id (path) | JPEG binary | 缩略图（512px max，支持 ETag 304） |
| `GET /api/associated/{slide_id}` | slide_id (path) | `string[]` | 关联图像名称列表（label, macro, thumbnail） |
| `GET /api/associated/{slide_id}/{name}` | slide_id, name (path) | JPEG binary | 指定关联图像 |

**SlideMeta 结构：**
```json
{
  "width": 100000,
  "height": 80000,
  "mpp_x": 0.2525,
  "mpp_y": 0.2525,
  "vendor": "aperio",
  "objective_power": 40.0,
  "format": "aperio",
  "file_size": 524288000,
  "level_count": 4
}
```

### Deep Zoom (DZI) 瓦片

| 端点 | 参数 | 返回 | 说明 |
|------|------|------|------|
| `GET /dzi/{slide_id}.dzi` | slide_id (path) | XML | DZI 描述文件，告诉 OSD 金字塔结构 |
| `GET /dzi/{slide_id}_files/{level}/{x}_{y}.jpeg` | slide_id, level, x, y | JPEG binary | 单个瓦片（256x256px） |

OSD 在加载时先请求 `.dzi` 获取金字塔参数，然后按需请求各层级瓦片。

### 系统

| 端点 | 返回 | 说明 |
|------|------|------|
| `GET /health` | JSON | 健康检查，含 NFS 挂载状态和 Redis 状态 |
| `GET /logo` | SVG/PNG | 品牌 logo |

## 2. config.yml 完整字段说明

```yaml
# 切片根目录列表
roots:
  - path: "D:/wsi-viewer/data"     # 必须，绝对路径，正斜杠
    label: "My Slides"              # 可选，前端显示名

# 文件过滤
excludes:                           # 排除的目录名
  - __pycache__
  - tmp
  - .git
  - "*.zip"

extensions:                         # 允许的文件扩展名
  - .svs
  - .tif
  - .tiff
  - .ndpi
  - .scn
  - .mrxs
  - .bif
  - .czi
  - .dcm
  - .vms
  - .vmu
  - .svslide
  - .nii
  - .nii.gz

# 缓存配置
cache:
  enabled: false                    # 是否启用 Redis 缓存
  url: "redis://localhost:6379/0"   # Redis 连接 URL
  ttl_tree: 300                     # 目录树缓存 TTL（秒）
  ttl_meta: 3600                    # 元数据缓存 TTL
  ttl_thumb: 86400                  # 缩略图缓存 TTL

# 缩略图配置
thumbs:
  max_size: 512                     # 缩略图最大边长（px）
  prefer_associated: true           # 优先使用切片内嵌缩略图

# CORS
cors: ["*"]                         # 允许的跨域来源
```

## 3. 后端代理完整代码示例

以下是一个功能完整的 `wsi.py` 路由模块示例：

```python
"""WSI 切片服务代理 + 扩展功能路由"""
import httpx
from fastapi import APIRouter, HTTPException
from fastapi.responses import Response
from app.core.config import settings

router = APIRouter(prefix="/api/wsi", tags=["wsi"])
VIEWER = settings.WSI_VIEWER_URL

# ── 切片列表 ──────────────────────────────────────────────
@router.get("/slides")
async def list_slides():
    async with httpx.AsyncClient(timeout=30) as client:
        tree_resp = await client.get(f"{VIEWER}/api/tree")
        tree_resp.raise_for_status()
        tree = tree_resp.json()

        slides = []
        for root in tree:
            dir_resp = await client.get(
                f"{VIEWER}/api/dir", params={"path": root["path"]}
            )
            dir_resp.raise_for_status()
            for f in dir_resp.json():
                f["root_label"] = root.get("label", "")
                slides.append(f)

    return {"code": 0, "data": slides}

# ── 元数据 ────────────────────────────────────────────────
@router.get("/meta/{slide_id}")
async def slide_meta(slide_id: str):
    async with httpx.AsyncClient(timeout=10) as client:
        resp = await client.get(f"{VIEWER}/api/meta/{slide_id}")
        if resp.status_code == 404:
            raise HTTPException(404, "Slide not found")
        return {"code": 0, "data": resp.json()}

# ── 缩略图 ────────────────────────────────────────────────
@router.get("/thumb/{slide_id}")
async def slide_thumb(slide_id: str):
    async with httpx.AsyncClient(timeout=15) as client:
        resp = await client.get(f"{VIEWER}/api/thumb/{slide_id}")
        if resp.status_code == 404:
            raise HTTPException(404, "Thumbnail not found")
        return Response(content=resp.content, media_type="image/jpeg")

# ── DZI 描述文件 ─────────────────────────────────────────
@router.get("/dzi/{slide_id}.dzi")
async def dzi_descriptor(slide_id: str):
    async with httpx.AsyncClient(timeout=10) as client:
        resp = await client.get(f"{VIEWER}/dzi/{slide_id}.dzi")
        if resp.status_code == 404:
            raise HTTPException(404, "DZI not found")
        return Response(content=resp.content, media_type="application/xml")
```

注意：DZI 瓦片文件（`/dzi/{slide_id}_files/{level}/{x}_{y}.jpeg`）通常通过 Vite 代理直通 wsi-viewer，无需在后端逐个代理。

## 4. 前端 API 客户端示例

```typescript
// frontend/src/api/wsi.ts
import api from "./client";

export interface SlideMeta {
  width: number;
  height: number;
  mpp_x: number;
  mpp_y: number;
  vendor: string;
  objective_power: number;
  format: string;
  file_size: number;
  level_count: number;
}

export interface SlideFile {
  id: string;           // 16 位 hex，即 slide_id
  name: string;
  path: string;
  size: number;
  mtime: number;
  root_label: string;
}

export interface Annotation {
  id: number;
  slide_id: string;
  type: "rectangle" | "polygon" | "circle" | "arrow" | "text";
  label: string;
  color: string;
  coordinates: number[][];
  note: string;
  is_teacher_mark: boolean;
  created_at: string;
}

export interface SlideQuestion {
  id: number;
  slide_id: string;
  question: string;
  region_x?: number;
  region_y?: number;
  region_w?: number;
  region_h?: number;
  question_type: "open" | "choice" | "label";
  options?: string[];
  answer: string;
  explanation: string;
  difficulty: number;
}

// API 函数
export const getSlides = () =>
  api.get<{ data: SlideFile[] }>("/api/wsi/slides").then(r => r.data.data);

export const getSlideMeta = (id: string) =>
  api.get<{ data: SlideMeta }>(`/api/wsi/meta/${id}`).then(r => r.data.data);

export const getAnnotations = (slideId: string) =>
  api.get<{ data: Annotation[] }>("/api/wsi/annotations", { params: { slide_id: slideId } })
    .then(r => r.data.data);

export const createAnnotation = (data: Partial<Annotation>) =>
  api.post("/api/wsi/annotations", data);

export const startSlideExam = () =>
  api.post("/api/wsi/exam/start").then(r => r.data.data);

export const submitExamAnswer = (sessionId: string, questionId: number, answer: string) =>
  api.post("/api/wsi/exam/submit", { session_id: sessionId, question_id: questionId, answer });
```

## 5. OpenSeadragon 高级配置

### 带标注叠加的 Viewer 初始化

```tsx
import OpenSeadragon from "openseadragon";

const viewer = OpenSeadragon({
  id: "osd-viewer",
  tileSources: `/dzi/${slideId}.dzi`,
  // 导航器（小地图）
  showNavigator: true,
  navigatorPosition: "BOTTOM_RIGHT",
  navigatorSizeRatio: 0.15,
  // 隐藏默认控件
  showZoomControl: false,
  showHomeControl: false,
  showFullPageControl: false,
  showRotationControl: false,
  // 缩放约束
  visibilityRatio: 1,
  minZoomLevel: 0.001,
  maxZoomLevel: 40,
  // 性能
  background: "#ffffff",
  maxImageCacheCount: 100,
  imageLoaderLimit: 4,
  // 动画
  animationTime: 0.5,
  springStiffness: 15,
});

// 缩放控件（自定义工具栏）
const zoomIn = () => viewer.viewport.zoomBy(1.5);
const zoomOut = () => viewer.viewport.zoomBy(0.67);
const resetView = () => viewer.viewport.goHome();
const fitWidth = () => {
  const bounds = viewer.viewport.getBounds();
  bounds.x = 0;
  bounds.width = 1;
  viewer.viewport.fitBoundsWithConstraints(bounds);
};

// 标尺（需要 MPP 元数据）
const attachRuler = (viewer: OpenSeadragon.Viewer, mpp: number) => {
  // 在 viewport 的 update-viewport 事件中绘制 Canvas 标尺
  // mpp 单位：微米/像素
  viewer.addHandler("update-viewport", () => {
    const zoom = viewer.viewport.getZoom(true);
    const imageZoom = mpp / (viewer.viewport.viewportToImageCoordinates(
      new OpenSeadragon.Point(1, 0)
    ).x - viewer.viewport.viewportToImageCoordinates(
      new OpenSeadragon.Point(0, 0)
    ).x);
    // 根据 imageZoom 计算标尺长度（如 100um, 500um, 1mm）
  });
};
```

### 清理

```tsx
// 组件卸载时务必销毁 viewer
return () => {
  viewer.destroy();
};
```

## 6. Vite 代理完整配置

```typescript
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    proxy: {
      // 目标项目后端 API
      "/api": {
        target: "http://localhost:8000",
        changeOrigin: true,
      },
      // DZI 瓦片直通 wsi-viewer（避免后端逐瓦片代理的性能开销）
      "/dzi": {
        target: "http://localhost:8010",
        changeOrigin: true,
      },
      // OSD 静态库文件（如果不用 npm 安装的版本）
      "/static/js/openseadragon.min.js": {
        target: "http://localhost:8010",
        changeOrigin: true,
      },
      // WebSocket（如有聊天功能）
      "/ws": {
        target: "ws://localhost:8000",
        ws: true,
      },
    },
  },
});
```

## 7. 标注系统 SQLite 建表语句

```sql
CREATE TABLE IF NOT EXISTS annotations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    slide_id TEXT NOT NULL,
    type TEXT NOT NULL CHECK(type IN ('rectangle','polygon','circle','arrow','text')),
    label TEXT DEFAULT '',
    color TEXT DEFAULT '#ff0000',
    coordinates TEXT NOT NULL,  -- JSON: [[x1,y1],[x2,y2],...]
    note TEXT DEFAULT '',
    is_teacher_mark INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_annotations_slide ON annotations(slide_id);
```

## 8. 读片练习 SQLite 建表语句

```sql
CREATE TABLE IF NOT EXISTS slide_questions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    slide_id TEXT NOT NULL,
    question TEXT NOT NULL,
    region_x REAL,
    region_y REAL,
    region_w REAL,
    region_h REAL,
    question_type TEXT NOT NULL CHECK(question_type IN ('open','choice','label')),
    options TEXT,          -- JSON array for choice type
    answer TEXT NOT NULL,
    explanation TEXT DEFAULT '',
    difficulty INTEGER DEFAULT 1
);

CREATE INDEX idx_questions_slide ON slide_questions(slide_id);
```

## 9. Ollama 异步调用模式

```python
import asyncio
import ollama

async def analyze_slide_region(slide_path: str, region_coords: dict) -> str:
    """分析切片区域的 AI 视觉分析（必须异步包装）"""
    # 1. 用 OpenSlide 提取区域图像
    import openslide
    slide = openslide.OpenSlide(slide_path)
    region = slide.read_region(
        (region_coords["x"], region_coords["y"]),
        0,
        (region_coords["w"], region_coords["h"])
    )
    # 2. 转为 base64
    import base64, io
    buf = io.BytesIO()
    region.save(buf, format="JPEG")
    img_b64 = base64.b64encode(buf.getvalue()).decode()

    # 3. 关键：用 asyncio.to_thread 包装同步调用
    result = await asyncio.to_thread(
        ollama.chat,
        model="llava",
        messages=[{
            "role": "user",
            "content": "请分析这张病理切片的组织学特征",
            "images": [img_b64],
        }]
    )
    return result["message"]["content"]
```
