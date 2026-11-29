# CC0 中文资产库 · 2500 套 PBR 贴图 + 517 个高精度 3D 模型

> 全部素材来自 [Poly Haven](https://polyhaven.com)、[ambientCG](https://ambientcg.com)、[cgbookcase](https://cgbookcase.com)，均为 **CC0 公共领域**授权：可商用、可修改、可再分发、无需署名。

> 所有名称、目录、文件名、材质文件均为中文，贴图统一 1024×1024 并压缩，每套贴图附带 **引擎无关的通用材质**（glTF / OBJ+MTL / MaterialX / JSON）。

## 总览

| 项目 | 数量 | 体积 |
| --- | --- | --- |
| PBR 贴图材质 | **2500 套** | 3.85 GB |
| 贴图文件 | **11105 张**（1024×1024 JPG） | — |
| 通用材质文件 | **12500 个**（每套 5 种格式） | — |
| 3D 模型 | **517 个**（glTF 2.0 + 1K 贴图） | 2.01 GB |
| 模型总面数 | 约 6240 万面 | — |
| 仓库文件总数 | 约 26,707 个 | — |

## 目录结构

```
├── README.md
├── 索引_贴图.csv          # 2500 套贴图：中英文名、类别、来源、通道文件对照
├── 索引_模型.csv          # 517 个模型：中英文名、类别、面数、体积
├── 贴图/
│   ├── 01_石材/
│   │   └── 岩石墙12/
│   │       ├── 岩石墙12_漫反射_1K.jpg
│   │       ├── 岩石墙12_法线GL_1K.jpg
│   │       ├── 岩石墙12_粗糙度_1K.jpg
│   │       ├── 岩石墙12_环境光遮蔽_1K.jpg
│   │       ├── 岩石墙12_置换_1K.jpg
│   │       ├── 材质.gltf          # 通用材质（含 1m 测试平面，拖进引擎即见效果）
│   │       ├── 材质.mtlx          # MaterialX 标准，Maya/Arnold/Houdini/Katana 通用
│   │       ├── 材质.mtl           # OBJ 材质，3ds Max / C4D / SketchUp 可用
│   │       ├── 平面.obj           # 1m×1m UV 平面，配合 mtl 使用
│   │       └── 材质.json          # 参数与导入说明（自建管线可读）
│   └── …（共 12 类）
└── 3D模型/
    ├── 01_家具/
    │   └── 中世纪躺椅/
    │       ├── model.gltf
    │       ├── *.bin
    │       ├── textures/
    │       └── 缩略图.jpg
    └── …（共 15 类）
```

## 贴图部分

### 来源分布

| 来源 | 套数 | 说明 |
| --- | --- | --- |
| Poly Haven | 873 | 全站贴图全量收录，5 通道齐全 |
| ambientCG | 1290 | 扫描类材质，原生 Color / Normal / Roughness（部分含 AO、置换） |
| cgbookcase | 337 | 扫描材质，补充数量 |

### 类别分布

| 类别 | 套数 | 体积 |
| --- | --- | --- |
| 石材 | 632 | 0.86 GB |
| 砖与砌块 | 309 | 0.55 GB |
| 地面与地形 | 308 | 0.67 GB |
| 木材 | 398 | 0.55 GB |
| 混凝土 | 205 | 0.40 GB |
| 织物与皮革 | 180 | 0.32 GB |
| 陶瓷 | 26 | 0.06 GB |
| 金属 | 211 | 0.18 GB |
| 沥青 | 126 | 0.16 GB |
| 塑料与橡胶 | 43 | 0.04 GB |
| 有机材质 | 46 | 0.05 GB |
| 纸与纸板 | 16 | 0.01 GB |

### 通道说明

| 文件名标记 | 含义 | 用途 |
| --- | --- | --- |
| `_漫反射_` | Base Color / Albedo | 基础色，sRGB |
| `_法线GL_` | Normal (OpenGL) | 凹凸细节，切线空间，绿通道朝上 |
| `_粗糙度_` | Roughness | 线性灰度，控制高光扩散 |
| `_环境光遮蔽_` | Ambient Occlusion | 线性灰度，缝隙阴影 |
| `_置换_` | Displacement / Height | 线性灰度，几何位移或视差 |

> 法线为 **OpenGL 约定**（Blender / Unity / UE / glTF 通用）。DirectX 引擎（如 3ds Max 默认、部分 UE 工作流）勾选“翻转绿通道”即可。

### 通用材质用法

| 引擎 / 软件 | 推荐文件 | 操作 |
| --- | --- | --- |
| Blender | `材质.gltf` | 文件 → 导入 → glTF 2.0，材质与贴图自动接好 |
| Unreal Engine | `材质.gltf` | 直接拖入内容浏览器；法线贴图取消 sRGB |
| Unity | `材质.gltf` | 用 glTFast / UnityGLTF 导入，自动生成 URP/HDRP 材质 |
| three.js / Babylon | `材质.gltf` | `new GLTFLoader().load('材质.gltf', g => scene.add(g.scene))` |
| Maya / Arnold / Houdini | `材质.mtlx` | 导入 MaterialX，standard_surface 已接好各通道 |
| 3ds Max / C4D / SketchUp | `平面.obj` + `材质.mtl` | OBJ 导入，MTL 自动关联；粗糙度/置换手动接入 |
| Substance / Marmoset | 直接用 JPG | 按通道名对应贴图槽 |

每套的 `材质.gltf` 内含一个 **1m×1m 平面**，导入即可看到真实平铺效果，同时它本身就是一个标准 glTF 材质定义，可被任意引擎读取后套用到自己的模型上。

## 3D 模型部分

全部为 Poly Haven 的 **CC0 高精度 PBR 模型**，glTF 2.0 格式（内嵌 1K 贴图），带缩略图，可直接导入 Blender / UE / Unity / three.js。

| 类别 | 数量 | 体积 |
| --- | --- | --- |
| 家具 | 83 | 0.14 GB |
| 灯具 | 32 | 0.08 GB |
| 收纳容器 | 49 | 0.10 GB |
| 工具 | 52 | 0.11 GB |
| 电子电器 | 35 | 0.08 GB |
| 厨房食物 | 35 | 0.06 GB |
| 装饰艺术 | 36 | 0.05 GB |
| 植物自然 | 97 | 1.07 GB |
| 建筑构件 | 14 | 0.08 GB |
| 工业设施 | 23 | 0.08 GB |
| 武器 | 13 | 0.03 GB |
| 服饰随身 | 18 | 0.04 GB |
| 休闲 | 11 | 0.02 GB |
| 载具 | 11 | 0.06 GB |
| 办公文具 | 8 | 0.01 GB |

模型平均面数约 120,704，最高 4,760,490 面。完整清单见 `索引_模型.csv`。

## 使用建议

仓库体积较大，建议用稀疏检出只取需要的部分：

```bash
# 只要石材和木材贴图
git clone --filter=blob:none --sparse https://github.com/zhangjiashu210303/pbr-textures-cn.git
cd pbr-textures-cn
git sparse-checkout set 贴图/01_石材 贴图/04_木材

# 只要模型
git sparse-checkout set 3D模型

# 只要材料与索引，不要贴图（先看清单再决定）
git sparse-checkout set --no-cone "/*.csv" "/*.md"
```

## 授权

所有素材均为 **CC0 1.0 Universal（公共领域）**：
可自由用于个人与商业项目、可修改、可再分发，**无需署名**。

本仓库仅做了以下加工：重命名（中文化）、统一缩放至 1024×1024 并 JPEG 压缩、生成通用材质描述文件。原始版权不保留任何限制。

---

数据源快照：Poly Haven 贴图 873 套（全量）+ ambientCG 1290 套 + cgbookcase 337 套 = 2500 套；Poly Haven 模型 517 个（全量）。
