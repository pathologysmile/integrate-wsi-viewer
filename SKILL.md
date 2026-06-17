---
name: integrate-wsi-viewer
description: 将 D:\wsi-viewer 作为独立切片微服务集成到 FastAPI+React 项目中。覆盖配置 config.yml 数据目录、httpx 代理 DZI 瓦片/缩略图/元数据 API、前端 OpenSeadragon 组件集成、标注与读片练习扩展。当用户需要给现有 Web 系统添加 WSI 数字病理读片功能、集成 OpenSeadragon 切片浏览器、或对接 wsi-viewer 服务时使用此技能。
version: 1.0.0
---

# 将 wsi-viewer 集成到 Web 项目

将 `D:\wsi-viewer`（FastAPI + OpenSlide + OpenSeadragon 的成熟切片服务）作为独立微服务，通过 httpx 代理集成到其他 FastAPI+React 项目中，实现 WSI 数字病理读片功能。

## 前置条件

在开始集成前，确认以下条件：

1. `D:\wsi-viewer` 项目已存在且可正常运行（`uv run uvicorn app.main:app --port 8010`）
2. 目标项目技术栈为 FastAPI（后端）+ React/TypeScript（前端）+ Vite（构建）
3. 目标项目后端有 `app/api/` 目录用于放置路由模块
4. 目标项目有 `app/core/config.py` 或类似的配置文件
5. wsi-viewer 支持的切片格式：`.svs`, `.tif`, `.ndpi`, `.scn`, `.mrxs`, `.bif`, `.czi` 等（由 OpenSlide 驱动）

## 阶段 1：配置 wsi-viewer 数据目录

修改 `D:\wsi-viewer\config.yml`，在 `roots` 列表中添加目标项目的切片数据目录：

```yaml
roots:
  - path: "D:/wsi-viewer/data"
    label: "My Slides"
  # 新增：目标项目的切片目录
  - path: "D:/<目标项目>/data/slides"
    label: "Project Slides"
```

注意事项：
- 路径使用正斜杠 `/`，Windows 下不要用反斜杠
- `label` 会在前端目录树中显示
- 确保目标目录下有 `.svs` 等格式的切片文件
- 重启 wsi-viewer 服务后配置生效

## 阶段 2：后端 httpx 代理层

### 2.1 添加配置项

在目标项目的配置文件中添加：

```python
# app/core/config.py
WSI_VIEWER_URL: str = "http://localhost:8010"  # wsi-viewer 服务地址
SLIDES_DIR: str = "data/slides"                 # 切片存储目录（相对项目根）
```

### 2.2 创建 WSI 路由模块

创建 `app/api/wsi.py`，核心结构：

```python
import httpx
from fastapi import APIRouter, Query
from app.core.config import settings

router = APIRouter(prefix="/api/wsi", tags=["wsi"])
VIEWER = settings.WSI_VIEWER_URL

@router.get("/slides")
async def list_slides():
    """获取切片列表：先拿 tree 的 roots，再对每个 root 调 dir 获取文件列表"""
    async with httpx.AsyncClient() as client:
        tree = (await client.get(f"{VIEWER}/api/tree")).json()
        slides = []
        for root in tree:
            root_path = root["path"]
            files = (await client.get(f"{VIEWER}/api/dir", params={"path": root_path})).json()
            for f in files:
                f["root_label"] = root.get("label", "")
            slides.extend(files)
        return {"code": 0, "data": slides}

@router.get("/meta/{slide_id}")
async def slide_meta(slide_id: str):
    """获取切片元数据（宽、高、MPP、物镜倍率等）"""
    async with httpx.AsyncClient() as client:
        resp = await client.get(f"{VIEWER}/api/meta/{slide_id}")
        return {"code": 0, "data": resp.json()}

@router.get("/thumb/{slide_id}")
async def slide_thumb(slide_id: str):
    """代理缩略图（JPEG，512px max）"""
    async with httpx.AsyncClient() as client:
        resp = await client.get(f"{VIEWER}/api/thumb/{slide_id}")
        from fastapi.responses import Response
        return Response(content=resp.content, media_type="image/jpeg")

@router.get("/dzi/{slide_id}.dzi")
async def dzi_descriptor(slide_id: str):
    """代理 DZI XML 描述文件"""
    async with httpx.AsyncClient() as client:
        resp = await client.get(f"{VIEWER}/dzi/{slide_id}.dzi")
        from fastapi.responses import Response
        return Response(content=resp.content, media_type="application/xml")
```

