---
name: colab-notebook
description: 规范 Google Colab notebook 的创建与维护。当用户要创建新的 Colab notebook、修改已有 notebook、或涉及任何 .ipynb 文件的开发工作时使用此技能。即使用户只说"写个 notebook"、"做个 Colab"、"帮我弄个脚本跑在 Colab 上"也应触发。覆盖 cell 结构、环境配置、代码质量、部署访问等全流程规范。
---

# Google Colab Notebook 开发规范

这个技能帮助你创建和维护高质量的 Google Colab notebook。核心理念是：notebook 不仅是代码，更是可交互的文档——别人（包括未来的你）应该能一眼看懂每个 cell 在做什么、为什么这样做。

## Notebook 整体骨架

一个规范的 notebook 按以下顺序组织：

```
1. 标题与说明        (Markdown)
2. 配置参数          (Code - 使用 Colab 表单控件)
3. 环境检测与安装     (Code)
4. 核心逻辑          (Markdown + Code 交替，按功能分段)
5. 运行 / 部署       (Code)
```

每个 Code cell 前面都要有 Markdown cell 解释这段代码的目的。这不是形式主义——Colab 用户经常一个一个 cell 手动执行，如果看不懂某个 cell 要干什么，他们就会犹豫。

## Cell 结构规范

### Markdown Cell

- 用中文书写，简洁明了
- 用 `##` 作为主要章节标题（`#` 留给 notebook 标题）
- 在需要时用提示块帮用户避坑：`> **注意：** 这一步需要 GPU 运行时`

### Code Cell — 表单控件

Colab 的 `#@param` 机制可以把代码变成可交互的表单，让用户不用改代码就能调参数。善用它：

```python
#@title 配置参数
#@markdown 根据需要调整以下参数

WORKSPACE = "/content"  #@param {type:"string"}
USE_GOOGLE_DRIVE = True  #@param {type:"boolean"}
MODEL_NAME = "stable-diffusion"  #@param ["stable-diffusion", "flux", "custom"] {allow-input: true}
BATCH_SIZE = 4  #@param {type:"slider", min:1, max:16, step:1}
```

关键点：
- `#@title` 让 cell 在折叠时显示有意义的标题
- 把相关参数集中在同一个 cell，用 `#@markdown` 分组说明
- 参数名用大写 + 下划线（`WORKSPACE`），方便后续 cell 引用
- 需要的话用 OPTIONS 字典集中管理配置项，让配置和逻辑分离

### Code Cell — 通用规范

- 每个 cell 应该是**幂等的**：重复运行不会出错或产生副作用。比如创建目录用 `os.makedirs(path, exist_ok=True)` 而不是 `os.mkdir(path)`
- cell 之间通过变量传递状态，避免硬编码路径或值
- 长时间运行的操作要有进度提示

## 环境与依赖

### GPU 检测

notebook 开头应检测运行环境，尽早告知用户问题：

```python
import torch
if not torch.cuda.is_available():
    print("警告：未检测到 GPU，部分功能可能无法使用或运行缓慢")
    print("请在 Colab 菜单中选择：运行时 → 更改运行时类型 → GPU")
else:
    print(f"GPU: {torch.cuda.get_device_name(0)}")
    print(f"显存: {torch.cuda.get_device_properties(0).total_memory / 1024**3:.1f} GB")
```

### pip 安装

```python
#@title 安装依赖
!pip install -q transformers>=4.28.1 safetensors>=0.4.2
```

- 用 `-q`（quiet）减少输出噪音
- 锁定最低版本避免兼容性问题
- 需要特定版本时用 `==`：`torch==2.1.0`
- 多个包可以写在同一行，太长则换行用 `\`

### Google Drive 挂载

如果 notebook 需要持久化存储（模型、数据集、输出结果），提供 Google Drive 挂载选项：

```python
if USE_GOOGLE_DRIVE:
    from google.colab import drive
    drive.mount('/content/drive')
    WORKSPACE = "/content/drive/MyDrive/项目名"
    os.makedirs(WORKSPACE, exist_ok=True)
    print(f"工作目录: {WORKSPACE}")
