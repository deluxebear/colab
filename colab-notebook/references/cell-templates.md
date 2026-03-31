# Cell 模板参考

可复用的 cell 模板集合。根据 notebook 的实际需求选取使用。

## 目录

1. [标题 Cell](#标题-cell)
2. [配置参数 Cell](#配置参数-cell)
3. [环境检测 Cell](#环境检测-cell)
4. [依赖安装 Cell](#依赖安装-cell)
5. [Google Drive 挂载 Cell](#google-drive-挂载-cell)
6. [模型下载 Cell](#模型下载-cell)
7. [Git 仓库克隆 Cell](#git-仓库克隆-cell)
8. [服务启动 + 隧道 Cell](#服务启动--隧道-cell)
9. [清理资源 Cell](#清理资源-cell)

---

## 标题 Cell

**类型**: Markdown

```markdown
# Notebook 标题

简要描述这个 notebook 的用途。

**功能概览：**
- 功能点 1
- 功能点 2
- 功能点 3

**使用方法：** 从上到下依次运行每个 cell。标记为"可选"的 cell 可以跳过。

> **环境要求：** 需要 GPU 运行时（T4 即可）
```

---

## 配置参数 Cell

**类型**: Code

```python
#@title 配置参数
#@markdown ### 基础设置

PROJECT_NAME = "my-project"  #@param {type:"string"}
WORKSPACE = "/content"  #@param {type:"string"}
USE_GOOGLE_DRIVE = False  #@param {type:"boolean"}

#@markdown ### 模型设置
MODEL_NAME = "default"  #@param ["default", "large", "custom"] {allow-input: true}
PRECISION = "fp16"  #@param ["fp32", "fp16", "bf16"]

#@markdown ### 运行设置
BATCH_SIZE = 4  #@param {type:"slider", min:1, max:32, step:1}
NUM_WORKERS = 2  #@param {type:"integer"}

#@markdown ---

import os
os.makedirs(WORKSPACE, exist_ok=True)
print(f"项目: {PROJECT_NAME}")
print(f"工作目录: {WORKSPACE}")
print(f"模型: {MODEL_NAME} ({PRECISION})")
```

---

## 环境检测 Cell

**类型**: Code

```python
#@title 检测运行环境
import sys
import platform

print(f"Python: {sys.version.split()[0]}")
print(f"系统: {platform.system()} {platform.machine()}")

# GPU 检测
try:
    import torch
    if torch.cuda.is_available():
        gpu = torch.cuda.get_device_name(0)
        mem = torch.cuda.get_device_properties(0).total_memory / 1024**3
        print(f"GPU: {gpu} ({mem:.1f} GB)")
    else:
        print("警告：未检测到 GPU")
        print("  → 运行时 → 更改运行时类型 → GPU")
except ImportError:
    print("PyTorch 未安装，将在后续 cell 中安装")

# Colab 环境检测
try:
    import google.colab
    IN_COLAB = True
    print("环境: Google Colab")
except ImportError:
    IN_COLAB = False
    print("环境: 非 Colab（部分功能可能不可用）")
```

---

## 依赖安装 Cell

**类型**: Code

```python
#@title 安装依赖

# 基础依赖
!pip install -q \
    torch>=2.0.0 \
    transformers>=4.28.1 \
    safetensors>=0.4.2 \
    accelerate \
    tqdm

# 可选依赖（按需取消注释）
# !pip install -q gradio  # Web UI
# !pip install -q wandb   # 实验跟踪

print("依赖安装完成")
```

---

## Google Drive 挂载 Cell

**类型**: Code

```python
#@title 挂载 Google Drive（可选）

if USE_GOOGLE_DRIVE:
    from google.colab import drive
    drive.mount('/content/drive')

    WORKSPACE = f"/content/drive/MyDrive/{PROJECT_NAME}"
    os.makedirs(WORKSPACE, exist_ok=True)
    print(f"已挂载 Google Drive，工作目录: {WORKSPACE}")
    print("数据将持久保存，重启后仍可访问")
else:
    print(f"使用临时目录: {WORKSPACE}")
    print("注意：Colab 重启后临时目录中的数据将丢失")
```

---

## 模型下载 Cell

**类型**: Code

```python
#@title 下载模型

import os

MODELS_DIR = os.path.join(WORKSPACE, "models")
os.makedirs(MODELS_DIR, exist_ok=True)

# 定义要下载的模型
models = [
    {
        "name": "模型名称",
        "url": "https://huggingface.co/org/repo/resolve/main/model.safetensors",
        "filename": "model.safetensors",
        "size": "3.5 GB"
    },
]

for model in models:
    path = os.path.join(MODELS_DIR, model["filename"])
    if os.path.exists(path):
        print(f"[跳过] {model['name']} 已存在")
    else:
        print(f"[下载] {model['name']}（{model['size']}）...")
        !wget -q --show-progress -O {path} {model["url"]}
        if os.path.exists(path) and os.path.getsize(path) > 0:
            print(f"[完成] {model['name']}")
        else:
            print(f"[失败] {model['name']} 下载失败，请检查链接")
```

---

## Git 仓库克隆 Cell

**类型**: Code

```python
#@title 克隆项目代码

REPO_URL = "https://github.com/user/repo.git"  #@param {type:"string"}
BRANCH = "main"  #@param {type:"string"}

import os
repo_dir = os.path.join(WORKSPACE, os.path.basename(REPO_URL).replace('.git', ''))

if os.path.exists(repo_dir):
    print(f"仓库已存在，拉取最新代码...")
    !cd {repo_dir} && git pull
else:
    print(f"克隆仓库: {REPO_URL}")
    !git clone -b {BRANCH} --depth 1 {REPO_URL} {repo_dir}

%cd {repo_dir}
print(f"当前目录: {os.getcwd()}")
```

---

## 服务启动 + 隧道 Cell

**类型**: Code

```python
#@title 启动服务并创建访问隧道

PORT = 8188  #@param {type:"integer"}
TUNNEL_TYPE = "cloudflared"  #@param ["cloudflared", "ngrok"]

import subprocess, time, re

if TUNNEL_TYPE == "cloudflared":
    # 安装 cloudflared
    if not os.path.exists('/usr/local/bin/cloudflared'):
        !wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -O /usr/local/bin/cloudflared
        !chmod +x /usr/local/bin/cloudflared

    # 启动隧道
    proc = subprocess.Popen(
        ['cloudflared', 'tunnel', '--url', f'http://localhost:{PORT}'],
        stdout=subprocess.PIPE, stderr=subprocess.PIPE
    )
    time.sleep(5)
    output = proc.stderr.read(4096).decode()
    match = re.search(r'https://[\w-]+\.trycloudflare\.com', output)
    if match:
        print(f"访问地址: {match.group()}")
    else:
        print("隧道创建失败，请检查服务是否正常运行")

elif TUNNEL_TYPE == "ngrok":
    # 需要先设置 NGROK_TOKEN
    NGROK_TOKEN = ""  #@param {type:"string"}
    !pip install -q pyngrok
    from pyngrok import ngrok
    ngrok.set_auth_token(NGROK_TOKEN)
    tunnel = ngrok.connect(PORT)
    print(f"访问地址: {tunnel.public_url}")
```

---

## 清理资源 Cell

**类型**: Code

```python
#@title 清理资源（可选）
#@markdown 运行完毕后释放 GPU 显存和清理临时文件

import gc

# 释放 GPU 显存
try:
    import torch
    torch.cuda.empty_cache()
    gc.collect()
    print("GPU 显存已释放")
except:
    pass

# 清理临时文件（谨慎使用）
CLEAN_TEMP = False  #@param {type:"boolean"}
if CLEAN_TEMP:
    import shutil
    temp_dirs = ["/content/temp", "/content/cache"]
    for d in temp_dirs:
        if os.path.exists(d):
            shutil.rmtree(d)
            print(f"已清理: {d}")
    print("临时文件已清理")
```
