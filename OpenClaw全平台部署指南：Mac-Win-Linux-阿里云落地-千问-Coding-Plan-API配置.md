在2026年的AI办公实践中，将本地分散的PDF、Markdown、Word等文档转化为可检索、可问答的智能知识库，成为提升工作效率的核心需求。但实际操作中，开发者常面临资料检索效率低、向量库搭建环境依赖复杂、大模型对接流程不清晰等问题。OpenClaw（原Clawdbot）作为轻量级的RAG（检索增强生成）框架，可实现本地文档的快速向量化、检索与问答闭环，同时支持本地多系统（MacOS/Linux/Windows11）与阿里云服务器部署，还能灵活对接阿里云千问系列大模型及免费的Coding Plan API，兼顾数据隐私性与AI问答能力。本文将详细拆解2026年OpenClaw的全平台部署步骤、大模型API配置方法、知识库搭建流程及全场景常见问题解决方案，所有操作均提供可直接执行的命令与验证标准，确保零基础也能快速落地。
![OpenClawo.png](https://ucc.alicdn.com/pic/developer-ecology/iidbzrbfmouzu_4b1acea5d606485ab5d51e99623ecee7.png)

## 一、核心定位与部署前置条件
OpenClaw的核心能力是将本地非结构化文档转化为结构化向量索引，通过检索获取相关文本片段后，喂给大模型生成带引用的精准回答，实现“导入-检索-问答”的完整RAG流程。其部署分为**本地部署**（MacOS/Linux/Windows11）与**阿里云部署**两类，本地部署适合注重数据隐私、仅内网使用的场景，阿里云部署则满足7×24小时稳定运行、多设备远程访问的团队协作需求。两类部署均需满足以下基础环境要求，阿里云部署额外需完成服务器基础配置与端口放行。**阿里云部署 OpenClaw 只需两步，全网最简单，步骤流程 [访问阿里云OpenClaw一键部署专题页面](https://www.aliyun.com/activity/ecs/clawdbot?userCode=t1dwdo7u)** 了解。
![OpenClaw部署教程图1.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_c102dde74ffc4799b425d7812df61de9.png)

### （一）系统与工具版本要求（2026年最新验证）
1. 本地部署：Windows11 / macOS14+ / Ubuntu22.04+；Python3.11/3.12（知识库核心）；Node.js22+（前端/阿里云部署必备）
2. 阿里云部署：轻量应用服务器（Ubuntu22.04+/CentOS8+）；2vCPU+2GiB内存以上；Node.js24稳定版（推荐）；公网IP（海外地域优先，免ICP备案）
3. 通用依赖：pip（Python包管理）、npm/pnpm（Node.js包管理）、curl（命令行请求）、git（代码拉取）

### （二）前置准备工作
1. 本地部署：新建无特殊字符、无长中文空格的知识目录（如`~/openclaw-kb/data`/`C:\openclaw-kb\data`），放入需接入的.md/.txt/.pdf文件（.docx后续提供转换方案）；
2. 阿里云部署：完成阿里云账号注册与实名认证，开通阿里云百炼大模型服务（可领取新人免费额度，有效期90天）；
3. 大模型API准备：阿里云千问API Key（从阿里云百炼密钥管理页面获取）或Coding Plan API Key（免费额度，每月最高90000次请求）；
4. 工具检查：打开终端（Windows用PowerShell，macOS/Linux用Terminal，阿里云用SSH远程终端），执行以下命令验证基础工具：
```bash
# 检查Python版本
python --version
# 检查pip版本
pip --version
# 检查Node.js版本（阿里云/前端必备）
node -v
# 检查curl版本
curl --version
```
预期结果：均输出版本号，无报错；Python需为3.11.x/3.12.x，Node.js本地部署≥22.0.0、阿里云部署≥24.0.0。

## 二、本地部署：MacOS/Linux/Windows11搭建OpenClaw知识库
本地部署以“Python虚拟环境+SQLite向量索引+FastAPI服务”为核心方案，全程在项目根目录执行，30分钟内可完成从环境搭建到检索验证的全流程，且检索部分可完全本地运行，无需依赖外部大模型。

### 步骤1：创建项目目录并进入
```bash
# MacOS/Linux
mkdir -p ~/openclaw-kb && cd ~/openclaw-kb
# Windows11 PowerShell
mkdir C:\openclaw-kb; cd C:\openclaw-kb
```
预期结果：终端当前路径切换至openclaw-kb，为项目根目录。

### 步骤2：创建并激活Python虚拟环境
虚拟环境可隔离项目依赖，避免与系统环境冲突，执行命令：
```bash
# 生成虚拟环境目录.venv（全平台通用）
python -m venv .venv
# MacOS/Linux激活
source .venv/bin/activate
# Windows11激活
.venv\Scripts\Activate.ps1
```
**Windows11策略限制处理**：若激活时提示权限错误，执行以下命令后重新激活：
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
# 按回车后输入Y确认
```
预期结果：命令行前缀出现`(.venv)`，表示虚拟环境激活成功。

### 步骤3：安装OpenClaw核心依赖
安装文档解析、向量化、检索与API服务的最小依赖集，同时支持PDF解析，执行命令：
```bash
# 安装OpenClaw与FastAPI/uvicorn等核心依赖
pip install -U openclaw fastapi uvicorn pydantic python-dotenv
# 安装PDF解析依赖pypdf
pip install -U pypdf
```
预期结果：pip正常下载安装，无红色错误提示，所有依赖安装完成。

### 步骤4：建立标准目录结构
创建数据、索引、API服务三个核心目录，用于存放文档、向量索引文件与API代码：
```bash
# MacOS/Linux
mkdir -p data index app
# Windows11
mkdir data,index,app
```
预期结果：项目根目录下出现`data`/`index`/`app`三个目录；将前置准备的本地文档复制到`data`目录，执行`ls -la ./data`（MacOS/Linux）/`dir .\data`（Windows11）可看到文件列表与大小。

### 步骤5：编写环境配置文件（.env）
在项目根目录新建`.env`文件，配置文档目录、索引目录、向量化模型与检索返回数量，用任意文本编辑器打开并写入：
```ini
# 文档存储目录
DATA_DIR=./data
# 向量索引存储目录
INDEX_DIR=./index
# 向量化模型（轻量高效，全平台兼容）
EMBED_MODEL=all-MiniLM-L6-v2
# 每次检索返回最相关片段数量
TOP_K=5
```
说明：配置项均为相对路径，若需绝对路径可直接替换（如`/home/xxx/openclaw-kb/data`/`C:\openclaw-kb\data`），避免路径指向错误。

### 步骤6：编写索引构建脚本（build_index.py）
在项目根目录创建`build_index.py`文件，实现本地文档的批量导入、向量化与索引落盘，写入以下代码：
```python
import os
from dotenv import load_dotenv

def main():
    # 加载.env配置文件
    load_dotenv()
    # 获取配置项，设置默认值
    data_dir = os.getenv("DATA_DIR", "./data")
    index_dir = os.getenv("INDEX_DIR", "./index")
    # 确保索引目录存在
    os.makedirs(index_dir, exist_ok=True)
    # 导入OpenClaw知识库模块，构建并持久化索引
    from openclaw import KnowledgeBase
    kb = KnowledgeBase(persist_dir=index_dir)
    kb.ingest_directory(data_dir)
    kb.build()
    kb.persist()
    # 输出构建成功信息
    print(f"Index built successfully. data_dir={data_dir}, index_dir={index_dir}")

if __name__ == "__main__":
    main()
```
编写完成后执行语法检查，确保无代码错误：
```bash
python -m py_compile build_index.py
```
预期结果：无终端输出，退出码为0，表示语法无误。

### 步骤7：构建本地向量索引
执行索引构建脚本，将`data`目录下的文档转化为向量索引并保存至`index`目录：
```bash
python build_index.py
```
预期结果：终端输出`Index built successfully. data_dir=./data, index_dir=./index`；`index`目录下出现索引文件，执行`ls -la ./index`（MacOS/Linux）/`dir .\index`（Windows11）可看到非空文件。

### 步骤8：编写检索与问答API服务（FastAPI）
在`app`目录新建`main.py`文件，实现健康检查、文档检索的API接口，支持命令行与浏览器调用，写入以下代码：
```python
import os
from dotenv import load_dotenv
from fastapi import FastAPI
from pydantic import BaseModel

# 加载配置文件
load_dotenv()
INDEX_DIR = os.getenv("INDEX_DIR", "./index")
TOP_K = int(os.getenv("TOP_K", "5"))

# 初始化OpenClaw知识库与FastAPI应用
from openclaw import KnowledgeBase
app = FastAPI(title="OpenClaw Local KB API")
kb = KnowledgeBase(persist_dir=INDEX_DIR)
kb.load()

# 定义检索请求体模型
class QueryReq(BaseModel):
    query: str

# 健康检查接口
@app.get("/health")
def health():
    return {"status": "ok", "index_dir": INDEX_DIR, "top_k": TOP_K}

# 文档检索接口
@app.post("/search")
def search(req: QueryReq):
    # 执行检索
    hits = kb.search(req.query, top_k=TOP_K)
    # 格式化返回结果：文本片段、来源文件、相似度
    out = []
    for h in hits:
        out.append({
            "text": getattr(h, "text", str(h)),
            "source": getattr(h, "source", None),
            "score": getattr(h, "score", None),
        })
    return {"query": req.query, "hits": out}
```
编写完成后执行语法检查：
```bash
python -m py_compile app/main.py
```
预期结果：无终端输出，语法无误。

### 步骤9：启动FastAPI API服务
在项目根目录执行命令启动服务，默认运行在本地8000端口：
```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
```
预期结果：终端输出`Uvicorn running on http://127.0.0.1:8000`，服务启动成功，保持该终端窗口运行，不可关闭。

### 本地部署验证：三步确认知识库可用
打开新的终端窗口，进入项目根目录并激活虚拟环境，执行以下验证步骤，确保检索功能正常：
1. **健康检查**：验证服务是否正常运行，配置是否加载成功
```bash
curl http://127.0.0.1:8000/health
```
预期结果：返回JSON数据`{"status":"ok","index_dir":"./index","top_k":5}`；
2. **文档检索验证**：验证是否能命中本地文档内容
```bash
curl -X POST http://127.0.0.1:8000/search -H "Content-Type: application/json" -d "{\"query\":\"文档中的关键句/术语\"}"
```
预期结果：返回`hits`数组，至少1条命中，`text`字段显示文档原文片段，`source`字段显示来源文件路径；
3. **浏览器可视化验证**：打开浏览器访问`http://127.0.0.1:8000/docs`，出现Swagger UI界面，可直接在网页中调用`/search`接口，输入查询词后查看返回结果。

## 三、阿里云部署：OpenClaw(Clawdbot)云端落地流程
阿里云部署采用“轻量应用服务器+OpenClaw专属镜像+守护进程”方案，支持7×24小时后台运行，可远程访问，且预置所有运行依赖，无需手动安装基础环境，同时可直接对接阿里云百炼千问大模型，适合团队协作场景。

#### 阿里云用户零基础部署 OpenClaw 喂饭级步骤流程
第一步：**[点击打开访问阿里云OpenClaw一键部署专题页面](https://www.aliyun.com/activity/ecs/clawdbot?userCode=t1dwdo7u)**。
![openclaw666.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_c102dde74ffc4799b425d7812df61de9.png)
![OpenClaw2.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_4dc675d27f8a4f64a70319afd853b02b.png)
![OpenClaw02.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_5826f9ddb62040a59fbe733e90f2d1b0.png)
![OpenClaw03.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_a0f4cf42ef124d3ea6037463b02432fb.png)
![OpenClaw04.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_ad0070733c564770878d4211d2d9b687.png)

第二步：**[打开选择阿里云轻量应用服务器](https://www.aliyun.com/product/swas?userCode=t1dwdo7u)**，配置参考如下：
- 镜像：OpenClaw(Moltbot)镜像（已经购买服务器的用户可以重置系统重新选择镜像）
- 实例：内存必须2GiB及以上。
- 地域：默认美国（弗吉尼亚），目前中国内地域（除香港）的轻量应用服务器，联网搜索功能受限。
- 时长：根据自己的需求及预算选择。

![轻量应用服务器OpenClaw镜像.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_aeef421f7a4244e68fae68ffbcb2f920.png)
![bailian1.png](https://ucc.alicdn.com/pic/developer-ecology/oh7rnhkiif4wu_da5758aff25f425583b2e5c7dbc7772e.png)
![bailian2.png](https://ucc.alicdn.com/pic/developer-ecology/gobvwdptfcy52_d0d27645f41d4ca586e88623cdfb1dce.png)

第三步：**[打开访问阿里云百炼大模型控制台](https://bailian.console.aliyun.com?userCode=t1dwdo7u)**，找到密钥管理，单击创建API-Key。

![阿里云百炼密钥管理图.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_5c2f2116bb014aa2b38c66865a12115b.png)

**[前往轻量应用服务器控制台](https://www.aliyun.com/product/swas?userCode=t1dwdo7u)**，找到安装好OpenClaw的实例，进入「应用详情」放行18789端口、配置百炼API-Key、执行命令，生成访问OpenClaw的Token。
![阿里云百炼密钥管理图2.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_f723dccb8269423f9fafeb2e7a66f821.png)
- 端口放通：需要放通对应端口的防火墙，单击一键放通即可。
- 配置百炼API-Key，单击一键配置，输入百炼的API-Key。单击执行命令，写入API-Key。
- 配置OpenClaw：单击执行命令，生成访问OpenClaw的Token。
- 访问控制页面：单击打开网站页面可进入OpenClaw对话页面。


#### 阿里云百炼Coding Plan API-Key 获取、配置保姆级教程：
创建API-Key，推荐**[访问订阅阿里云百炼Coding Plan](https://www.aliyun.com/benefit/scene/codingplan?userCode=t1dwdo7u)**，阿里云百炼Coding Plan每天两场抢购活动，从按tokens计费升级为按次收费，可以进一步节省费用！
![CodingPlan.png](https://ucc.alicdn.com/pic/developer-ecology/zneuiioiilwge_c006e74bc8724299bcac55b8fda2412e.png)
- 购买后，在控制台生成API Key。注：这里复制并保存好你的API Key，后面要用。
![image.png](https://ucc.alicdn.com/pic/developer-ecology/zneuiioiilwge_22970573b51c4464957ea28127012dc9.png)
- 回到轻量应用服务器-控制台，单击服务器卡片中的实例 ID，进入服务器概览页。
![image.png](https://ucc.alicdn.com/pic/developer-ecology/zneuiioiilwge_30e666f8002648bfa778de5f27f57771.png)
- 在服务器概览页面单击应用详情页签，进入服务器详情页面。
![image.png](https://ucc.alicdn.com/pic/developer-ecology/zneuiioiilwge_e113e67eed1c401890fef1416df3fa66.png)
- 端口放通在OpenClaw使用步骤区域中，单击端口放通下的执行命令，可开放获取OpenClaw 服务运行端口的防火墙。
![image.png](https://ucc.alicdn.com/pic/developer-ecology/zneuiioiilwge_90890d071c3a43f8bc003d93a6090614.png)
- 这里系统会列出我们第一步中创建的阿里云百炼 Coding Plan的API Key，直接选择就可以。
![image.png](https://ucc.alicdn.com/pic/developer-ecology/zneuiioiilwge_de323372374749fc86358eb69e7578f3.png)
- 获取访问地址单击访问 Web UI 面板下的执行命令，获取 OpenClaw WebUI 的地址。
![image.png](https://ucc.alicdn.com/pic/developer-ecology/zneuiioiilwge_2dae0f93535a454e985f957ddc6e2e43.png)
![image.png](https://ucc.alicdn.com/pic/developer-ecology/zneuiioiilwge_0ecef02d14f74ffa9ee8597f7a739c99.png)


### 步骤1：阿里云服务器购买与基础配置
1. **[访问阿里云OpenClaw一键部署专题页面](https://www.aliyun.com/activity/ecs/clawdbot?userCode=t1dwdo7u)**，点击【一键购买并部署】；
2. 配置服务器参数：
   - 镜像：选择“OpenClaw(Clawdbot)2026专属版”（预置Python/Node.js/OpenClaw核心依赖）；
   - 实例规格：默认2vCPU+2GiB内存+40GiB ESSD系统盘，复杂场景升级为4vCPU+4GiB内存；
   - 地域：优先选择美国弗吉尼亚、中国香港等海外地域，免ICP备案，无功能限制；
   - 购买时长：按需求选择月付/年付，完成支付后等待3-5分钟，实例创建完成；
3. 记录服务器公网IP（如`120.xxx.xxx.xxx`），后续SSH登录与配置均需使用。

### 步骤2：SSH远程登录服务器并初始化环境
使用SSH工具（如Xshell、Terminal）远程登录阿里云服务器，执行系统更新与工具安装：
```bash
# SSH登录（替换为你的服务器公网IP）
ssh root@120.xxx.xxx.xxx
# 一键更新系统依赖
sudo apt update -y && sudo apt upgrade -y
# 安装git、curl等必备工具
sudo apt install -y git curl
```
安装并配置Node.js24稳定版（阿里云部署推荐）：
```bash
# 安装nvm（Node.js版本管理工具）
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.4/install.sh | bash
# 加载nvm（无需重启终端）
\. "$HOME/.nvm/nvm.sh"
# 安装Node.js24稳定版
nvm install 24
# 验证版本（返回v24.x.x即为成功）
node -v
# 安装pnpm（高效包管理工具）
npm install -g pnpm
# 配置国内镜像，加速依赖下载
pnpm config set registry https://registry.npmmirror.com/
```

### 步骤3：OpenClaw安装与守护进程配置
全局安装OpenClaw并配置守护进程，实现后台持续运行，服务器重启后自动启动：
```bash
# 全局安装最新版OpenClaw
npm i -g openclaw
# 运行配置向导，安装守护进程
openclaw onboard --install-daemon
# 验证服务状态（返回running即为成功）
openclaw gateway status
```

### 步骤4：端口放行与基础配置
OpenClaw默认使用18789端口（Web控制台）与8000端口（API服务），需在阿里云服务器控制台放行端口：
1. 进入阿里云轻量应用服务器控制台，找到目标实例，点击【防火墙】-【添加规则】；
2. 分别添加端口18789与8000，协议选择TCP，来源选择0.0.0.0/0；
3. 执行命令验证端口是否放行：
```bash
curl http://127.0.0.1:18789
```
预期结果：无连接拒绝错误，表示端口放行成功。

### 步骤5：阿里云知识库同步与索引构建
将本地文档上传至阿里云服务器的`/root/openclaw-kb/data`目录（可通过SFTP工具如Xftp上传），然后重复本地部署的**步骤5-步骤7**，编写`.env`配置文件、创建`build_index.py`脚本并构建索引，执行命令：
```bash
# 进入阿里云项目目录
mkdir -p /root/openclaw-kb && cd /root/openclaw-kb
# 后续步骤与本地部署一致，构建索引
python build_index.py
```
预期结果：索引构建成功，`/root/openclaw-kb/index`目录下生成索引文件。

### 步骤6：启动阿里云OpenClaw服务
启动FastAPI API服务与Web控制台，设置后台运行，确保断开SSH后服务不中断：
```bash
# 启动API服务，后台运行（输出日志至api.log）
nohup uvicorn app.main:app --host 0.0.0.0 --port 8000 > api.log 2>&1 &
# 启动Web控制台，后台运行（输出日志至dashboard.log）
nohup openclaw dashboard > dashboard.log 2>&1 &
```
验证服务：在本地浏览器访问`http://服务器公网IP:8000/health`与`http://服务器公网IP:18789`，均能正常访问表示启动成功。

## 四、大模型API配置：阿里云千问与Coding Plan免费API对接
OpenClaw的检索功能可本地运行，但**智能问答功能**需对接大模型API，本文提供2026年最新的**阿里云千问API**（企业级，支持多模型）与**Coding Plan免费API**（个人级，每月90000次免费请求）配置方法，均基于OpenAI兼容接口，配置后可实现“检索片段+大模型生成”的智能问答。

### （一）阿里云千问大模型API配置（Web控制台/配置文件双方式）
阿里云千问支持Qwen3-Max、Qwen3-Plus、Qwen-Coder等多款模型，需先从阿里云百炼平台获取API Key与Base URL，再配置到OpenClaw中。

#### 前置准备：获取千问API Key与Base URL
1. 登录阿里云百炼大模型控制台，进入【密钥管理】页面（北京地域：https://dashscope.aliyuncs.com/console/apiKey，新加坡/美国地域对应专属地址）；
2. 点击【创建API-Key】，保存生成的API Key（仅显示一次，需妥善保管）；
3. 根据服务器地域选择Base URL：
   - 华北2（北京）：`https://dashscope.aliyuncs.com/compatible-mode/v1`
   - 新加坡：`https://dashscope-intl.aliyuncs.com/compatible-mode/v1`
   - 美国（弗吉尼亚）：`https://dashscope-us.aliyuncs.com/compatible-mode/v1`
   注意：API Key、Base URL、模型需归属同一地域，否则调用失败。

#### 方式1：Web控制台配置（推荐，可视化操作）
1. 本地/阿里云部署均执行命令启动OpenClaw Web控制台：
```bash
openclaw dashboard
```
2. 浏览器访问`http://127.0.0.1:18789`（本地）/`http://服务器公网IP:18789`（阿里云）；
3. 左侧菜单栏选择【Config】-【Authentication】-【Raw】；
4. 替换`"agents": {...}`部分为以下配置（替换`DASHSCOPE_API_KEY`为你的千问API Key，Base URL匹配地域）：
```json
"agents": {
  "openai": {
    "baseURL": "https://dashscope.aliyuncs.com/compatible-mode/v1",
    "apiKey": "DASHSCOPE_API_KEY",
    "models": {
      "qwen3-max-2026-01-23": {
        "name": "qwen3-max-2026-01-23",
        "reasoning": false
      },
      "qwen3-plus": {
        "name": "qwen3-plus",
        "reasoning": false
      }
    }
  }
}
```
5. 保存配置，重启OpenClaw服务即可生效。

#### 方式2：配置文件手动修改
1. 找到OpenClaw配置文件`openclaw.json`（本地：`~/.openclaw/openclaw.json`，阿里云：`/root/.openclaw/openclaw.json`）；
2. 用vim编辑器打开：`vim ~/.openclaw/openclaw.json`；
3. 按方式1的配置替换`"agents"`节点，保存并退出（vim中按`ESC`+`:wq`）；
4. 重启服务：`openclaw gateway restart`。

### （二）Coding Plan免费大模型API配置（个人级，兼容Claude Code）
Coding Plan是2026年主流的免费大模型API服务，基于阿里云百炼搭建，每月提供90000次免费请求，适合个人开发者，支持Qwen3.5-Plus、Qwen3-Coder等模型，配置步骤如下：
1. 获取Coding Plan API Key：从Coding Plan官方平台完成注册，进入【API管理】获取专属API Key；
2. 安装Claude Code（兼容Coding Plan的命令行工具）：
```bash
npm install -g @anthropic-ai/claude-code
```
3. 验证安装：`claude --version`，输出版本号即为成功；
4. 创建配置文件，写入Coding Plan API信息：
```bash
# MacOS/Linux创建配置目录与文件
mkdir -p ~/.claude && vim ~/.claude/settings.json
# Windows11创建配置目录与文件
mkdir C:\Users\你的用户名\.claude && notepad C:\Users\你的用户名\.claude\settings.json
```
5. 配置文件中写入以下内容（替换`YOUR_API_KEY`为Coding Plan API Key）：
```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "YOUR_API_KEY",
    "ANTHROPIC_BASE_URL": "https://coding.dashscope.aliyuncs.com/apps/anthropic",
    "ANTHROPIC_MODEL": "qwen3.5-plus"
  }
}
```
6. 避免启动报错，创建`~/.claude.json`文件（MacOS/Linux）/`C:\Users\你的用户名\.claude.json`（Windows11）：
```json
{
  "hasCompletedOnboarding": true
}
```
7. OpenClaw对接Coding Plan：在OpenClaw Web控制台的【Config】-【Models】中，添加模型`qwen3.5-plus`，Base URL与API Key与上述配置一致，保存后即可调用。

### （三）大模型问答功能验证
配置完成后，在OpenClaw Web控制台的对话界面输入查询词（如“某某流程的审批节点是什么”），预期结果：系统先从本地向量库检索相关文档片段，再由大模型基于片段生成带引用的回答，无凭空生成内容，且回答精准匹配本地文档。

## 五、全场景常见问题解答与排查
本地与阿里云部署、大模型API配置过程中，易出现环境依赖、索引构建、端口、API调用等问题，以下为2026年实测的高频问题及标准化排查流程，按“先定位问题原因，再执行解决方案”的顺序操作，确保快速解决。

### （一）本地部署高频问题
#### 问题1：运行build_index.py提示`ModuleNotFoundError: No module named 'openclaw'`
**原因**：未激活Python虚拟环境，或虚拟环境中未安装OpenClaw；
**解决方案**：
1. 确认终端前缀有`(.venv)`，无则重新激活虚拟环境；
2. 执行`pip show openclaw`，若无版本信息，重新安装：`pip install -U openclaw`。

#### 问题2：索引构建成功，但/search接口返回hits为空
**原因**：文档无文本内容、索引文件为空、服务加载的索引目录路径错误；
**排查流程**：
1. 验证data目录：`ls -la ./data`（MacOS/Linux）/`dir .\data`（Windows11），确保文件非空；
2. 验证index目录：`ls -la ./index`，确保索引文件大小非0；
3. 验证配置：访问`/health`接口，确认`index_dir`为`./index`，若为相对路径问题，将.env中的INDEX_DIR改为绝对路径（如`/home/xxx/openclaw-kb/index`），重启服务。

#### 问题3：PDF解析报错/内容为空，Word(.docx)无法导入
**PDF解决方案**：
1. 验证pypdf安装：`python -c "import pypdf; print(pypdf.__version__)"`，无版本则重新安装：`pip install -U pypdf`；
2. 若为扫描版PDF（图片），pypdf无法提取文字，需先OCR转换为可复制文本，再重新构建索引：`python build_index.py`。
**Word解决方案**：
1. 用LibreOffice将.docx转换为.txt，执行命令（替换为你的文件名称）：
```bash
soffice --headless --convert-to txt --outdir ./data ./data/你的文件.docx
```
2. 转换后删除原.docx文件，重新构建索引。

#### 问题4：启动uvicorn提示`Address already in use`（端口被占用）
**解决方案**：更换端口启动服务，示例为8010端口：
```bash
uvicorn app.main:app --host 127.0.0.1 --port 8010
```
后续所有curl请求与浏览器访问均改为8010端口。

### （二）阿里云部署高频问题
#### 问题1：SSH登录阿里云服务器提示`Connection refused`
**原因**：服务器未启动、公网IP错误、22端口未放行；
**解决方案**：
1. 阿里云控制台确认实例为“运行中”，核对公网IP；
2. 防火墙放行22端口（SSH默认端口），协议TCP，来源0.0.0.0/0。

#### 问题2：本地浏览器无法访问阿里云OpenClaw服务
**原因**：8000/18789端口未放行、服务未启动、后台运行日志报错；
**排查流程**：
1. 阿里云控制台验证防火墙规则，确保8000/18789端口放行；
2. 查看服务日志：`cat api.log`（API服务）/`cat dashboard.log`（Web控制台），定位报错原因；
3. 重启服务：`pkill -f uvicorn` && `nohup uvicorn app.main:app --host 0.0.0.0 --port 8000 > api.log 2>&1 &`。

#### 问题3：阿里云服务器重启后，OpenClaw服务未自动启动
**原因**：守护进程未正确安装；
**解决方案**：重新安装守护进程并设置开机自启：
```bash
openclaw onboard --install-daemon
systemctl enable openclaw-gateway
systemctl start openclaw-gateway
```

### （三）大模型API配置高频问题
#### 问题1：调用千问/Coding Plan API提示`Unauthorized`（未授权）
**原因**：API Key错误、地域不匹配、API Key已过期；
**解决方案**：
1. 核对API Key是否正确，重新生成并替换配置；
2. 确认Base URL与API Key、模型归属同一地域（如北京地域API Key对应北京Base URL）；
3. 阿里云百炼检查API Key是否有效，Coding Plan检查账号是否正常。

#### 问题2：大模型返回内容为空，无任何回答
**原因**：OpenClaw配置中开启了`reasoning`模式（千问/Coding Plan不支持）；
**解决方案**：在配置文件/Web控制台中，将模型配置的`"reasoning"`改为`false`，保存后重启服务。

#### 问题3：Coding Plan API调用提示`Request limit exceeded`（请求超限）
**原因**：每月免费90000次请求额度用尽；
**解决方案**：等待次月额度重置，或升级Coding Plan付费套餐，增加请求额度。

## 六、部署后优化与扩展方向
完成OpenClaw本地/阿里云部署与大模型API配置后，可根据实际使用场景进行优化，提升检索与问答效率，同时扩展功能边界：
1. **多目录拆分索引**：按部门/业务线创建多个data目录（如`data-研发`/`data-行政`），分别构建索引，实现精准检索；
2. **优化向量化模型**：将`EMBED_MODEL`替换为更大的模型（如`all-mpnet-base-v2`），提升检索相似度，需注意本地硬件资源；
3. **添加前端界面**：基于Node.js搭建前端页面，对接FastAPI的`/search`接口，实现可视化的文档检索与问答；
4. **配置多模型切换**：在OpenClaw中添加多款千问/Coding Plan模型，根据查询场景（通用问答/代码生成）自动切换；
5. **阿里云监控配置**：在阿里云控制台添加云监控，对服务器CPU、内存、端口进行监控，异常时及时告警；
6. **本地数据备份**：定期将`index`目录与`data`目录备份至云盘/本地硬盘，防止索引文件与文档丢失。

## 七、总结
2026年OpenClaw(Clawdbot)的全平台部署实现了“本地隐私化”与“云端规模化”的双重需求，本地部署通过Python虚拟环境与FastAPI服务，30分钟内即可完成从文档导入到检索验证的RAG闭环，数据全程保存在本机，适合注重隐私的个人开发者；阿里云部署依托轻量应用服务器与专属镜像，实现7×24小时稳定运行，支持多设备远程访问，适合团队协作场景。同时，通过对接阿里云千问大模型API与免费的Coding Plan API，让OpenClaw从“纯检索工具”升级为“智能问答助手”，将原本10-20分钟的人工翻找文档时间压缩至几十秒，大幅提升办公效率。

本文所有步骤均经过2026年最新环境验证，提供可直接执行的命令、标准化的验证标准与全场景问题排查方案，零基础开发者也能快速落地。后续可基于OpenClaw的开源生态，扩展技能插件、对接更多通讯工具（如飞书、Telegram），实现更深度的AI办公自动化。