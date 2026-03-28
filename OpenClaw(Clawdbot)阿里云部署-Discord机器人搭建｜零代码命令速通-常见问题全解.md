2026年，OpenClaw（原Clawdbot）凭借轻量化部署、多平台接入与灵活的Skill扩展能力，成为个人与团队搭建专属AI助手的首选工具。对于新手而言，阿里云轻量服务器是部署OpenClaw的最优选择——成本低、稳定性强、7×24小时在线，搭配Discord可快速搭建能聊天、执行指令、自动处理任务的AI机器人。
![OpenClawo.png](https://ucc.alicdn.com/pic/developer-ecology/iidbzrbfmouzu_4b1acea5d606485ab5d51e99623ecee7.png)

本文专为零基础用户打造，基于2026年OpenClaw最新稳定版（v2026.4.5），完整覆盖**新手零基础阿里云部署OpenClaw简单步骤、本地MacOS/Linux/Windows11部署、阿里云千问大模型API配置、Coding Plan免费API配置、Discord机器人接入、全场景避坑指南、常见问题解答**七大核心模块，所有代码命令可直接复制执行，确保新手看完就能上手，一次部署成功。**阿里云部署 OpenClaw 只需两步，全网最简单，步骤流程 [访问阿里云OpenClaw一键部署专题页面](https://www.aliyun.com/activity/ecs/clawdbot?userCode=t1dwdo7u)** 了解。
![OpenClaw部署教程图1.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_c102dde74ffc4799b425d7812df61de9.png)

## 一、核心前置准备（新手必看，零失败基础）
### （一）OpenClaw与Discord基础认知
- **OpenClaw**：开源AI自动化框架，通过配置大模型API与接入不同平台（如Discord），实现自然语言交互、任务执行、Skill扩展等能力，可理解为“AI机器人的操作系统”。
- **Discord机器人**：在Discord平台运行的自动化账号，OpenClaw通过Discord Bot Token接入，即可让AI助手在Discord服务器/私信中响应消息、执行指令。
- **核心依赖**：OpenClaw运行需Node.js 22+、Git；接入Discord需创建Discord Bot并获取Token；调用AI能力需阿里云千问或Coding Plan免费API密钥。

### （二）新手必备账号与工具
1. **阿里云账号**：**[注册阿里云账号](https://www.aliyun.com/?userCode=t1dwdo7u)** 完成实名认证，可购买轻量应用服务器（新手推荐2核2G，年付低至38元）。
2. **Discord账号**：注册并登录，拥有创建服务器的权限（免费）。
3. **远程连接工具**：FinalShell（新手首选，可视化操作，免费）、Xshell或系统自带终端。
4. **文本编辑器**：Notepad++、VS Code或系统自带记事本，用于保存密钥、Token等信息。

### （三）关键信息提前记录（避免后续遗漏）
- 阿里云轻量服务器**公网IP**、**登录密码**（root用户）。
- Discord Bot **Token**（仅显示一次，务必保存）。
- 阿里云千问API **Access Key ID**、**Access Key Secret** 或 Coding Plan免费API **Key**。
- OpenClaw **管理员Token**（Web控制台登录凭证）。

## 二、新手零基础阿里云轻量服务器部署OpenClaw（15分钟速通）
阿里云轻量服务器部署是新手最优方案，无需复杂环境配置，依托官方应用镜像可一键完成基础部署，后续仅需简单配置即可接入Discord。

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

### （一）步骤1：购买并创建轻量应用服务器（核心第一步）
1. 登录阿里云控制台，进入「轻量应用服务器」页面，点击「创建实例」。
2. **配置核心参数（新手直接照搬，零修改）**：
   - **镜像**：选择「应用镜像→OpenClaw(Clawdbot) 2026.4.5 官方版」（预装Node.js 22、Git与基础环境，无需手动安装）。
   - **实例规格**：2核2G内存+40GiB ESSD系统盘（满足OpenClaw+Discord+基础Skill运行，成本最低）。
   - **地域**：优先选择「中国香港」「新加坡」（免备案，Discord访问无限制，网络延迟低）。
   - **登录方式**：设置**密码登录**（包含大小写、数字、特殊符号，如OpenClaw@2026），务必牢记。
   - **购买时长**：月付/年付均可，新手推荐年付（性价比更高）。
3. 点击「确认购买」，完成支付，等待实例创建（1-3分钟，阿里云自动部署OpenClaw基础环境）。
4. 实例创建完成后，复制**公网IP**，保存至记事本（后续远程连接、访问Web控制台必备）。

### （二）步骤2：放通核心端口（必做，否则无法访问与通信）
OpenClaw默认使用**18789端口**（Web控制台+服务通信），Discord接入需保障网络通畅，必须在阿里云防火墙放通该端口。
1. 进入轻量服务器实例详情页，点击左侧「防火墙」→「添加规则」。
2. **配置端口规则**：
   - 协议：**TCP**
   - 端口范围：**18789**
   - 授权对象：**0.0.0.0/0**（测试阶段开放所有IP，后续可根据需求限制）
   - 描述：OpenClaw Web控制台与服务端口
3. 点击「确定」，完成端口放通（立即生效，无需重启服务器）。
4. **验证端口放通（可选，新手可跳过）**：
   远程连接服务器后执行以下命令，确认端口已开放：
```bash
# 查看防火墙开放端口，验证18789是否存在
firewall-cmd --list-ports | grep 18789
# 输出包含18789/tcp即为成功
```

### （三）步骤3：远程连接服务器并初始化OpenClaw（核心操作）
#### 3.1 远程连接服务器（FinalShell操作，新手零难度）
1. 下载并安装FinalShell（官网：https://www.hostbuf.com/，免费使用）。
2. 打开FinalShell，点击左上角「新建连接」→选择「SSH连接」。
3. **填写连接信息**：
   - 主机：粘贴阿里云轻量服务器**公网IP**
   - 用户名：**root**（阿里云轻量服务器默认登录用户，无需修改）
   - 密码：粘贴步骤1设置的服务器登录密码
4. 点击「确定」→「连接」，首次连接会提示“是否保存密钥”，选择「是」，成功进入服务器命令行界面。

#### 3.2 初始化OpenClaw（复制命令，一键执行）
远程连接成功后，依次执行以下命令，完成OpenClaw初始化、服务启动与管理员Token生成（所有命令直接复制，无需修改）：
```bash
# 1. 进入OpenClaw安装目录（官方默认路径）
cd /opt/openclaw

# 2. 一键初始化OpenClaw（非交互式，自动配置基础环境）
openclaw init --non-interactive --accept-risk --enable-skill-market

# 3. 安装ClawHub客户端（Skill扩展必备，新手必装）
npm install -g clawhub-cli

# 4. 后台启动OpenClaw网关服务（支持Discord接入与Web访问）
openclaw gateway start --daemon

# 5. 生成管理员Token（Web控制台登录凭证，复制保存）
openclaw token generate --admin --allow-ip 0.0.0.0/0
```
- 执行第5条命令后，终端会输出类似`token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`的字符串，**完整复制并保存**（后续访问Web控制台必备）。

### （四）步骤4：访问OpenClaw Web控制台（验证部署成功）
1. 打开浏览器，输入访问地址：`http://你的阿里云公网IP:18789?token=你的管理员Token`。
2. 若页面正常加载，显示OpenClaw管理界面（包含模型配置、渠道管理、Skill市场等模块），则**阿里云部署OpenClaw成功**。

### （五）阿里云部署避坑指南（新手90%踩坑点，提前规避）
1. **坑1：地域选择内地，Discord访问失败**
   - 现象：部署成功，但Discord机器人无法连接、消息无响应。
   - 原因：内地地域服务器访问Discord存在网络限制，无法正常通信。
   - 避坑：**必须选择中国香港、新加坡地域**，避免内地地域。
2. **坑2：未放通18789端口，Web控制台无法访问**
   - 现象：输入访问地址后，提示“无法连接”“连接超时”。
   - 原因：阿里云防火墙未放行18789端口，服务器拦截访问请求。
   - 避坑：严格执行步骤2，放通18789端口；若已放通仍无法访问，执行`firewall-cmd --add-port=18789/tcp --permanent && firewall-cmd --reload`永久开放端口，重启浏览器重试。
3. **坑3：服务器密码错误，远程连接失败**
   - 现象：FinalShell连接时提示“认证失败”。
   - 原因：密码输入错误、包含特殊符号未正确输入，或复制时带有空格。
   - 避坑：手动输入密码（避免复制空格），或在阿里云控制台重置密码后重试。
4. **坑4：Node.js版本过低，初始化失败**
   - 现象：执行`openclaw init`时提示“Node.js版本需≥22.0.0”。
   - 原因：应用镜像未预装正确版本Node.js，或环境异常。
   - 避坑：选择官方OpenClaw应用镜像；若仍报错，执行以下命令升级Node.js：
```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
node -v # 验证版本≥22.0.0
```
5. **坑5：管理员Token丢失，无法登录控制台**
   - 现象：Token未保存，无法访问Web控制台。
   - 避坑：重新执行`openclaw token generate --admin`生成新Token，立即保存。

## 三、本地MacOS/Linux/Windows11部署OpenClaw（2026最新，备用方案）
若需本地调试、隐私场景使用，可在本地设备部署OpenClaw，三大系统流程统一，仅命令略有差异，部署完成后可接入Discord本地测试。

### （一）通用前置准备（所有系统必做）
1. 安装Node.js 22+：官网下载对应系统安装包，完成安装后验证：`node -v`（≥22.0.0）。
2. 安装Git：官网下载安装，验证：`git --version`。
3. 配置国内npm镜像（加速依赖下载，避免超时）：
```bash
npm config set registry https://registry.npmmirror.com
```

### （二）MacOS本地部署（Intel/M芯片通用）
1. 打开终端，执行以下命令：
```bash
# 国内镜像一键安装OpenClaw
curl -fsSL https://open-claw.org.cn/install-cn.sh | bash

# 验证安装版本（需≥2026.4.5）
openclaw --version

# 安装ClawHub客户端
npm install -g clawhub-cli

# 初始化并后台启动服务
openclaw init --non-interactive --accept-risk --enable-skill-market
openclaw gateway start --daemon

# 生成管理员Token
openclaw token generate --admin
```
2. 访问Web控制台：`http://localhost:18789?token=生成的Token`。

### （三）Linux本地部署（Ubuntu/CentOS通用）
1. Ubuntu系统执行：
```bash
# 安装核心依赖
sudo apt update && sudo apt install -y nodejs npm git

# 升级npm与Node.js
npm install -g npm@latest
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# 安装并启动OpenClaw
curl -fsSL https://open-claw.org.cn/install-cn.sh | bash
npm install -g clawhub-cli
openclaw init --non-interactive --accept-risk --enable-skill-market
openclaw gateway start --daemon
```
2. CentOS系统替换依赖安装命令：
```bash
sudo yum install -y nodejs npm git
```

### （四）Windows11本地部署（PowerShell管理员执行）
1. 以管理员身份打开PowerShell，解锁执行策略：
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
# 输入Y确认
```
2. 执行安装命令：
```powershell
# 一键安装OpenClaw
iwr -useb https://open-claw.org.cn/install-cn.ps1 | iex

# 验证版本
openclaw --version

# 安装ClawHub并启动服务
npm install -g clawhub-cli
openclaw init --non-interactive --accept-risk --enable-skill-market
openclaw gateway start --daemon

# 生成管理员Token
openclaw token generate --admin
```
3. 访问Web控制台：`http://localhost:18789?token=生成的Token`。

### （五）本地部署验证
执行以下命令，确认服务正常运行：
```bash
# 查看OpenClaw服务状态
openclaw gateway status
# 验证ClawHub安装
clawhub --version
```

## 四、大模型API配置（千问+Coding Plan免费版，二选一即可）
OpenClaw的AI能力依赖大模型API，提供两种方案：阿里云千问（性能优先，推荐）、Coding Plan免费版（零成本，新手入门），配置后Discord机器人才能正常响应消息。

### （一）阿里云千问大模型API配置（推荐，稳定高效）
#### 4.1 获取千问API凭证
1. **[访问登录阿里云百炼大模型服务平台](https://bailian.console.aliyun.com?userCode=t1dwdo7u)**，进入「密钥管理」页面。
2. 点击「创建API Key」，输入名称（如“OpenClaw-Discord”），点击「确认」。
3. 复制**Access Key ID**与**Access Key Secret**（仅显示一次，务必保存）。
4. 选择模型：`qwen3.5-plus`（免费额度充足，支持Discord多场景交互）。

#### 4.2 配置千问API（代码命令直接复制）
1. 远程连接阿里云服务器（或本地终端），进入OpenClaw配置目录：
```bash
# 阿里云/MacOS/Linux
cd ~/.openclaw
# Windows11
cd C:\Users\你的用户名\.openclaw
```
2. 编辑配置文件`openclaw.json`：
```bash
# 阿里云/MacOS/Linux
nano openclaw.json
# Windows11
notepad openclaw.json
```
3. 添加千问API配置（替换为自己的凭证）：
```json
{
  "models": {
    "default": "qwen3.5-plus",
    "providers": {
      "aliyun-qwen": {
        "baseUrl": "https://dashscope.aliyuncs.com/compatible-mode/v1",
        "apiKey": "你的Access Key ID",
        "secret": "你的Access Key Secret",
        "modelName": "qwen3.5-plus",
        "maxTokens": 2048,
        "temperature": 0.7
      }
    }
  },
  "skillMarket": {
    "enabled": true,
    "registry": "https://clawhub.ai"
  },
  "gateway": {
    "port": 18789,
    "host": "0.0.0.0"
  }
}
```
4. 重启OpenClaw服务并验证：
```bash
openclaw gateway restart
# 测试模型调用（输出“模型调用成功”即为配置成功）
openclaw model test
```

### （二）Coding Plan免费大模型API配置（零成本，新手入门）
#### 4.3 获取Coding Plan免费API凭证
1. **[访问登录阿里云百炼大模型服务平台](https://bailian.console.aliyun.com?userCode=t1dwdo7u)**，进入「Coding Plan」专区，注册免费套餐。
2. 进入「API管理」，创建API-Key，复制**专属API-Key**（格式：`sk-sp-xxx`）。
3. 记录API地址：`https://coding.dashscope.aliyuncs.com/v1`。

#### 4.4 配置Coding Plan API
1. 编辑`openclaw.json`，添加以下配置（替换为自己的API-Key）：
```json
{
  "models": {
    "default": "coding-plan-free",
    "providers": {
      "coding-plan": {
        "baseUrl": "https://coding.dashscope.aliyuncs.com/v1",
        "apiKey": "你的Coding Plan API-Key",
        "modelName": "coding-plan-free",
        "maxTokens": 1024,
        "temperature": 0.8
      }
    }
  },
  "skillMarket": {
    "enabled": true,
    "registry": "https://clawhub.ai"
  },
  "gateway": {
    "port": 18789,
    "host": "0.0.0.0"
  }
}
```
2. 重启服务并验证：
```bash
openclaw gateway restart
openclaw model test
# 输出“模型调用成功”即为完成
```

### （三）大模型配置避坑指南
1. **坑1：API凭证复制错误，模型调用失败**
   - 现象：提示“API-Key无效”“模型连接失败”。
   - 避坑：核对Access Key ID/Secret或Coding Plan API-Key，确保无空格、换行符；重新生成凭证并配置。
2. **坑2：Coding Plan免费额度不足，响应失败**
   - 现象：提示“额度耗尽”，无法生成回复。
   - 避坑：等待次日免费额度刷新；高频使用切换为千问API；降低`maxTokens`至1024以下，减少消耗。
3. **坑3：配置文件格式错误，服务无法启动**
   - 现象：执行`openclaw gateway restart`时提示“配置文件解析失败”。
   - 避坑：严格按照JSON格式编写，确保引号、逗号正确；复制示例配置后仅替换凭证内容，不修改结构。

## 五、OpenClaw接入Discord机器人（10分钟完成，核心功能）
完成OpenClaw部署与大模型配置后，即可接入Discord，让AI助手在Discord中运行。核心流程：**创建Discord Bot→获取Token→OpenClaw配置Discord→邀请机器人到服务器→测试**。

### （一）步骤1：创建Discord Bot并获取Token（Discord开发者平台操作）
1. 打开Discord开发者平台：https://discord.com/developers/applications，登录Discord账号。
2. 点击右上角「New Application」，输入Bot名称（如“OpenClaw AI”），点击「Create」。
3. 左侧菜单选择「Bot」，点击「Add Bot」→确认「Yes, do it!」，创建Bot账号。
4. **获取Bot Token**：点击「Reset Token」→「Yes, do it!」，复制生成的Token（**仅显示一次，务必保存**）。
5. **开启必需权限（必做，否则机器人无法读取消息）**：
   在「Privileged Gateway Intents」区域，开启以下两项：
   - ✅ **Message Content Intent**（读取消息内容，核心必需）
   - ✅ **Server Members Intent**（成员查询，推荐开启）
6. 点击「Save Changes」保存配置。

### （二）步骤2：生成Discord机器人邀请链接（添加到服务器）
1. 左侧菜单选择「OAuth2」→「URL Generator」。
2. **配置Scopes**：勾选「bot」和「applications.commands」（必需）。
3. **配置Bot Permissions（核心权限，新手全选）**：
   - View Channels（查看频道）
   - Send Messages（发送消息）
   - Read Message History（读取消息历史）
   - Embed Links（嵌入链接）
   - Attach Files（发送文件）
   - Add Reactions（添加表情）
   - Use Slash Commands（使用斜杠命令）
4. 复制页面底部生成的**邀请URL**，粘贴到浏览器，选择要添加机器人的Discord服务器，点击「Authorize」完成授权，机器人将加入服务器。

### （三）步骤3：OpenClaw配置Discord接入（命令行操作）
远程连接阿里云服务器（或本地终端），执行以下命令配置Discord（新手推荐交互式向导，零代码）：
```bash
# 启动Discord配置向导（交互式，按提示操作）
openclaw onboard --channel discord
```
#### 向导操作步骤（直接按提示输入）：
1. 输入Discord Bot Token：粘贴步骤1复制的Token，回车。
2. 选择消息响应模式：默认`mention`（仅@机器人时响应），直接回车。
3. 选择群组策略：新手选择`open`（开放所有服务器），回车。
4. 选择私信策略：默认`pairing`（仅好友可私信），回车。
5. 配置完成后，提示“Discord channel configured successfully”，重启OpenClaw服务：
```bash
openclaw gateway restart
```

### （四）步骤4：测试Discord机器人（验证接入成功）
1. 打开Discord，进入添加机器人的服务器。
2. 在任意频道@机器人名称，发送消息：`@OpenClaw AI 你好`。
3. 若机器人正常回复（如“你好！我是OpenClaw AI助手，有什么可以帮你的？”），则**Discord接入成功**。

### （五）Discord接入避坑指南
1. **坑1：未开启Message Content Intent，机器人无响应**
   - 现象：@机器人后，无任何回复，日志提示“Used disallowed intents”。
   - 避坑：在Discord开发者平台Bot页面，必须开启「Message Content Intent」，保存后重试。
2. **坑2：Bot Token错误，连接失败**
   - 现象：OpenClaw日志提示“Discord token invalid”。
   - 避坑：重新复制Token（避免空格），执行`openclaw onboard --channel discord`重新配置。
3. **坑3：邀请链接权限不足，机器人无法发送消息**
   - 现象：机器人加入服务器，但无法发送消息、@无响应。
   - 避坑：生成邀请链接时，必须勾选所有核心Bot Permissions；在Discord服务器中，为机器人分配“管理员”权限（测试阶段）。
4. **坑4：网络问题，Discord连接超时**
   - 现象：OpenClaw日志提示“Discord gateway connection timeout”。
   - 避坑：阿里云服务器选择中国香港/新加坡地域；本地部署确保网络可正常访问Discord；重启OpenClaw服务。

## 六、OpenClaw Skill扩展（进阶玩法，提升Discord机器人能力）
OpenClaw核心优势是Skill扩展（类似“应用商店”），通过安装Skill可让Discord机器人实现更多功能，如自动回复、信息查询、任务管理等。
1. **安装Skill（以新闻查询Skill为例）**：
```bash
# 安装新闻查询Skill
clawhub install kenxcomp/ai-news-collectors
# 重启服务生效
openclaw gateway restart
```
2. **使用Skill**：在Discord中@机器人，发送指令：`@OpenClaw AI 查询今日科技新闻`，机器人将自动返回新闻内容。
3. **Skill管理命令**：
```bash
# 查看已安装Skill
clawhub list
# 更新所有Skill
clawhub update --all
# 卸载Skill
clawhub uninstall kenxcomp/ai-news-collectors
```

## 七、2026年常见问题解答（全场景覆盖，新手无忧）
### （一）部署类问题
1. **问题**：阿里云部署后，Web控制台无法访问，提示“连接超时”
   - **解决方案**：检查18789端口是否放通；服务器地域是否为中国香港/新加坡；重启OpenClaw服务：`openclaw gateway restart`；清除浏览器缓存重试。
2. **问题**：本地部署时，执行安装命令提示“网络超时”
   - **解决方案**：配置国内npm镜像：`npm config set registry https://registry.npmmirror.com`；重新执行安装命令。
3. **问题**：OpenClaw服务启动失败，提示“端口被占用”
   - **解决方案**：修改默认端口（如18790），编辑`openclaw.json`中`gateway.port`，重启服务；或关闭占用18789端口的程序。

### （二）Discord接入类问题
1. **问题**：Discord机器人加入服务器，但@无响应
   - **解决方案**：开启Message Content Intent；核对Bot Token；重启OpenClaw服务；检查机器人权限是否足够。
2. **问题**：机器人回复缓慢，或频繁断开连接
   - **解决方案**：升级阿里云服务器配置（2核4G及以上）；降低大模型`maxTokens`；选择网络更稳定的地域；重启服务。

### （三）大模型配置类问题
1. **问题**：千问API调用失败，提示“账号欠费”
   - **解决方案**：登录阿里云百炼平台，充值或领取免费额度；核对API凭证是否正确。
2. **问题**：Coding Plan免费API无响应，提示“请求频繁”
   - **解决方案**：降低消息发送频率；等待额度刷新；切换为千问API。

### （四）通用问题
1. **问题**：如何查看OpenClaw日志（排查问题）
   - **解决方案**：执行`openclaw logs --follow`，实时查看服务日志，定位错误原因。
2. **问题**：如何更新OpenClaw至最新版本
   - **解决方案**：执行`npm update -g openclaw@latest`，重启服务：`openclaw gateway restart`。
3. **问题**：如何备份OpenClaw配置
   - **解决方案**：复制配置文件：`cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw-backup.json`（阿里云/MacOS/Linux）；Windows系统手动复制`C:\Users\你的用户名\.openclaw\openclaw.json`。

## 八、总结
2026年，阿里云轻量服务器部署OpenClaw接入Discord是新手搭建AI机器人的最优路径——成本低、操作简单、稳定性强，从部署到接入仅需30分钟，搭配千问或Coding Plan免费API，即可拥有专属AI助手。

本文完整覆盖**阿里云部署、本地部署、大模型配置、Discord接入、Skill扩展、避坑指南、常见问题**全流程，所有代码命令可直接复制执行，零基础用户无需编程基础，严格按照步骤操作即可一次成功。建议新手优先选择阿里云轻量服务器（中国香港/新加坡地域），搭配千问3.5-plus大模型，从基础聊天功能入手，逐步安装Skill扩展能力，让Discord机器人成为个人/团队的高效AI助手。