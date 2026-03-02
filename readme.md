# 区域海洋数字孪生平台

基于 **CesiumJS 球面地球** + **FastAPI** 的科研级 Web 3D 海洋可视化平台。

---

## 快速启动（给新接手的同学）

### 环境要求

| 工具 | 版本 | 安装方式 |
|------|------|----------|
| Python | 3.8 ~ 3.11 | [python.org](https://www.python.org/downloads/) |
| Node.js | 18+ | [nodejs.org](https://nodejs.org/) |
| npm | 9+ | 随 Node.js 一起安装 |

### 第一步：克隆项目

```bash
git clone <仓库地址>
cd digital_ocean_demo
```

### 第二步：启动后端

```bash
cd backend

# 创建虚拟环境（只需第一次）
python -m venv venv

# 激活虚拟环境
source venv/bin/activate        # macOS / Linux
# venv\Scripts\activate         # Windows

# 安装依赖（只需第一次）
pip install -r requirements.txt

# 生成模拟数据（只需第一次）
python scripts/generate_mock_data.py

# 启动后端服务
uvicorn app.main:app --reload --port 8000
```

> 看到 `Application startup complete.` 说明后端已就绪

### 第三步：启动前端（新开一个终端窗口）

```bash
cd frontend

# 安装依赖（只需第一次，需要几分钟）
npm install

# 配置 Cesium Ion Token（可选，跳过则用 OSM 底图）
cp .env.example .env
# 用文本编辑器打开 .env，填入你的 token
# 去 https://ion.cesium.com/signup/ 免费注册获取

# 启动前端
npm run dev
```

> 浏览器访问 **http://localhost:5173**

---

## 主要功能

- **球面地球视图**：CesiumJS 渲染，左键旋转、右键平移、滚轮缩放
- **真实地形**：有 Cesium Ion Token → Cesium World Terrain（含水深）+ 卫星底图；无 token → OSM 底图（功能完整）
- **海洋场数据叠加**：温度/盐度色图实时渲染到地球表面
- **时间动画**：多时间步播放
- **点位垂向剖面**：双击地球任意点，查看温度/盐度垂向分布
- **海岸线**：Natural Earth 矢量叠加

---

## 项目结构

```
digital_ocean_demo/
├── backend/
│   ├── app/
│   │   ├── core/config.py        # 配置（含可配置研究区域）
│   │   ├── api/data.py           # API 路由
│   │   ├── services/             # 数据处理核心
│   │   └── main.py               # FastAPI 入口
│   ├── scripts/
│   │   ├── generate_mock_data.py # 生成模拟 ROMS 数据（首次运行必须）
│   │   ├── download_real_data.py # 下载真实水深/海岸线数据（可选）
│   │   └── validate_data.py      # 数据质量校验报告
│   ├── data/                     # 自动生成，不进 git
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── components/
    │   │   └── CesiumViewer.tsx  # 核心 3D 地球组件
    │   ├── services/api.ts       # 后端 API 客户端
    │   └── App.tsx               # 主布局
    ├── .env.example              # Token 配置模板
    └── vite.config.ts
```

---

## API 端点

| 端点 | 说明 |
|------|------|
| `GET /api/datasets` | 数据集列表 |
| `GET /api/data/region` | 当前研究区域范围 |
| `GET /api/data/coastline` | 海岸线 GeoJSON |
| `GET /api/data/field?variable=temp&time_step=0&depth_index=0` | 场数据 JSON |
| `GET /api/data/field-image?variable=temp&time_step=0&depth_index=0` | 场数据 PNG（Cesium 叠加用）|
| `GET /api/data/point?lon=122&lat=27&variable=temp&time_step=0` | 点位垂向剖面 |

---

## 切换研究区域

修改 `backend/.env`（没有就新建）：

```env
REGION_LON_MIN=118
REGION_LON_MAX=126
REGION_LAT_MIN=20
REGION_LAT_MAX=28
```

然后重新运行 `python scripts/generate_mock_data.py`，重启后端。

---

## 常见问题

**Q：页面只有星空，看不到地球？**
A：确认后端正在运行（8000 端口），刷新页面等待几秒让 OSM 底图加载完毕。

**Q：地形没有起伏？**
A：需要有效的 Cesium Ion Token，填写到 `frontend/.env` 后重启前端（`npm run dev`）。

**Q：`npm install` 很慢？**
A：`cesium` 包约 350MB，第一次安装较慢属于正常现象。

**Q：Windows 下激活虚拟环境报错？**
A：用 `venv\Scripts\activate.bat`（CMD）或 `venv\Scripts\Activate.ps1`（PowerShell）。
