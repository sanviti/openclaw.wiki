阿里云轻量应用服务器为OpenClaw提供预装镜像与一键部署能力，无需手动配置依赖环境，是新手快速搭建稳定AI助手的最优选择。本文从部署准备、轻量服务器实例创建、OpenClaw基础配置、Slack接入、阿里云百炼免费大模型API配置到常见问题解答，全程覆盖，所有命令可直接复制执行，助力零基础用户快速搭建OpenClaw服务并接入Slack，实现消息自动回复、指令执行等功能。
![OpenClawo.png](https://ucc.alicdn.com/pic/developer-ecology/iidbzrbfmouzu_4b1acea5d606485ab5d51e99623ecee7.png)

---

## 一、部署前核心准备
### 1.1 账号与实名认证
- **[注册阿里云账号](https://www.aliyun.com/?userCode=t1dwdo7u)** 并完成实名认证（个人用户可通过身份证刷脸验证或支付宝授权快速完成）。
- 确保账号状态正常，无欠费记录，新用户可享有轻量服务器试用权益及百炼免费额度。

### 1.2 服务器与地域选择
- 推荐选择轻量应用服务器，基础配置为2vCPU+4GiB内存+40GB ESSD系统盘。
- 地域优先选择中国香港、美国弗吉尼亚等免备案且网络稳定的海外地域（Slack对接需稳定外网环境）。

### 1.3 工具与凭证准备
- SSH工具（如FinalShell、Xshell）用于远程连接服务器。
- 已注册并正常使用的Slack账号（需创建Workspace并完成验证）。
- 阿里云百炼Coding Plan API-Key（用于大模型调用，免费额度满足日常需求）。

---

## 二、新手零基础阿里云上部署OpenClaw(Clawdbot)简单步骤及避坑指南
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

### 2.1 轻量服务器实例创建
1. 登录阿里云控制台，在顶部搜索框输入“轻量应用服务器”，进入轻量应用服务器购买页面。
2. 镜像选择：在“应用镜像”中搜索并选中“OpenClaw（原Clawdbot/Moltbot）”。
3. 基础配置：
    - 地域选择海外免备案地域（如新加坡、美国弗吉尼亚）。
    - 配置选择2vCPU+4GiB内存+40GB ESSD系统盘。
    - 购买时长根据需求选择，年付更优惠。
4. 点击“立即购买”，完成支付后等待实例创建完成（约3-5分钟）。

### 2.2 端口放行与安全组配置
1. 实例创建完成后，进入详情页“安全防护→防火墙”。
2. 点击“一键放通”，自动放行18789（OpenClaw默认端口）、80、443端口。
3. 若未显示“一键放通”，手动添加TCP规则，端口范围18789，授权对象0.0.0.0/0。

### 2.3 远程连接与服务验证
1. 远程连接服务器：通过SSH工具或WebShell登录服务器，输入以下命令验证OpenClaw服务状态：
    ```bash
    openclaw gateway status
    ```
    显示“running”即为服务正常运行。
2. 初始化配置：执行以下命令完成基础配置并安装后台守护进程：
    ```bash
    stty rows 40 cols 120
    openclaw onboard --install-daemon
    ```
    Onboarding mode选择QuickStart，Model/auth provider选择Skip for now（后续单独配置）。
3. 访问OpenClaw控制台：在浏览器中输入“http://服务器公网IP:18789”，进入OpenClaw控制台，确认服务正常访问。

### 2.4 避坑指南
1. 地域选择错误：务必选择海外地域，否则可能导致Slack对接失败。
2. 安全组端口未放行：确保端口18789已放行，否则无法访问控制台和对接Slack。
3. 实例规格过低：低于2vCPU+4GiB内存可能导致服务运行缓慢或崩溃。
4. 网络不稳定：选择网络稳定的地域，避免因网络波动导致部署失败或服务中断。

---

## 三、OpenClaw接入Slack详细操作
### 3.1 对接前置准备
1. 确保OpenClaw服务正常运行（执行`openclaw gateway status`，显示running）。
2. 确保服务器可正常访问外网（用于对接Slack服务器）。
3. 准备一个已注册并正常使用的Slack账号（需创建Workspace并完成验证）。
4. 打开OpenClaw控制台，确认API配置已生效（执行`openclaw model test`，显示调用成功）。

### 3.2 Slack App创建与配置
1. 登录Slack API平台（https://api.slack.com/apps），点击“Create New App”，选择“From scratch”，填写App名称（如“OpenClaw-Bot”），选择要关联的Slack Workspace，点击“Create App”。
2. 开启Socket Mode（推荐新手选择，无需配置公网回调）：
    ```bash
    # 开启Socket Mode
    1. 在Slack App详情页，左侧菜单点击“Socket Mode”，打开“Enable Socket Mode”。
    2. 点击“Generate Token and Scopes”，输入Token名称（如“OpenClaw-App-Token”），勾选“connections:write”权限，点击“Generate”，复制生成的App Token（格式为xapp-xxx），保存至记事本。
    ```
3. 配置Bot权限：
    - 左侧菜单点击“OAuth & Permissions”，在“Bot Token Scopes”中添加以下核心权限：
        - `app_mentions:read`（允许读取@提及消息）
        - `channels:history`（允许读取频道历史消息）
        - `groups:history`（允许读取私有频道历史消息）
        - `im:history`（允许读取私聊历史消息）
        - `chat:write`（允许发送消息）
        - `files:write`（允许上传并发送文件）
    - 点击“Install to Workspace”，授权后，页面会生成Bot Token（格式为xoxb-xxx），点击“Copy”保存至记事本。
4. 订阅Bot事件：
    - 左侧菜单点击“Event Subscriptions”，开启“Enable Events”，在“Bot Events”中添加以下事件：
        - `app_mention`（@提及事件）
        - `message.channels`（频道消息事件）
        - `message.groups`（私有频道消息事件）
        - `message.im`（私聊消息事件）
    - 点击“Save Changes”，完成事件订阅。

### 3.3 OpenClaw Slack插件配置
1. 配置Slack Token：
    ```bash
    openclaw config set channels.slack.enabled true
    openclaw config set channels.slack.appToken "你的Slack App Token（xapp-xxx）"
    openclaw config set channels.slack.botToken "你的Slack Bot Token（xoxb-xxx）"
    ```
2. 启用Slack通道并设置连接模式：
    ```bash
    openclaw config set channels.slack.connectionMode websocket
    ```
3. 重启OpenClaw网关使配置生效：
    ```bash
    openclaw gateway restart
    ```

### 3.4 配对验证与消息测试
1. 配对验证：向Slack机器人发送任意消息，复制机器人回复的最后一行指令（格式：`openclaw pairing approve slack [代码]`），在终端执行该指令。
2. 消息测试：从Slack客户端向机器人发送私信或在频道中@机器人发送消息，OpenClaw应能正常接收并回复消息。

### 3.5 避坑指南
1. Socket Mode未开启：务必开启Socket Mode，否则无法建立连接。
2. 权限配置不足：确保添加所有核心权限，否则可能导致消息接收不到或发送失败。
3. Token错误：确保App Token和Bot Token正确无误，格式分别为xapp-xxx和xoxb-xxx。
4. 配对未完成：未完成配对的用户无法向机器人发送消息，需执行配对指令完成验证。

---

## 四、阿里云百炼Coding Plan免费大模型API配置
### 4.1 获取API Key
1. **[访问登录阿里云百炼大模型服务平台](https://bailian.console.aliyun.com?userCode=t1dwdo7u)**，进入Coding Plan套餐页面，生成专属API Key（以sk-sp-开头），该密钥为Coding Plan专用，不可与通用密钥混用。
2. 复制并保存API Key，妥善保管（仅显示一次）。

### 4.2 配置文件写入
编辑`~/.openclaw/openclaw.json`，添加以下配置：
```json
{
  "models": {
    "mode": "merge",
    "providers": {
      "bailian": {
        "baseUrl": "https://coding.dashscope.aliyuncs.com/v1",
        "apiKey": "你的sk-sp-xxx",
        "api": "openai-completions",
        "models": [
          {
            "id": "qwen3.5-plus",
            "name": "Qwen 3.5 Plus",
            "contextWindow": 1000000,
            "maxTokens": 65536
          }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "bailian/qwen3.5-plus"
      }
    }
  }
}
```

### 4.3 生效与测试
1. 重启OpenClaw网关使配置生效：
    ```bash
    openclaw gateway restart
    ```
2. 测试大模型调用：执行以下命令验证API配置是否成功：
    ```bash
    openclaw model test
    ```
    显示“调用成功”即为配置生效。

### 4.4 避坑指南
1. API Key错误：确保使用Coding Plan专属Key（sk-sp-开头），不可与通用密钥混用。
2. 配置文件格式错误：确保JSON格式正确，可使用在线JSON校验工具验证。
3. 网关未重启：配置修改后需重启网关，否则配置不生效。
4. 网络连接问题：确保服务器可正常访问阿里云百炼API地址，可通过`curl`命令测试：
    ```bash
    curl https://coding.dashscope.aliyuncs.com/v1
    ```

---

## 五、常用命令合集
### 5.1 OpenClaw网关管理
```bash
# 启动网关
openclaw gateway start
# 重启网关
openclaw gateway restart
# 查看网关状态
openclaw gateway status
# 停止网关
openclaw gateway stop
# 查看网关日志
openclaw logs --follow
```

### 5.2 Slack渠道管理
```bash
# 查看Slack接入状态
openclaw channels status slack
# 禁用Slack渠道
openclaw config set channels.slack.enabled false
openclaw gateway restart
# 启用Slack渠道
openclaw config set channels.slack.enabled true
openclaw gateway restart
# 重新配对Slack
openclaw pairing reset slack
```

### 5.3 大模型API配置与测试
```bash
# 测试大模型调用
openclaw model test
# 查看模型配置
openclaw config get models
# 设置默认模型
openclaw config set agents.defaults.model.primary bailian/qwen3.5-plus
```

---

## 六、常见问题一站式解答
### 6.1 部署与服务问题
1. 轻量服务器部署失败：检查实例规格是否满足要求，地域是否选择正确，账号是否实名认证且无欠费。
2. OpenClaw服务无法启动：执行`openclaw doctor --fix`修复系统异常，或查看日志定位问题。
3. 控制台无法访问：检查安全组端口18789是否放行，服务器公网IP是否正确，网络是否正常。

### 6.2 Slack对接问题
1. Socket Mode未开启：务必开启Socket Mode，否则无法建立连接。
2. 权限配置不足：确保添加所有核心权限，否则可能导致消息接收不到或发送失败。
3. Token错误：确保App Token和Bot Token正确无误，格式分别为xapp-xxx和xoxb-xxx。
4. 配对未完成：未完成配对的用户无法向机器人发送消息，需执行配对指令完成验证。

### 6.3 大模型API问题
1. 401授权错误：使用Coding Plan专属Key（sk-sp-开头），检查API Key无空格、无缺失。
2. 模型调用超时：检查网络连通性，确认服务器可访问阿里云百炼API地址，重启网关重试。
3. 模型调用失败：检查配置文件中模型ID是否正确，上下文窗口和最大Token数是否符合模型要求。

### 6.4 系统与权限问题
1. 本地无法保存文件：检查目录权限，Windows使用英文路径，Mac/Linux赋权：`chmod -R 755 ~/.openclaw`。
2. 命令执行权限不足：使用`sudo`提升权限，或确保当前用户为管理员用户。
3. 依赖组件缺失：执行`openclaw doctor --fix`自动修复依赖问题。

---

## 七、最佳实践方案
1. **日常轻任务**：使用本地轻量模型（如Qwen 2.5 1.5B）日常兜底，速度快、占用低。
2. **复杂任务**：自动切换至阿里云百炼免费大模型（如Qwen 3.5 Plus）处理复杂任务。
3. **隐私文件**：绝对使用本地模型，确保数据不出本地设备。
4. **外出/远程**：通过阿里云部署的OpenClaw服务，随时访问AI助手。
5. **定期清理**：删除不常用模型和插件，释放存储空间。
6. **配置备份**：定期备份`~/.openclaw/openclaw.json`配置文件，避免配置丢失。

---

## 八、总结
阿里云轻量应用服务器一键部署OpenClaw，配合Slack接入与阿里云百炼免费大模型API配置，可快速搭建稳定、高效、安全的AI助手环境。遵循本文步骤，零基础用户可在30分钟内完成从部署到使用的全流程，无需复杂配置，所有命令可直接复制执行。通过本地与云端模型的灵活切换，兼顾成本、隐私与性能，满足日常任务与复杂场景的多样化需求。