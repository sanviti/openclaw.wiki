## 一、前言
OpenClaw（曾用名Clawdbot）是一款轻量化、可扩展的开源AI智能体执行框架，其核心价值在于通过**Skills（技能）** 实现从“对话交互”到“实操执行”的跨越，让AI真正具备文件管理、网页操作、定时任务、终端命令执行等真实世界能力。对于新手而言，阿里云无影云电脑提供了**零环境配置、一键部署、7×24小时稳定运行**的云端方案，本地部署则满足**隐私优先、离线可用、自定义扩展**的需求，两种方式均可无缝集成海量Skills，快速搭建专属全能AI助手。
![OpenClawo.png](https://ucc.alicdn.com/pic/developer-ecology/iidbzrbfmouzu_4b1acea5d606485ab5d51e99623ecee7.png)

本文聚焦**新手零基础场景**，完整覆盖**阿里云无影云电脑部署OpenClaw**、**本地（MacOS/Linux/Windows11）部署OpenClaw**、**Skills集成全流程**、核心代码命令与实战避坑指南，所有操作可直接复制执行，帮助新手快速解锁OpenClaw的技能生态，让AI从“聊天工具”升级为“数字助手”。**阿里云部署 OpenClaw 只需两步，全网最简单，步骤流程 [访问阿里云OpenClaw一键部署专题页面](https://www.aliyun.com/activity/ecs/clawdbot?userCode=t1dwdo7u)** 了解。
![OpenClaw部署教程图1.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_c102dde74ffc4799b425d7812df61de9.png)

## 二、部署前准备（新手必看）
### （一）账号与权限准备
1. **阿里云账号**：**[注册阿里云账号](https://www.aliyun.com/?userCode=t1dwdo7u)**并完成个人实名认证，开通无影云电脑服务，新用户可领取免费试用额度，满足测试需求。
2. **本地环境**：准备MacOS 12+、Linux（Ubuntu 20.04+）、Windows11系统设备，确保内存≥2GB（推荐4GB+）、存储≥40GB。
3. **工具准备**：浏览器（Chrome/Edge）、终端（MacOS/Linux）、PowerShell（Windows11，管理员身份）、记事本（记录公网IP、Token、API密钥）。
4. **Skills基础工具**：安装ClawHub（OpenClaw官方技能仓库），用于搜索、安装、管理所有Skills。

### （二）核心概念科普（新手入门）
- **OpenClaw**：AI智能体框架，负责模型调度、对话管理、技能加载与执行。
- **Skills（技能）**：模块化功能扩展，每个技能对应一个具体能力（如文件管理、天气查询、定时提醒），通过自然语言触发执行。
- **ClawHub**：OpenClaw的“应用商店”，提供数万种官方与社区Skills，支持一键安装与更新。
- **无影云电脑**：阿里云提供的云端桌面服务，预装OpenClaw专属镜像，无需本地配置，直接使用。

## 三、阿里云无影云电脑部署OpenClaw（新手极简步骤）
### 步骤1：创建无影云电脑实例（一键部署）
1. 登录阿里云控制台，**[访问阿里云无影云电脑OpenClaw一键部署专题页](https://www.aliyun.com/activity/wuying/wuyingmoltbot?userCode=t1dwdo7u)**。
2. **实例配置**：
   - 规格：选择**2核4GB内存+80GB系统盘**（最低稳定配置，满足Skills运行）。
   - 镜像：选择**OpenClaw（Clawdbot）专属镜像**（预装Node.js、Docker、OpenClaw核心程序）。
   - 地域：优先选择**华北2（北京）** 或**华东1（杭州）**（国内访问延迟最低）。
   - 购买时长：新手推荐**按量付费**（测试成本低），长期使用选包年包月。
3. 设置登录密码（务必牢记），确认订单并支付，等待3–5分钟，实例状态变为**运行中**。

![wy1.png](https://ucc.alicdn.com/pic/developer-ecology/nlif4noopnhig_38793d67942a4a7db688e01c4a0fca8d.png)
![wy2.png](https://ucc.alicdn.com/pic/developer-ecology/nlif4noopnhig_7a5cd26627ba449eb3b43b872290b6e5.png)

### 步骤2：连接无影云电脑并验证环境
1. 在实例管理页，点击**连接**→**网页版连接**，输入登录密码，进入无影云桌面。
2. 双击桌面**OpenClaw状态检测**快捷方式，自动验证Node.js、Docker、网络连通性，确保显示“服务正常”。
3. 打开终端，执行以下命令，生成管理员Token（访问Web控制台凭证）：

```bash
# 生成管理员Token（有效期24小时，复制保存）
openclaw token generate

# 启动OpenClaw网关服务（后台运行）
openclaw gateway start

# 查看服务状态（显示running即为成功）
openclaw gateway status
```
4. 访问Web控制台：在浏览器输入`http://localhost:18789/?token=你的Token`，进入OpenClaw管理后台。

### 步骤3：无影云电脑部署避坑（新手必看）
1. **坑点1：镜像选择错误，无OpenClaw环境**
   - 问题：创建实例时选择系统镜像（如Windows、Ubuntu），无OpenClaw程序
   - 解决方案：重置实例，选择**OpenClaw专属镜像**（镜像码：OpenClaw）。
2. **坑点2：服务未启动，无法访问控制台**
   - 问题：浏览器输入地址显示无法连接
   - 解决方案：执行`openclaw gateway start`启动服务，再执行`openclaw gateway status`验证。
3. **坑点3：Token过期，控制台登录失败**
   - 问题：Token有效期24小时，过期后无法登录
   - 解决方案：重新执行`openclaw token generate`生成新Token，更新访问地址。

#### 零基础部署 OpenClaw 喂饭级步骤流程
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


## 四、本地部署OpenClaw（MacOS/Linux/Windows11）
### （一）MacOS本地部署（流程最顺畅）

```bash
# 1. 安装Homebrew（已安装可跳过）
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 2. 安装Node.js 22+（必须）
brew install node@22

# 3. 配置npm国内镜像（加速安装）
npm config set registry https://registry.npmmirror.com

# 4. 全局安装OpenClaw
npm install -g openclaw@latest

# 5. 安装ClawHub（技能管理工具）
npm install -g clawhub

# 6. 初始化配置并安装守护进程（开机自启）
openclaw onboard --install-daemon

# 7. 启动服务
openclaw gateway start

# 8. 访问本地控制台：http://127.0.0.1:18789
```

### （二）Linux（Ubuntu/Debian）本地部署
```bash
# 1. 更新系统依赖
sudo apt update && sudo apt upgrade -y

# 2. 安装Node.js 22+
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# 3. 配置npm镜像
npm config set registry https://registry.npmmirror.com

# 4. 安装OpenClaw与ClawHub
npm install -g openclaw@latest clawhub

# 5. 初始化并启动服务
openclaw onboard --install-daemon
openclaw gateway start
```

### （三）Windows11本地部署（管理员权限）
```powershell
# 1. 以管理员身份打开PowerShell
# 2. 解除执行策略限制（允许脚本运行）
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned -Force

# 3. 安装Node.js 22+、Python 3.9、Git
winget install OpenJS.NodeJS.LTS --version 22.2.0
winget install Python.Python.3.9
winget install Git.Git

# 4. 配置npm镜像
npm config set registry https://registry.npmmirror.com

# 5. 安装OpenClaw与ClawHub
npm install -g openclaw@latest clawhub

# 6. 初始化并启动服务
openclaw onboard --install-daemon
openclaw gateway start
```

### （四）本地部署避坑指南
1. **坑点1：Node.js版本过低，安装失败**
   - 问题：提示“不支持的Node.js版本”
   - 解决方案：安装Node.js 22.0及以上版本，执行`node -v`验证。
2. **坑点2：Windows权限不足，脚本无法运行**
   - 问题：执行命令提示“权限拒绝”
   - 解决方案：右键PowerShell，选择“以管理员身份运行”。
3. **坑点3：守护进程未安装，重启后服务失效**
   - 问题：设备重启后，OpenClaw服务自动停止
   - 解决方案：执行`openclaw onboard --install-daemon`安装守护进程，实现开机自启。

## 五、OpenClaw集成Skills全流程（核心步骤）
### （一）安装ClawHub（技能管理必备）
ClawHub是OpenClaw官方技能仓库，所有Skills的搜索、安装、更新均通过它完成，新手必须先安装：
```bash
# 全局安装ClawHub（所有系统通用）
npm install -g clawhub

# 验证ClawHub安装成功
clawhub --version

# 查看ClawHub帮助文档
clawhub --help
```

### （二）搜索与安装Skills（三种方式，新手首选命令行）
#### 方式1：命令行安装（推荐，一键完成）
```bash
# 1. 搜索Skills（支持关键词/语义搜索）
clawhub search "文件管理"  # 搜索文件管理类技能
clawhub search "定时任务"  # 搜索定时任务类技能
clawhub search "网页自动化" # 搜索网页操作类技能

# 2. 安装高频基础Skills（新手必装5个地基技能）
clawhub install file-manager       # 文件管理（批量重命名、分类）
clawhub install agent-browser      # 网页自动化（打开网页、填写表单）
clawhub install brave-search       # 联网搜索（实时获取互联网信息）
clawhub install shell              # 终端命令执行（系统操作）
clawhub install cron-wake          # 定时任务（提醒、自动执行）

# 3. 安装自定义Skills（如邮件管理、钉钉集成）
clawhub install email-manager      # 邮件管理（收发、查看未读邮件）
clawhub install dingtalk-integration # 钉钉集成（群聊机器人）

# 4. 查看已安装Skills列表
clawhub list

# 5. 更新所有Skills到最新版本
clawhub update --all
```

#### 方式2：Web控制台安装（可视化操作）
1. 打开OpenClaw Web控制台，进入**技能市场**页面。
2. 搜索目标Skills（如`file-manager`），点击**安装**按钮。
3. 安装完成后，点击**配置**，按提示填写参数（如邮件服务器信息）。
4. 点击**保存**，重启服务生效。

#### 方式3：手动安装（自定义/私有技能）
```bash
# 1. 创建本地技能目录
mkdir -p ~/.openclaw/skills/my-custom-skill

# 2. 编写技能核心文件SKILL.md（必须）
nano ~/.openclaw/skills/my-custom-skill/SKILL.md
```
```markdown
---
name: my-custom-skill
description: 自定义技能示例，用于测试
user-invocable: true
disable-model-invocation: false
---
# 自定义技能
当用户发送“测试技能”时，返回：“自定义技能加载成功！”
```
```bash
# 3. 重启OpenClaw服务，加载新技能
openclaw gateway restart

# 4. 验证技能加载
clawhub list | grep my-custom-skill
```

### （三）配置Skills（以邮件管理为例）
部分Skills需要配置API密钥、服务器信息等参数，以`email-manager`为例：
```bash
# 1. 进入邮件技能配置目录
cd ~/.openclaw/skills/email-manager

# 2. 编辑配置文件（填写邮箱信息）
nano config.json
```
```json
{
  "imap": {
    "host": "imap.qq.com",
    "port": 993,
    "secure": true,
    "user": "你的QQ邮箱",
    "password": "邮箱授权码"
  },
  "smtp": {
    "host": "smtp.qq.com",
    "port": 465,
    "secure": true,
    "user": "你的QQ邮箱",
    "password": "邮箱授权码"
  }
}
```
```bash
# 3. 重启服务，配置生效
openclaw gateway restart

# 4. 测试邮件技能
openclaw chat "查看我的未读邮件，提取最近3封主题"
```

### （四）调用Skills（自然语言+命令行）
#### 1. 自然语言调用（新手首选）
在OpenClaw控制台直接发送指令，AI自动匹配并执行对应Skills：
- “帮我管理桌面文件，将所有图片移动到Pictures文件夹”（触发`file-manager`）
- “查询北京今日天气”（触发`weather`）
- “30分钟后提醒我开会”（触发`cron-wake`）
- “打开阿里云官网并截图”（触发`agent-browser`）

#### 2. 命令行直接调用（精准执行）
```bash
# 调用文件管理技能，批量重命名文件
openclaw skills run file-manager --action rename --path ~/Downloads --pattern "*.jpg" --new-name "photo-{index}.jpg"

# 调用定时技能，创建提醒
openclaw skills run cron-wake --time "2026-03-30 15:00" --message "提交周报"

# 调用网页技能，打开并截图
openclaw skills run agent-browser --action screenshot --url "https://www.aliyun.com"
```

### （五）Skills集成避坑指南
1. **坑点1：ClawHub未安装，无法搜索/安装Skills**
   - 问题：执行`clawhub`命令提示“command not found”
   - 解决方案：执行`npm install -g clawhub`全局安装。
2. **坑点2：技能安装后未重启，无法加载**
   - 问题：安装Skills后，AI无法识别指令
   - 解决方案：执行`openclaw gateway restart`重启服务，加载新技能。
3. **坑点3：技能配置错误，执行失败**
   - 问题：调用邮件技能提示“连接失败”
   - 解决方案：检查邮箱授权码、服务器地址、端口是否正确，确保开启IMAP/SMTP服务。
4. **坑点4：高权限技能未开启确认，存在安全风险**
   - 问题：`shell`技能可执行系统命令，未确认直接运行
   - 解决方案：在技能配置中开启`approval_required: true`，执行前需用户确认。

## 六、OpenClaw常用运维命令（新手必备）
```bash
# 查看OpenClaw版本
openclaw --version

# 查看网关服务状态
openclaw gateway status

# 重启网关服务（配置/技能修改后必执行）
openclaw gateway restart

# 停止网关服务
openclaw gateway stop

# 生成/刷新管理员Token
openclaw token generate

# 查看已安装Skills列表
clawhub list

# 搜索Skills
clawhub search "关键词"

# 安装Skills
clawhub install <技能名称>

# 更新所有Skills
clawhub update --all

# 卸载Skills
clawhub uninstall <技能名称>

# 查看实时日志（排查问题）
openclaw logs -f

# 检查配置完整性
openclaw doctor

# 重置OpenClaw配置（慎用，清除所有数据）
openclaw reset
```

## 七、常见问题解答（FAQ）
### 1. 无影云电脑与本地部署如何选择？
- **无影云电脑**：适合新手、无本地设备、需要7×24小时运行、追求便捷的用户，无需配置环境，直接使用。
- **本地部署**：适合隐私敏感、需要离线运行、自定义扩展、控制成本的用户，数据存储在本地设备。

### 2. 如何批量安装多个Skills？
```bash
# 批量安装基础技能包
clawhub install file-manager agent-browser brave-search shell cron-wake

# 从文件批量安装（创建skills.txt，每行一个技能名称）
clawhub install --file skills.txt
```

### 3. 如何创建自定义Skills？
1. 执行`clawhub create my-skill`，自动生成技能模板。
2. 编辑`SKILL.md`，定义技能名称、描述、触发指令与执行逻辑。
3. 编写`scripts/`目录下的执行脚本（Python/Node.js/Bash）。
4. 执行`openclaw gateway restart`加载技能。

### 4. 如何集成钉钉/飞书等IM工具？
```bash
# 安装钉钉集成技能
clawhub install dingtalk-integration

# 配置钉钉机器人Webhook URL
openclaw config set skills.dingtalk.webhook "https://oapi.dingtalk.com/robot/send?access_token=你的Token"

# 重启服务生效
openclaw gateway restart

# 测试：在钉钉群@机器人发送指令，AI自动回复
```

### 5. 如何备份与恢复Skills配置？
```bash
# 备份所有Skills与配置到本地
clawhub backup --path ~/openclaw-skills-backup.zip

# 恢复备份
clawhub restore --path ~/openclaw-skills-backup.zip

# 重启服务
openclaw gateway restart
```

## 八、总结
OpenClaw的核心价值在于**Skills生态**，通过阿里云无影云电脑或本地部署，新手可快速搭建AI智能体，并集成数万种技能，实现从“对话”到“实操”的全面升级。本文提供的**双部署流程**、**Skills集成全步骤**、**核心代码命令**与**实战避坑指南**，覆盖从环境搭建到技能调用的全环节，所有操作可直接复制执行，无需专业技术背景即可快速上手。

通过本文教程，新手可在15分钟内完成OpenClaw部署与Skills集成，解锁文件管理、网页自动化、定时任务、终端操作等真实世界能力，让AI成为24小时在线的数字助手。后续可进一步探索自定义Skills开发、多模型切换、多渠道集成，打造专属的全能AI服务，适配办公、学习、生活等全场景需求。