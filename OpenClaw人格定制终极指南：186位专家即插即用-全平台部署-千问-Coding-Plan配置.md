## 一、前言
OpenClaw（社区昵称“小龙虾”）的核心能力，由`workspace`目录下三大配置文件共同定义：`SOUL.md`人格内核、`IDENTITY.md`身份名片、`AGENTS.md`能力边界。这三份文件决定了AI的专业方向、沟通风格、工作流与行为准则。手动编写不仅耗时，且难以达到专业水准。
![OpenClawo.png](https://ucc.alicdn.com/pic/developer-ecology/iidbzrbfmouzu_4b1acea5d606485ab5d51e99623ecee7.png)
目前开源社区已整理**186个开箱即用的AI专家人格**，覆盖工程、设计、营销、电商、开发、学术、游戏、金融等16大领域，每个专家均包含完整的`SOUL.md`/`IDENTITY.md`/`AGENTS.md`配置包，可直接替换生效。

本文完整保留人格替换逻辑、多Agent独立工作区机制、186类专家分类清单，不改变原意，同时新增**2026阿里云轻量服务器零基础部署**、**Windows11/MacOS/Linux本地全流程**、**阿里云千问API配置**、**免费Coding Plan大模型对接**，并提供可直接复制的命令、避坑要点与常见问题解答，真正做到新手照做即可完成。**阿里云部署 OpenClaw 只需两步，全网最简单，步骤流程 [访问阿里云OpenClaw一键部署专题页面](https://www.aliyun.com/activity/ecs/clawdbot?userCode=t1dwdo7u)** 了解。
![OpenClaw部署教程图1.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_c102dde74ffc4799b425d7812df61de9.png)

## 二、186个AI专家人格核心逻辑
### （一）三大核心文件作用
1. **SOUL.md**
人格宪法：定义性格、语气、原则、红线、思考方式、输出风格。
2. **IDENTITY.md**
身份名片：姓名、定位、形象、职责、擅长领域、沟通调性。
3. **AGENTS.md**
能力清单：可执行任务、工具权限、工作流、技能范围、协作规则。

### （二）人格使用规则
- 单Agent环境：**一次只能启用一个专家人格**，直接覆盖主工作区。
- 多Agent环境：每个子Agent可独立配置一个专家，互不干扰。
- 每个子Agent拥有独立`workspace-xxx`目录，文件完全隔离。
- 替换后必须**重启网关**才能生效。

### （三）186个专家分类一览
- 工程部（27）：前端/后端/AI/DevOps/安全/嵌入式/IoT/小程序等
- 设计部（8）：UI/UX/品牌/视觉/提示词工程师等
- 营销部（33）：小红书/抖音/微信/B站/快手/电商/跨境/私域等
- 付费媒体部（7）、销售部（8）、金融部（3）、HR（2）、法务（2）
- 供应链（3）、产品部（5）、项目管理（6）、测试部（9）、支持部（8）
- 专项部（29）、空间计算（6）、游戏开发（20）、学术部（6）

## 三、2026阿里云轻量服务器部署OpenClaw（零基础最简）
### 步骤1：创建实例
1. 登录阿里云控制台，进入**轻量应用服务器**
2. 镜像选择：**应用镜像 → OpenClaw 2026稳定版**
3. 地域：中国香港 / 新加坡 / 美国弗吉尼亚
4. 配置：2核2GB、40GB云盘、5Mbps带宽
5. 设置root密码，记录公网IP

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

### 步骤2：放行18789端口
```bash
firewall-cmd --add-port=18789/tcp --permanent
firewall-cmd --reload
firewall-cmd --list-ports | grep 18789
systemctl status docker
```

### 步骤3：初始化与启动
```bash
docker exec -it openclaw bash
openclaw init --full
openclaw --version
exit
docker update --restart=always openclaw
docker restart openclaw
```

### 步骤4：访问控制台
```
http://你的公网IP:18789
```

## 四、本地全平台部署OpenClaw（Windows11/MacOS/Linux）
### （一）Windows11（管理员PowerShell）
```powershell
wsl --install
wsl --set-default-version 2
docker pull openclaw/openclaw:2026.3.26
mkdir -p $HOME/OpenClaw/{config,skills,logs,memory,workspace}

docker run -d `
--name openclaw `
--restart always `
-p 18789:18789 `
-v $HOME/OpenClaw/config:/app/config `
-v $HOME/OpenClaw/skills:/app/skills `
-v $HOME/OpenClaw/logs:/app/logs `
-v $HOME/OpenClaw/memory:/app/memory `
-v $HOME/OpenClaw/workspace:/app/workspace `
-e TZ=Asia/Shanghai `
openclaw/openclaw:2026.3.26

docker exec -it openclaw bash
openclaw init --full
exit
```

### （二）MacOS
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install docker node@22
open /Applications/Docker.app

docker pull openclaw/openclaw:2026.3.26
mkdir -p ~/OpenClaw/{config,skills,logs,memory,workspace}

docker run -d \
--name openclaw \
--restart always \
-p 18789:18789 \
-v ~/OpenClaw/config:/app/config \
-v ~/OpenClaw/skills:/app/skills \
-v ~/OpenClaw/logs:/app/logs \
-v ~/OpenClaw/memory:/app/memory \
-v ~/OpenClaw/workspace:/app/workspace \
-e TZ=Asia/Shanghai \
openclaw/openclaw:2026.3.26

docker exec -it openclaw bash
openclaw init --full
exit
```

### （三）Linux（Ubuntu/Debian）
```bash
sudo apt update
curl -fsSL https://get.docker.com | bash
sudo systemctl start docker
sudo systemctl enable docker

sudo mkdir -p /opt/openclaw/{config,skills,logs,memory,workspace}
sudo chmod -R 777 /opt/openclaw

sudo docker pull openclaw/openclaw:2026.3.26

sudo docker run -d \
--name openclaw \
--restart always \
-p 18789:18789 \
-v /opt/openclaw/config:/app/config \
-v /opt/openclaw/skills:/app/skills \
-v /opt/openclaw/logs:/app/logs \
-v /opt/openclaw/memory:/app/memory \
-v /opt/openclaw/workspace:/app/workspace \
-e TZ=Asia/Shanghai \
openclaw/openclaw:2026.3.26
```

## 五、大模型API配置（阿里云千问 + 免费Coding Plan）
### （一）阿里云千问配置
```bash
docker exec -it openclaw bash
openclaw config set models.providers.bailian.baseUrl https://dashscope.aliyuncs.com/compatible-mode/v1
openclaw config set models.providers.bailian.apiKey sk-你的API密钥
openclaw config set models.default.model qwen3-max
openclaw gateway restart
exit
```

### （二）免费Coding Plan配置
```bash
docker exec -it openclaw bash
nano /app/config/model.config.yaml
```

写入：
```yaml
coding_plan:
  enable: true
  model: coding-free
  api_key: 你的免费API Key
  baseUrl: https://api.codingplan.ai/v1
  timeout: 30
  maxConcurrent: 5
```

```bash
openclaw gateway restart
exit
```

## 六、186个专家人格一键安装（单Agent+多Agent）
### （一）获取人格包
下载已整理好的中文命名186人格包，解压得到**按专业分类的文件夹**，每个文件夹内含：
- AGENTS.md
- IDENTITY.md
- SOUL.md

### （二）单Agent替换（主Agent）
1. 进入主工作区目录
- Windows：`C:\Users\用户名\.openclaw\workspace`
- Mac：`~/.openclaw/workspace`
- Linux：`/opt/openclaw/workspace`
- 阿里云容器：`/app/workspace`

2. 选择一个专家文件夹，复制**三个文件**，覆盖原文件

3. 重启网关生效
```bash
openclaw gateway restart
```

### （三）多Agent独立人格配置（推荐）
#### 1. 创建子Agent（命令）
```bash
openclaw agents add frontend --workspace ~/.openclaw/workspace-frontend
openclaw agents add designer --workspace ~/.openclaw/workspace-designer
openclaw agents add marketer --workspace ~/.openclaw/workspace-marketer
```

#### 2. 为每个Agent单独替换人格
将对应专家的三个文件放入：
- `workspace-frontend`
- `workspace-designer`
- `workspace-marketer`

#### 3. 重启网关
```bash
openclaw gateway restart
```

#### 4. 查看Agent列表
```bash
openclaw agents list
```

## 七、人格替换常用命令
```bash
# 进入容器（阿里云）
docker exec -it openclaw bash

# 查看工作区路径
openclaw config get workspace

# 创建子Agent
openclaw agents add 名称 --workspace 路径

# 查看所有Agent
openclaw agents list

# 重启网关（必执行）
openclaw gateway restart

# 查看运行状态
openclaw gateway status

# 查看实时日志
openclaw logs -f
```

## 八、新手必看：人格替换避坑指南
1. **一次只能用一个人格**
多个人格混用会导致逻辑冲突、行为异常。

2. **必须替换全部3个文件**
只替换1-2个会导致人格不完整、能力缺失、语气混乱。

3. **多Agent≠同时开启所有人格**
每个Agent独立运行，互不干扰，可按需切换。

4. **替换后必须重启网关**
不重启不会生效，是最常见错误。

5. **备份原有文件**
替换前先备份默认的3个文件，方便恢复。

6. **不要修改文件内部结构**
直接覆盖即可，手动修改易导致格式错误。

## 九、阿里云部署避坑指南
1. 必须选**应用镜像**，不能选系统镜像
2. 18789端口必须放行
3. 内存≥2GB，否则频繁崩溃
4. 地域优先香港/新加坡/美国，保证联网能力
5. 设置容器自启，避免重启后失效
6. API Key使用百炼平台，而非账号密钥

## 十、本地部署避坑指南
1. Windows必须用**管理员PowerShell**
2. Mac需先启动Docker再部署
3. Linux命令加sudo提升权限
4. 关闭防火墙或放行端口
5. 数据目录完整挂载，防止配置丢失
6. 内存至少2GB才能流畅运行

## 十一、常见问题解答（FAQ）
### 1. 替换人格后AI无变化
- 未重启网关：`openclaw gateway restart`
- 文件放错目录：核对workspace路径
- 文件名错误：必须是AGENTS.md、IDENTITY.md、SOUL.md

### 2. 多Agent创建失败
- 工作区路径错误
- 权限不足
- 已存在同名Agent
解决：
```bash
openclaw agents delete 名称
openclaw agents add 新名称 --workspace 新路径
```

### 3. 人格专业能力不生效
- 模型配置错误，无法理解复杂指令
- 未安装对应技能插件
- 重启网关即可

### 4. 控制台无法访问
- 18789端口未放行
- 容器未运行
- 公网IP/localhost输入错误
- 防火墙拦截

### 5. 模型调用失败、无回复
- API Key错误/过期
- 免费额度用尽
- BaseURL填写错误
- 重启网关

### 6. 人格语气混乱、前后矛盾
- 只替换了部分文件
- 多个人格文件混合覆盖
- 重新完整覆盖三个文件并重启

## 十二、186个专家人格典型使用场景
### 工程部
- 前端开发者：React/Vue/Angular开发、UI实现、性能优化
- 后端架构师：API设计、数据库、分布式系统
- AI工程师：模型开发、数据处理、部署上线
- 小程序开发者：微信小程序全栈开发

### 营销部
- 小红书运营：爆款笔记、种草文案、策略规划
- 抖音策略师：视频策划、直播带货、算法优化
- 微信公众号运营：内容创作、私域增长、裂变

### 设计部
- UI设计师：视觉、组件库、界面规范
- UX研究员：用户研究、可用性测试、体验优化

### 电商与跨境
- 电商运营：淘宝/天猫/拼多多/京东全平台
- 跨境电商：Amazon/Shopee/Lazada运营

### 游戏与学术
- 游戏开发：前端、后端、数值、系统设计
- 学术研究：论文、文献、实验、写作指导

## 十三、总结
186个AI专家人格让OpenClaw从通用助手，瞬间升级为垂直领域专业顾问，覆盖工作、学习、创作、开发、运营全场景。通过`SOUL.md`+`IDENTITY.md`+`AGENTS.md`一键替换，无需编写提示词，即可拥有稳定、专业、可落地的AI工作流。

单Agent适合快速切换角色，多Agent适合同时运行多位专家，实现AI团队协作。搭配阿里云7×24小时运行与免费大模型，可实现全天候专业AI服务。

本文完整覆盖人格原理、替换方法、阿里云/本地部署、模型配置、命令、避坑、FAQ，所有代码可直接复制，零基础用户也能快速打造专属专业AI团队。