### 2.3 注册路由

在 `app/main.py` 中：

```python
from app.api.wsi import router as wsi_router
app.include_router(wsi_router)
```

**关键陷阱 — `/api/tree` vs `/api/dir`：**
wsi-viewer 的 `/api/tree` 只返回目录骨架（roots，`children: null`），不包含文件列表。必须对每个 root 再调用 `/api/dir?path=...` 才能获取实际文件。初始集成时最常犯的错误就是试图从 tree 直接拿文件。

**关键陷阱 — `id` 即 `slide_id`：**
`/api/dir` 返回的文件对象中，`id` 字段（16 位十六进制字符串）就是后续所有 API 调用使用的 `slide_id`，不存在单独的 `slide_id` 字段。

## 阶段 3：前端 OpenSeadragon 集成

### 3.1 安装依赖

```bash
cd frontend
npm install openseadragon
```

### 3.2 配置 Vite 代理

在 `vite.config.ts` 中添加代理规则，将 DZI 瓦片请求和 OSD 静态资源转发到 wsi-viewer：

```typescript
// vite.config.ts
export default defineConfig({
  server: {
    proxy: {
      '/api': 'http://localhost:8000',  // 后端 API
      '/dzi': 'http://localhost:8010',  // DZI 瓦片直通 wsi-viewer
      '/static/js/openseadragon.min.js': 'http://localhost:8010',  // OSD 库
    }
  }
})
```

### 3.3 创建切片列表页

创建 `frontend/src/pages/student/SlideListPage.tsx`：

```tsx
import { useEffect, useState } from "react";
import { useNavigate } from "react-router-dom";
import api from "../../api/client";

interface Slide { id: string; name: string; root_label: string; }

export default function SlideListPage() {
  const [slides, setSlides] = useState<Slide[]>([]);
  const navigate = useNavigate();

  useEffect(() => {
    api.get("/api/wsi/slides").then(res => setSlides(res.data.data));
  }, []);

  return (
    <div className="slide-grid">
      {slides.map(s => (
        <div key={s.id} onClick={() => navigate(`/student/slides/${s.id}`)}>
          <img src={`/api/wsi/thumb/${s.id}`} alt={s.name} />
          <p>{s.name}</p>
        </div>
      ))}
    </div>
  );
}
```

### 3.4 创建切片查看器页

创建 `frontend/src/pages/student/SlideViewerPage.tsx`，核心 OSD 初始化：

```tsx
import { useEffect, useRef } from "react";
import { useParams } from "react-router-dom";
import OpenSeadragon from "openseadragon";

export default function SlideViewerPage() {
  const { id } = useParams<{ id: string }>();
  const viewerRef = useRef<OpenSeadragon.Viewer | null>(null);

  useEffect(() => {
    if (!id) return;
    viewerRef.current = OpenSeadragon({
      id: "osd-viewer",
      tileSources: `/dzi/${id}.dzi`,
      showNavigator: true,
      navigatorPosition: "BOTTOM_RIGHT",
      navigatorSizeRatio: 0.15,
      showZoomControl: false,
      showHomeControl: false,
      showFullPageControl: false,
      visibilityRatio: 1,
      minZoomLevel: 0.001,
      maxZoomLevel: 40,
      background: "#ffffff",
      maxImageCacheCount: 100,
      imageLoaderLimit: 4,
    });
    return () => { viewerRef.current?.destroy(); };
  }, [id]);

  return <div id="osd-viewer" style={{ width: "100%", height: "80vh" }} />;
}
```

### 3.5 注册路由

在 `App.tsx` 中添加：

