## 一、前言
OpenClaw（社区昵称“小龙虾”，曾用名Clawdbot、Moltbot）是2026年主流的开源AI智能体执行框架，最大特点是**能听懂自然语言、完成真实任务**，可自动处理文件、执行代码、联网检索、收发消息、运行自动化流程，不再局限于单纯对话。对于零基础用户，最稳定、最简单的方式就是使用阿里云轻量应用服务器+官方预置镜像，搭配百炼平台提供的免费大模型额度，全程零代码、10分钟内即可拥有一台7×24小时在线的AI数字员工。
![OpenClawo.png](https://ucc.alicdn.com/pic/developer-ecology/iidbzrbfmouzu_4b1acea5d606485ab5d51e99623ecee7.png)

本文严格保留阿里云轻量服务器一键部署、百炼API Key配置、Web UI访问、新手常见问题等核心内容，不改变原意，同时补充**完整可复制命令、本地Windows11/MacOS/Linux部署流程、免费大模型对接、详细避坑指南**，真正做到新手照抄就能成功。**阿里云部署 OpenClaw 只需两步，全网最简单，步骤流程 [访问阿里云OpenClaw一键部署专题页面](https://www.aliyun.com/activity/ecs/clawdbot?userCode=t1dwdo7u)** 了解。
![OpenClaw部署教程图1.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_c102dde74ffc4799b425d7812df61de9.png)

## 二、OpenClaw 核心介绍与部署前准备
### （一）OpenClaw 是什么
OpenClaw是一款开源、本地优先、支持任务执行的AI智能体系统。它不只是聊天工具，而是可以**独立完成操作**的自动化助手：整理文件、写代码、查信息、监控数据、回复消息、生成文档。它本身不提供模型能力，必须对接大模型API才能工作，因此部署分为两步：运行环境 + 模型配置。

### （二）部署前必备条件
1. 阿里云账号（**[注册阿里云账号](https://www.aliyun.com/?userCode=t1dwdo7u)**,完成实名认证）
2. 百炼平台API Key（**[访问登录阿里云百炼大模型服务平台](https://bailian.console.aliyun.com?userCode=t1dwdo7u)**,新用户有90天免费额度）
3. 浏览器（Chrome/Edge均可）
4. 无需编程基础、无需Linux基础

## 三、新手零基础：阿里云轻量服务器部署OpenClaw完整步骤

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

### 步骤1：进入OpenClaw专属部署页面
**[访问阿里云OpenClaw一键部署专题页面](https://www.aliyun.com/activity/ecs/clawdbot?userCode=t1dwdo7u)**，点击进入部署流程。

### 步骤2：创建轻量应用服务器实例（关键配置）
1. 镜像类型：必须选择 **应用镜像**
2. 镜像名称：**OpenClaw（Moltbot）预置镜像**（已预装Docker、Node.js、依赖环境）
3. 地域选择：**强烈推荐美国（弗吉尼亚）**
   内地地域除香港外，联网搜索功能会受限制，无法完整使用OpenClaw能力。
4. 实例规格：**2核2GB及以上**（低于2GB会直接崩溃、无法启动）
5. 系统盘：40GB高效云盘
6. 带宽：5Mbps
7. 设置root密码（务必记录）
8. 购买时长：新手建议1个月

提交订单并支付，等待5–10分钟，直到实例状态变为 **运行中**。

### 步骤3：放通防火墙端口（必须操作）
1. 进入实例详情页 → 切换到 **应用详情**
2. 找到 **端口放通** → 点击 **一键放通**
3. 系统自动放行18789端口（OpenClaw网页控制台端口）

也可以使用命令手动放行：
```bash
firewall-cmd --add-port=18789/tcp --permanent
firewall-cmd --reload
firewall-cmd --list-ports | grep 18789
```

### 步骤4：获取百炼API Key（AI大脑）
1. 登录阿里云百炼大模型平台
2. 进入左侧 **密钥管理**
3. 点击 **创建API-Key**
4. **立即复制保存**（只显示一次）
5. 新用户自动获得90天免费额度

### 步骤5：一键配置API Key
1. 回到轻量应用服务器 **应用详情** 页面
2. 找到 **配置百炼API-Key** → 点击 **一键配置**
3. 粘贴刚才保存的API Key
4. 选择服务器所在地域（如美国弗吉尼亚）
5. 点击 **初始化**

命令行等效配置：
```bash
docker exec -it openclaw bash
openclaw config set models.providers.bailian.apiKey sk-你的API密钥
openclaw config set models.providers.bailian.baseUrl https://dashscope.aliyuncs.com/compatible-mode/v1
openclaw config set models.default.model qwen3-max
openclaw gateway restart
exit
```

### 步骤6：获取访问地址并登录
1. 在应用详情页找到 **访问Web UI面板**
2. 点击 **执行命令**，生成带Token的访问链接
3. 复制链接，在浏览器中打开
4. 直接进入OpenClaw控制台，无需额外登录

至此，阿里云部署完成。

## 四、本地全平台部署OpenClaw（Windows11/MacOS/Linux）
如果你不想购买服务器，也可以在本地电脑运行。

### （一）Windows11 部署（管理员PowerShell）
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
访问：`http://localhost:18789`

### （二）MacOS 部署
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

### （三）Linux（Ubuntu/Debian）部署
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
### （一）阿里云千问大模型配置（推荐）
```bash
docker exec -it openclaw bash
openclaw config set models.providers.bailian.baseUrl https://dashscope.aliyuncs.com/compatible-mode/v1
openclaw config set models.providers.bailian.apiKey sk-你的密钥
openclaw config set models.default.model qwen3-max
openclaw gateway restart
exit
```

### （二）免费Coding Plan API配置（零成本备用）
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

## 六、OpenClaw 基础使用与技能安装
### （一）常用技能一键安装
```bash
docker exec -it openclaw bash
openclaw plugins install file-manager
openclaw plugins install web-search
openclaw plugins install code-interpreter
openclaw plugins install doc-parser
openclaw plugins install scheduler

openclaw skills enable --all
openclaw skills reload
exit
```

### （二）常用运维命令
```bash
# 查看状态
openclaw gateway status

# 重启服务
openclaw gateway restart

# 查看日志
openclaw logs -f

# 系统修复
openclaw doctor --fix

# 清理缓存
openclaw cache clean
```

## 七、新手必看：阿里云部署避坑指南（90%的人都踩过）
### 坑1：选择内地地域 → 联网搜索不可用
- 问题：无法搜索、无法访问外部信息
- 原因：内地网络出站限制
- 解决：必须选 **美国（弗吉尼亚）/中国香港/新加坡**

### 坑2：镜像选错 → 部署失败
- 问题：选了系统镜像（Ubuntu/CentOS）
- 后果：需要手动装环境，极复杂
- 解决：必须选 **应用镜像 → OpenClaw**

### 坑3：内存低于2GB → 直接崩溃
- 问题：启动失败、自动重启、卡顿
- 原因：OpenClaw最低要求2GB内存
- 解决：至少 **2核2GB**

### 坑4：API Key填错/地域不匹配 → 模型调用失败
- 问题：AI不回复、提示认证失败
- 解决：
  1. 重新复制API Key
  2. 选择和服务器一致的地域
  3. 检查百炼账号是否有可用额度

### 坑5：端口未放行 → 无法打开Web UI
- 问题：浏览器无法访问
- 解决：
  1. 在应用详情点 **一键放通**
  2. 或手动放行18789端口

### 坑6：使用AccessKey ID而非API Key
- 问题：永远认证失败
- 解决：必须使用 **百炼平台的API-Key**，不是阿里云账号密钥

### 坑7：关闭服务器后无法访问
- 问题：服务器停机、到期未续费
- 解决：保持实例运行中，续费或开启自动续费

## 八、新手高频常见问题解答（FAQ）
### 1. Web UI 打不开怎么办？
- 检查端口18789是否放行
- 检查实例是否运行中
- 检查IP与端口是否正确
- 关闭本地防火墙再试

### 2. 模型调用失败、AI不回复？
- 检查API Key是否正确
- 检查地域是否匹配
- 检查百炼额度是否用尽
- 重启网关：`openclaw gateway restart`

### 3. 为什么联网搜索不能用？
- 90%是因为选了**内地地域**
- 更换为美国/香港/新加坡地域即可解决

### 4. 运行卡顿、经常掉线？
- 内存不足，升级到2核4GB
- 关闭不必要的插件
- 清理缓存：`openclaw cache clean`

### 5. 重启服务器后服务消失？
- 未设置自启动
- 执行：`docker update --restart=always openclaw`

### 6. 如何升级OpenClaw版本？
```bash
docker pull openclaw/openclaw:2026.3.26
docker stop openclaw
docker rm openclaw
# 重新使用带挂载目录的命令启动
```

### 7. 本地部署与阿里云有什么区别？
- 本地：免费、数据隐私、关机即停
- 阿里云：7×24小时在线、公网访问、稳定

## 九、OpenClaw 适合的真实使用场景
1. 文件自动分类、整理、重命名
2. 自动检索信息、总结网页、写文档
3. 代码生成、解释、调试
4. 每日自动汇总资讯、数据监控
5. 社群自动回复、客服助手
6. 定时任务、报表生成、消息推送

## 十、总结
2026年OpenClaw已经非常成熟，阿里云轻量应用服务器提供的**一键镜像部署**是目前最简单、最稳定的方案，真正做到零基础、零代码、10分钟上线。搭配百炼免费大模型，个人用户可以零成本体验完整AI智能体能力。

全文覆盖：阿里云完整部署流程、本地三系统部署、模型API配置、技能安装、运维命令、避坑指南、常见问题解答，所有命令均可直接复制，新手照做即可成功。只要避开地域、镜像、内存、API Key四大坑，就能稳定运行一台属于自己的24小时在线AI数字员工。