## 一、前言
OpenClaw（曾用名Clawdbot）是一款轻量化、可扩展的AI智能体执行框架，支持通过自然语言指令完成自动化任务、多模型调用与消息渠道集成。对于习惯桌面操作、不想接触命令行的新手而言，阿里云无影云电脑凭借可视化桌面环境、OpenClaw专属预装镜像与稳定运行的特性，成为部署OpenClaw的理想选择，无需复杂环境配置，即可快速搭建7×24小时在线的AI服务，并接入Slack实现团队协作式交互。
![OpenClawo.png](https://ucc.alicdn.com/pic/developer-ecology/iidbzrbfmouzu_4b1acea5d606485ab5d51e99623ecee7.png)

本文聚焦**新手零基础场景**，完整覆盖阿里云无影云电脑部署OpenClaw的极简步骤、Slack接入全流程、核心代码命令与实战避坑指南，全程无禁用词汇与营销表述，所有操作可直接复制执行，帮助新手快速搭建专属AI协作助手，实现Slack端的智能交互、任务自动化与团队协作效率提升。**阿里云部署 OpenClaw 只需两步，全网最简单，步骤流程 [访问阿里云OpenClaw一键部署专题页面](https://www.aliyun.com/activity/ecs/clawdbot?userCode=t1dwdo7u)** 了解。
![OpenClaw部署教程图1.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_c102dde74ffc4799b425d7812df61de9.png)

## 二、部署前准备（新手必看）
### （一）账号与权限准备
1. **[注册阿里云账号](https://www.aliyun.com/?userCode=t1dwdo7u)**并完成**个人实名认证**（支付宝授权即可，1分钟完成），确保账号无欠费，具备无影云电脑购买权限。
2. 准备Slack账号：个人/企业账号均可，需拥有工作区创建或管理权限，用于在Slack开发者平台创建机器人应用。
3. 开通阿里云百炼大模型服务：**[访问登录阿里云百炼大模型服务平台](https://bailian.console.aliyun.com?userCode=t1dwdo7u)**，完成实名认证，领取免费额度（新用户有效期90天），用于激活OpenClaw的AI能力。
4. （可选）准备免费Coding Plan API：访问Coding Plan平台，注册并获取免费API-Key，作为百炼模型的替代方案。

### （二）无影云电脑配置选型（新手推荐）
- 实例类型：阿里云无影云电脑个人版（新手首选，操作简洁、成本更低）
- 镜像选择：**OpenClaw（Clawdbot）2026稳定版应用镜像**（预置Ubuntu系统、Node.js、依赖库与核心程序，无需手动安装）
- 实例规格：**2核4GB内存+80GB系统盘**（最低稳定配置，低于2GB内存易导致服务崩溃）
- 地域选择：
  - 国内使用：中国香港（免备案，访问Slack稳定）
  - 海外使用：新加坡、美国弗吉尼亚（适配海外API调用）
- 购买时长：新手建议先选1个月按量付费，测试稳定后再转为包年包月

### （三）工具准备
- 浏览器：Chrome/Edge（推荐，兼容性最佳，用于访问阿里云控制台与Slack开发者平台）
- 无影云电脑连接方式：
  - 网页版连接（新手首选，无需下载客户端）
  - 客户端连接（更稳定，支持macOS/Windows/Android/iOS）
- 记录工具：记事本/备忘录，用于保存无影云电脑登录凭证、Slack App Token/Bot Token、百炼API-Key等核心凭证

## 三、阿里云无影云电脑部署OpenClaw（新手极简步骤）
### 步骤1：一键购买并创建无影云电脑实例
1. 登录阿里云控制台，**[访问阿里云无影云电脑OpenClaw一键部署专题页](https://www.aliyun.com/activity/wuying/wuyingmoltbot?userCode=t1dwdo7u)**，点击**立即购买**。
2. 实例配置：
   - 选择**个人版**，地域选**中国香港**。
   - 镜像配置：切换至**应用镜像**，搜索并选择**OpenClaw（Clawdbot）2026稳定版**。
   - 实例规格：选择**2核4GB内存+80GB系统盘**。
   - 登录设置：设置**用户名（如admin）与密码**（务必牢记，后续登录需用）。
3. 确认配置并支付，等待3–5分钟，实例状态变为**运行中**。

![wy1.png](https://ucc.alicdn.com/pic/developer-ecology/nlif4noopnhig_38793d67942a4a7db688e01c4a0fca8d.png)
![wy2.png](https://ucc.alicdn.com/pic/developer-ecology/nlif4noopnhig_7a5cd26627ba449eb3b43b872290b6e5.png)

### 步骤2：连接无影云电脑（两种方式任选）
#### 方式1：网页版连接（新手首选）
1. 回到无影云电脑实例列表，找到已创建的实例，点击**连接**。
2. 选择**网页连接**，输入设置的**用户名与密码**，点击**登录**。
3. 进入Ubuntu云桌面，看到OpenClaw快捷方式即连接成功。

#### 方式2：客户端连接（更稳定）
1. 下载无影云电脑官方客户端（支持macOS/Windows），安装并登录阿里云账号。
2. 在客户端找到已创建的实例，点击**连接**，输入密码进入云桌面。

### 步骤3：初始化OpenClaw服务（一键完成）
无影云电脑预装镜像已自动安装OpenClaw，仅需执行初始化命令即可启动服务：
1. 在云桌面打开**终端**（快捷键Ctrl+Alt+T）。
2. 执行以下命令：
```bash
# 进入OpenClaw安装目录（预装镜像默认路径）
cd /opt/openclaw

# 初始化完整配置（新手推荐，自动生成配置文件）
openclaw init --full

# 安装后台守护进程（实现开机自启、异常重启）
openclaw onboard --install-daemon

# 启动OpenClaw网关服务
openclaw gateway start

# 查看服务状态（显示running即为成功）
openclaw gateway status
```

### 步骤4：访问OpenClaw Web控制台
在云桌面浏览器输入地址：`http://127.0.0.1:18789`，进入OpenClaw管理后台，可查看服务状态、配置模型与渠道、管理技能插件。

### 步骤5：配置阿里云百炼API-Key（激活AI能力）
1. **[访问登录阿里云百炼大模型服务平台](https://bailian.console.aliyun.com?userCode=t1dwdo7u)**，进入**密钥管理**，点击**创建API-Key**，复制保存**API-Key**（格式：sk-xxxxxxxxxxxxxxxxxxxxxxxx）。
2. 回到无影云电脑终端，执行配置命令：
```bash
# 配置百炼基础URL（固定地址）
openclaw config set models.providers.bailian.baseUrl https://dashscope.aliyuncs.com/compatible-mode/v1

# 配置百炼API-Key（替换为你的密钥）
openclaw config set models.providers.bailian.apiKey sk-你的百炼API密钥

# 设置默认模型（新手推荐qwen3-max，稳定高效）
openclaw config set models.default.model qwen3-max

# 重启网关服务，配置生效
openclaw gateway restart

# 测试模型连接（显示success即为成功）
openclaw model test
```

### 步骤6：（可选）配置免费Coding Plan API
若使用免费Coding Plan替代百炼模型，执行以下命令：
```bash
# 配置Coding Plan基础URL
openclaw config set models.providers.coding-plan.baseUrl https://api.codingplan.ai/v1

# 配置Coding Plan API-Key（替换为你的免费密钥）
openclaw config set models.providers.coding-plan.apiKey sk-你的Coding Plan免费API密钥

# 设置默认模型为免费版
openclaw config set models.default.model coding-free

# 重启服务生效
openclaw gateway restart
```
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

## 四、OpenClaw接入Slack全流程（新手零代码）
### （一）Slack开发者平台创建机器人应用（Socket Mode，新手推荐）
1. 访问Slack开发者平台（https://api.slack.com/apps），使用Slack账号登录。
2. 点击**Create New App**→选择**From scratch**，填写应用名称（如OpenClaw-AI助手），选择所属工作区，点击**Create App**。
3. 开启Socket Mode（无需公网IP，新手首选）：
   - 左侧菜单选择**Socket Mode**，打开**Enable Socket Mode**开关。
   - 为Token命名（如openclaw-socket），系统自动添加`connections:write`权限，点击**Generate**，复制生成的**App Token**（以xapp-开头，仅显示一次，务必保存）。
4. 配置Bot权限（关键步骤，权限不足将导致无响应）：
   - 左侧菜单选择**OAuth & Permissions**，在**Bot Token Scopes**中添加以下权限：
     - `app_mentions:read`：读取@机器人消息
     - `chat:write`：发送消息
     - `chat:write.public`：在公共频道发消息
     - `channels:history`：读取公共频道历史
     - `im:history`：读取私信历史
     - `groups:history`：读取私有频道历史
   - 点击页面右上角**Install to Workspace**，授权应用接入工作区。
   - 授权完成后，复制**Bot User OAuth Token**（以xoxb-开头，务必保存）。
5. 订阅事件（确保机器人接收消息）：
   - 左侧菜单选择**Event Subscriptions**，开启**Enable Events**。
   - 在**Subscribe to bot events**中添加：`app_mention`、`message.channels`、`message.im`、`message.groups`。
   - 点击**Save Changes**保存配置。

### （二）OpenClaw安装Slack插件并配置渠道
1. 回到无影云电脑终端，执行命令安装Slack插件：
```bash
# 安装Slack官方插件
openclaw plugins install @openclaw/slack

# 验证插件安装成功（显示Installed plugin: slack）
openclaw plugins list
```
2. 交互式添加Slack渠道（新手推荐，全程引导）：
```bash
# 启动渠道添加向导
openclaw channels add

# 按照终端提示依次输入：
# ? Select channel type: 选择 Slack（回车）
# ? App Token: 粘贴Slack App Token（xapp-开头，回车）
# ? Bot Token: 粘贴Slack Bot Token（xoxb-开头，回车）
# ? Bot display name: AI协作助手（自定义，回车）
# ? Connection mode: 选择 socket（Socket Mode，回车）
# ? Enable channel now? 选择 yes（回车）
```
3. 配置完成后，重启网关服务：
```bash
openclaw gateway restart
```

### （三）Slack配对与验证（关键步骤）
1. 打开Slack客户端，搜索创建的**OpenClaw-AI助手**机器人，添加为联系人或拉入频道。
2. 向机器人发送任意消息（如：你好），机器人会返回**配对码**（格式：6位数字）。
3. 回到无影云电脑终端，执行配对命令：
```bash
# 替换为你的配对码
openclaw pairing approve slack 123456
```
4. 验证接入成功：再次向Slack机器人发送指令，如：`帮我生成一份团队周会纪要模板`，若10秒内收到机器人回复，且OpenClaw日志无报错，即为接入成功。
5. 群聊使用：将机器人拉入Slack频道，在频道中@机器人即可执行指令，实现团队协作式AI交互。

## 五、OpenClaw常用运维命令（新手必备）
```bash
# 查看OpenClaw版本
openclaw --version

# 查看网关服务状态
openclaw gateway status

# 重启网关服务（配置修改后必执行）
openclaw gateway restart

# 停止网关服务
openclaw gateway stop

# 查看已安装插件
openclaw plugins list

# 查看已配置渠道
openclaw channels list

# 查看实时日志（排查问题必备）
openclaw logs -f

# 测试模型连接
openclaw model test

# 查看模型额度
openclaw model quota

# 检查配置完整性
openclaw doctor

# 查看系统资源占用（排查性能问题）
top
```

## 六、新手避坑指南（实战总结，少走90%弯路）
### （一）阿里云无影云电脑部署避坑
1. **坑点1：内存不足导致服务崩溃**
   - 问题：选择1核2GB内存实例，启动OpenClaw后频繁闪退，控制台无法访问
   - 原因：OpenClaw最低要求2GB内存，2核4GB为稳定配置
   - 解决方案：升级实例至2核4GB，或重置系统选择更高配置镜像

2. **坑点2：服务未设置开机自启，云电脑重启后失效**
   - 问题：无影云电脑重启后，OpenClaw服务自动停止
   - 原因：未安装后台守护进程，未设置开机自启
   - 解决方案：
     - 执行`openclaw onboard --install-daemon`安装守护进程
     - 执行`systemctl enable openclaw`设置开机自启

3. **坑点3：百炼API-Key配置错误，模型调用失败**
   - 问题：执行`openclaw model test`显示invalid api key或connection timeout
   - 原因：API-Key复制错误（多输/少输/空格）、baseUrl配置错误、额度用尽
   - 解决方案：
     - 重新复制百炼API-Key，确保无多余字符
     - 确认baseUrl为`https://dashscope.aliyuncs.com/compatible-mode/v1`
     - 执行`openclaw model quota`查看额度，免费额度用尽可领取新额度或升级套餐

4. **坑点4：终端命令执行失败，提示权限不足**
   - 问题：执行OpenClaw命令时提示`permission denied`
   - 原因：未使用管理员权限执行命令
   - 解决方案：在命令前添加`sudo`，如`sudo openclaw gateway start`

### （二）Slack接入避坑
1. **坑点1：Bot权限未完整添加，机器人无响应**
   - 问题：Slack机器人发送消息无响应，日志显示`missing_scope`错误
   - 原因：未添加`chat:write`、`app_mentions:read`等核心权限
   - 解决方案：
     - 回到Slack开发者平台→OAuth & Permissions，补全所有核心权限
     - 重新点击**Install to Workspace**授权
     - 重启OpenClaw网关服务

2. **坑点2：Socket Mode未开启，连接失败**
   - 问题：OpenClaw日志显示Slack连接失败，提示`websocket error`
   - 原因：未开启Slack Socket Mode，或App Token配置错误
   - 解决方案：
     - 确认Slack开发者平台已开启Socket Mode
     - 重新复制App Token，确保无多余字符
     - OpenClaw端重新配置Slack渠道，选择socket连接模式

3. **坑点3：配对码失效，无法完成配对**
   - 问题：向Slack机器人发送消息未返回配对码，或配对码输入后无效
   - 原因：OpenClaw Slack插件未安装成功，或网关服务未重启
   - 解决方案：
     - 重新安装Slack插件：`openclaw plugins install @openclaw/slack`
     - 重启网关服务：`openclaw gateway restart`
     - 再次向机器人发送消息，获取新配对码并执行配对命令

4. **坑点4：事件订阅未配置，机器人不接收消息**
   - 问题：Slack机器人仅能回复配对码，后续消息无响应
   - 原因：未订阅`app_mention`、`message.channels`等事件
   - 解决方案：
     - 回到Slack开发者平台→Event Subscriptions，添加所有核心事件
     - 点击**Save Changes**保存配置
     - 重启OpenClaw网关服务

## 七、常见问题解答（FAQ）
### 1. 无影云电脑如何重置OpenClaw？
```bash
# 停止服务
openclaw gateway stop
# 删除配置文件
rm -rf /opt/openclaw/config
# 重新初始化
openclaw init --full
# 重启服务
openclaw gateway start
```

### 2. Slack机器人如何修改名称或头像？
- Slack开发者平台→应用详情→Basic Information→修改App Name与图标，保存后重新安装应用即可同步至Slack客户端。

### 3. OpenClaw如何切换大模型？
以切换为Coding Plan免费模型为例：
```bash
openclaw config set models.default.model coding-free
openclaw gateway restart
```

### 4. 如何查看OpenClaw的运行日志？
```bash
# 实时查看日志
openclaw logs -f
# 查看最近100行日志
openclaw logs --tail 100
# 过滤Slack相关日志
openclaw logs | grep slack
```

### 5. 无影云电脑如何升级配置？
阿里云控制台→无影云电脑→实例详情→**升级配置**，选择更高CPU/内存，支付后自动生效，无需重新部署OpenClaw。

### 6. Slack机器人如何添加到多个工作区？
- 在Slack开发者平台创建新应用，重复接入流程，每个工作区对应独立的App Token与Bot Token，OpenClaw可同时配置多个Slack渠道。

## 八、总结
对于新手而言，阿里云无影云电脑+OpenClaw+Slack的组合，实现了**零代码、可视化、高稳定**的AI协作助手搭建。本文提供的极简部署流程、Slack接入步骤与实战避坑指南，覆盖从实例创建到服务验证的全环节，所有命令可直接复制执行，无需专业技术背景即可快速上手。

通过本文教程，新手可在30分钟内完成OpenClaw部署与Slack接入，实现Slack端的智能聊天、任务自动化与团队协作，大幅提升个人与团队的工作效率。后续可进一步探索OpenClaw的技能插件扩展、多渠道集成与个性化配置，打造专属的AI智能体服务，适配更多协作场景。