```tsx
<Route path="/student/slides" element={<SlideListPage />} />
<Route path="/student/slides/:id" element={<SlideViewerPage />} />
```

## 阶段 4：功能扩展（可选）

根据项目需求，按需添加以下功能模块：

### 4.1 标注系统

在目标项目后端创建 SQLite 存储（`annotations` 表）：

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER PK | 自增主键 |
| slide_id | TEXT | 切片 ID |
| type | TEXT | rectangle / polygon / circle / arrow / text |
| label | TEXT | 标注标签 |
| color | TEXT | 颜色（hex） |
| coordinates | JSON | 原始像素坐标 |
| note | TEXT | 备注 |
| is_teacher_mark | INTEGER | 教师标记 |
| created_at | TIMESTAMP | 创建时间 |

提供完整 CRUD API（`GET/POST/PUT/DELETE /api/wsi/annotations`）。
前端在 OSD viewer 上叠加 SVG 层实现绘制交互。

### 4.2 读片练习模块

创建 `slide_questions` 表，将练习题绑定到具体切片：

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER PK | 自增主键 |
| slide_id | TEXT | 关联切片 |
| question | TEXT | 题目文本 |
| region_x/y/w/h | REAL | 切片上的关注区域（可选） |
| question_type | TEXT | open / choice / label |
| options | JSON | 选择题选项 |
| answer | TEXT | 标准答案 |
| explanation | TEXT | 解析 |
| difficulty | INTEGER | 难度等级 |

API 流程：`POST /api/wsi/exam/start`（随机抽题）→ `POST /api/wsi/exam/submit`（AI 评估答案）→ `POST /api/wsi/exam/finish`（成绩汇总）。

### 4.3 AI 视觉分析

使用 Ollama 视觉模型（如 llava）分析切片区域：

```python
# 重要：必须用 asyncio.to_thread 包装同步的 ollama 调用，避免阻塞事件循环
result = await asyncio.to_thread(ollama.chat, model="llava", messages=[...])
```

API：`POST /api/wsi/analyze`，接收 slide_id + 区域坐标，提取图像区域后发送给视觉模型。

## 阶段 5：双服务启动与验证

### 启动顺序

```bash
# 1. 先启动 wsi-viewer（端口 8010）
cd D:\wsi-viewer
uv run uvicorn app.main:app --port 8010

# 2. 启动目标项目后端（端口 8000）
cd D:\<项目>\backend
python -m uvicorn app.main:app --port 8000

# 3. 启动目标项目前端（端口 5173）
cd D:\<项目>\frontend
npx vite
```

### 验证清单

1. 访问前端切片列表页，确认缩略图正常加载
2. 点击切片进入查看器，确认深度缩放流畅、瓦片加载无 404
3. 检查浏览器 Network 面板：`/api/wsi/slides` 返回文件列表（非空数组）
4. 检查 `/dzi/<id>.dzi` 请求返回 XML（非 HTML 错误页）
5. 如实现了标注，确认 SVG 叠加层随 OSD 缩放同步

## 常见陷阱

1. **`/api/tree` 不返回文件** — 必须配合 `/api/dir` 使用，详见阶段 2 的说明
2. **前端 `slide_id` 为 undefined** — 检查是否误用 `s.slide_id`，应为 `s.id`
3. **APIResponse 解包** — 如果后端用 `{code, data, message}` 包装，前端需 `res.data.data` 取数据
4. **Ollama 阻塞事件循环** — 所有 `ollama.chat()` 调用必须用 `await asyncio.to_thread()` 包装
5. **SQLite 目录不存在** — 初始化 DB 前确保 `os.makedirs(os.path.dirname(db_path), exist_ok=True)`
6. **Windows GBK 编码** — print 语句避免中文 emoji，用 ASCII 消息
7. **修改后端代码后需重启** — 运行中的 uvicorn 进程不会自动加载新代码
8. **Windows 路径转义** — 配置文件中用正斜杠，bash 命令中用引号包裹路径

## 参考文件

- 完整 API 端点表、config.yml 字段说明、详细代码示例见 [reference.md](reference.md)