else:
    WORKSPACE = "/content"
    print("使用临时目录，重启后数据将丢失")
```

### 模型 / 大文件下载

下载大文件时注意：
- 提供进度显示（`wget --progress=bar` 或 `tqdm`）
- 下载前检查文件是否已存在，避免重复下载
- 对于 HuggingFace 模型，优先用 `huggingface_hub` 库
- 告诉用户文件大小和预计时间

```python
import os
model_path = f"{WORKSPACE}/models/model.safetensors"
if not os.path.exists(model_path):
    print("正在下载模型（约 3.5 GB，预计 2-5 分钟）...")
    !wget -q --show-progress -O {model_path} "https://example.com/model.safetensors"
    print("下载完成")
else:
    print("模型已存在，跳过下载")
```

## 代码质量

### 错误处理

关键操作用 try/except 包裹，用中文给出有用的错误提示：

```python
try:
    result = model.generate(prompt)
except torch.cuda.OutOfMemoryError:
    print("显存不足，请尝试减小 BATCH_SIZE 或选择更小的模型")
except Exception as e:
    print(f"生成失败: {e}")
```

不需要给每一行都加错误处理——只在真正可能出问题的地方加（网络请求、GPU 操作、文件 I/O）。

### 进度显示

长时间操作让用户知道发生了什么：

```python
from tqdm.notebook import tqdm

for item in tqdm(items, desc="处理中"):
    process(item)
```

### 中文注释

- 代码内注释用中文，解释"为什么"而不是"是什么"
- 不需要逐行注释，只在逻辑不明显的地方加
- Markdown cell 承担"是什么"的解释职责，代码注释补充"为什么"

## 部署与远程访问

当 notebook 运行一个需要通过浏览器访问的服务（比如 Web UI）时，需要设置隧道：

### cloudflared（推荐）

```python
#@title 启动服务并创建隧道
import subprocess
import time

# 安装 cloudflared
!wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -O /usr/local/bin/cloudflared
!chmod +x /usr/local/bin/cloudflared

# 启动服务（以实际端口为准）
PORT = 8188

# 后台启动 cloudflared 隧道
proc = subprocess.Popen(
    ['cloudflared', 'tunnel', '--url', f'http://localhost:{PORT}'],
    stdout=subprocess.PIPE, stderr=subprocess.PIPE
)
time.sleep(5)

# 从 cloudflared 输出中提取 URL
import re
output = proc.stderr.read(4096).decode()
match = re.search(r'https://[\w-]+\.trycloudflare\.com', output)
if match:
    print(f"访问地址: {match.group()}")
else:
    print("隧道创建失败，请检查服务是否正常启动")
```

选择 cloudflared 而不是 ngrok 的原因：无需注册账号、无连接时长限制、速度快。

## Notebook Metadata

创建 notebook 时设置正确的 metadata：

```json
{
  "metadata": {
    "accelerator": "GPU",
    "colab": {
      "provenance": [],
      "gpuType": "T4"
    },
    "kernelspec": {
      "display_name": "Python 3",
      "name": "python3"
    }
  }
}
```

- `accelerator` 设为 `"GPU"`（需要 GPU 时）或 `"TPU"`
- `gpuType` 按需选择：`"T4"`（免费）、`"A100"`、`"V100"` 等

## 维护已有 Notebook 的检查清单

修改已有 notebook 时，检查以下项目：

1. **结构**：是否每个 code cell 前都有 markdown 说明？
2. **幂等性**：所有 cell 是否可以重复运行？
3. **参数化**：硬编码的值是否应该提取为 `#@param`？
4. **错误处理**：网络请求和 GPU 操作是否有 try/except？
5. **进度提示**：耗时操作是否有进度条或状态输出？
6. **路径管理**：是否统一使用 WORKSPACE 变量？
7. **依赖版本**：pip install 是否锁定了版本？

如果需要具体的 cell 模板，请参阅 `references/cell-templates.md`。
