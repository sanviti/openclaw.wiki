OpenClaw（Clawdbot）作为开源AI智能体框架，能通过自然语言指令完成自动化任务，而Telegram是全球流行的即时通讯工具，两者结合可打造跨平台的专属AI助手。本文基于2026年最新稳定版，从阿里云轻量服务器购买到Telegram机器人接入，再到新手避坑指南，全程图文并茂、代码可直接复制，助力零基础用户快速搭建AI助手，实现24小时在线响应、远程控制等功能。
![OpenClawo.png](https://ucc.alicdn.com/pic/developer-ecology/iidbzrbfmouzu_4b1acea5d606485ab5d51e99623ecee7.png)

---

## 一、核心原理与准备工作
### 1.1 核心原理
OpenClaw采用“网关+插件”架构，Telegram作为通信渠道，通过Bot API与OpenClaw网关建立连接，实现消息收发与指令执行的闭环。核心流程：
1. 用户在Telegram发送消息→Telegram Bot API转发→OpenClaw网关接收；
2. 网关解析指令→调用AI模型生成响应→通过Bot API返回至Telegram；
3. 支持执行系统命令、调用工具、生成内容等复杂操作。
4. **阿里云部署 OpenClaw 只需两步，全网最简单，步骤流程 [访问阿里云OpenClaw一键部署专题页面](https://www.aliyun.com/activity/ecs/clawdbot?userCode=t1dwdo7u)** 了解。
![OpenClaw部署教程图1.png](https://ucc.alicdn.com/pic/developer-ecology/ofdyrecz6ygoa_c102dde74ffc4799b425d7812df61de9.png)

### 1.2 准备清单
| 资源类型 | 具体要求 | 获取渠道 |
|----------|----------|----------|
| 阿里云轻量服务器 | 2vCPU+2GiB内存+40GiB ESSD（最低），推荐2核4GiB | 阿里云官网（轻量应用服务器专区） |
| Telegram账号 | 已注册并登录，可访问BotFather | Telegram官网或移动端APP |
| 百炼API-Key | 用于调用阿里云千问大模型 | 阿里云百炼平台（bailian.aliyun.com） |
| 基础工具 | SSH客户端（本地部署用）、浏览器 | Windows用PowerShell，Mac/Linux用终端 |

### 1.3 风险提示
- OpenClaw权限较高，可执行系统命令，严禁共享API-Key或Telegram机器人给他人，防止恶意操作；
- 阿里云轻量服务器需放通必要端口，避免开放过多端口导致安全风险；
- 遵守Telegram使用条款，不用于违规用途，防止机器人被封禁。

---

## 二、新手零基础阿里云部署OpenClaw简单步骤及避坑指南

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

### 2.1 购买阿里云轻量服务器（5分钟完成）
1. 登录阿里云官网，进入“轻量应用服务器”购买页面；
2. 配置选择（新手推荐）：
   - 地域：国内用户选华东1（杭州）/华北2（北京），海外用户选中国香港/新加坡（免备案）；
   - 镜像：应用镜像→选择“OpenClaw v2026.2.20（Telegram适配版）”；
   - 配置：2vCPU+2GiB内存+40GiB ESSD（个人使用足够，最低2GiB内存）；
   - 购买时长：按需求选择，首年优惠力度大；
3. 支付完成后，等待服务器创建（约3分钟），记录公网IP。

### 2.2 服务器初始化与端口放行（关键步骤）
1. 登录阿里云轻量服务器控制台，找到刚创建的实例，点击“远程连接”→“Workbench远程连接”，输入密码登录；
2. 放行核心端口（必须操作，否则无法访问控制台与Telegram通信）：
```bash
# 放行OpenClaw管理端口（18789）和Telegram通信端口（443）
sudo iptables -A INPUT -p tcp --dport 18789 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
sudo iptables-save
```
3. 安全组配置（阿里云控制台操作）：
   - 进入实例→“防火墙”→“添加规则”；
   - 端口范围：18789、443；
   - 授权对象：0.0.0.0/0（允许所有IP访问，也可限制特定IP）；
4. 避坑点1：端口放行不完整导致无法访问控制台，必须同时配置系统防火墙和阿里云安全组，两者缺一不可。

### 2.3 安装与初始化OpenClaw（一键部署）
1. 连接服务器后，执行一键部署脚本（镜像已预装，仅需初始化）：
```bash
# 一键初始化OpenClaw
openclaw init --mode cloud --port 18789 --sandbox enable

# 启动网关服务
openclaw gateway start

# 设置开机自启
openclaw config set gateway.autoStart true
```
2. 初始化完成后，访问Web控制台：http://公网IP:18789（首次访问需设置管理员密码）；
3. 避坑点2：忘记设置开机自启，服务器重启后服务停止，需重新启动，执行`openclaw config set gateway.autoStart true`即可解决。

### 2.4 配置阿里云百炼大模型API（核心功能激活）
1. 登录阿里云百炼平台，完成实名认证；
2. 进入“Coding Plan”页面，开通免费服务，创建API-Key（以sk-sp-开头）；
3. 在OpenClaw控制台配置API：
```bash
# 配置百炼大模型
openclaw config set models.providers.bailian.apiKey "你的sk-sp-xxx"
openclaw config set models.providers.bailian.baseUrl "https://coding.dashscope.aliyuncs.com/v1"

# 重启网关生效
openclaw gateway restart
```
4. 测试模型调用：
```bash
openclaw chat --prompt "介绍一下OpenClaw的核心功能"
```
返回正常响应表示配置成功；
5. 避坑点3：API-Key错误导致模型调用失败，检查Key是否以sk-sp-开头，重新生成并配置，确保无空格或字符缺失。

---

## 三、Telegram机器人创建与接入OpenClaw（10分钟完成）
### 3.1 创建Telegram机器人并获取Bot Token
1. 打开Telegram，搜索“@BotFather”，发送“/newbot”；
2. 按提示输入机器人名称（如“OpenClaw-AI”）和用户名（必须以“_bot”结尾，如“OpenClaw_AI_Bot”）；
3. BotFather返回Bot Token（格式：123456789:ABCdefGHIjklMNOpqrsTUVwxyz），复制保存（仅显示一次）；
4. 可选配置（开启群聊权限）：
   - 发送“/setprivacy”给BotFather，选择机器人，发送“Disable”关闭隐私模式，支持群聊@触发；
5. 避坑点4：用户名未以“_bot”结尾导致创建失败，严格按照要求设置，否则无法获取Token。

### 3.2 安装Telegram插件并配置
1. 安装Telegram渠道插件：
```bash
# 安装插件
openclaw plugins install telegram-channel

# 验证安装
openclaw plugins list | grep telegram-channel
```
2. 配置Bot Token：
```bash
# 启用Telegram渠道
openclaw config set channels.telegram.enabled true

# 设置Token
openclaw config set channels.telegram.token "你的Bot Token"

# 重启网关生效
openclaw gateway restart
```
3. 避坑点5：插件安装失败，执行`openclaw plugins uninstall telegram-channel`后重新安装，确保网络可访问插件仓库。

### 3.3 配对激活与测试
1. 在Telegram中搜索创建的机器人，发送“/start”；
2. 获取配对码，在服务器执行：
```bash
openclaw pairing approve telegram "你的配对码"
```
3. 测试交互：在Telegram发送“/help”，机器人返回帮助信息表示接入成功；
4. 避坑点6：配对码过期导致激活失败，重新发送“/start”获取新配对码，及时执行approve命令。

---

## 四、OpenClaw核心功能测试与使用（基础+进阶）
### 4.1 基础功能测试
| 测试指令 | 预期结果 | 说明 |
|----------|----------|------|
| /start | 返回欢迎信息 | 验证机器人正常响应 |
| 查看服务器磁盘占用 | 返回磁盘分区、使用率等 | 验证系统命令执行 |
| 生成一篇关于AI的短文 | 生成结构清晰的短文 | 验证文本生成能力 |
| 列出当前目录文件 | 返回文件列表 | 验证文件操作能力 |

### 4.2 进阶功能：创建定时任务（示例）
1. 配置定时任务（每天10点发送天气提醒）：
```bash
# 创建任务
openclaw cron add --name weather-notify --schedule "0 10 * * *" --command "openclaw chat --prompt '查询北京今日天气并发送到Telegram'"

# 查看任务
openclaw cron list
```
2. 启动任务：
```bash
openclaw cron start --name weather-notify
```
3. 避坑点7：定时任务不执行，检查服务器时区是否正确，执行`timedatectl set-timezone Asia/Shanghai`设置为北京时间。

### 4.3 多渠道消息同步（可选）
配置Telegram与Web控制台消息同步：
```bash
openclaw config set bindings.telegram.sync true
openclaw gateway restart
```
在Telegram发送的消息会同步到Web控制台，方便管理。

---

## 五、常见问题解答（新手必看）
### 5.1 服务器部署问题
1. **无法访问Web控制台**：
   - 排查步骤：检查阿里云安全组和系统防火墙是否放行18789端口；执行`openclaw gateway status`查看服务状态；访问http://公网IP:18789，若提示连接超时，重启网关`openclaw gateway restart`；
2. **服务启动失败**：
   - 原因：内存不足，最低2GiB内存，添加swap：
```bash
fallocate -l 4G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

### 5.2 Telegram对接问题
1. **机器人无响应**：
   - 排查步骤：检查Bot Token是否正确；执行`openclaw channels status telegram --probe`验证渠道状态；在Telegram重新发送“/start”并配对；
2. **群聊中@机器人不回复**：
   - 原因：隐私模式未关闭，发送“/setprivacy”给BotFather，选择机器人发送“Disable”。

### 5.3 模型调用问题
1. **401授权错误**：
   - 解决方案：确认API-Key为百炼Coding Plan专属，重新生成并配置，检查服务是否开通；
2. **调用超时**：
   - 解决方案：检查网络连通性，阿里云部署放行443端口，本地部署确保可访问百炼API地址。

### 5.4 安全问题
1. **防止未授权访问**：
   - 设置控制台密码：`openclaw config set auth.password "你的密码"`；
   - 限制访问IP：`openclaw config set gateway.allowedIps "你的IP"`；
2. **定期更新**：
```bash
npm update -g openclaw
openclaw plugins update --all
```

---

## 六、优化建议与最佳实践
### 6.1 性能优化
- 合理配置资源：个人使用2核2GiB足够，多任务场景升级至2核4GiB；
- 清理日志：定期删除超过30天的日志，避免占用磁盘空间：
```bash
rm -rf ~/.openclaw/logs/*.log
```
- 启用缓存：减少重复模型调用，提升响应速度：
```bash
openclaw config set cache.enabled true
```

### 6.2 功能扩展
- 安装其他插件：支持飞书、钉钉等渠道，丰富交互方式；
- 编写自定义技能：通过Python/Node.js扩展功能，如自动化脚本、数据采集等；
- 接入本地设备：通过OpenClaw控制智能家居、远程电脑等（需配置网络穿透）。

### 6.3 运维建议
- 备份配置：定期备份`~/.openclaw/openclaw.json`文件，防止配置丢失；
- 监控服务状态：设置监控脚本，服务异常时自动重启：
```bash
cat > monitor.sh << 'EOF'
#!/bin/bash
if ! openclaw gateway status | grep -q "running"; then
    openclaw gateway restart
    echo "服务异常，已重启" >> ~/.openclaw/monitor.log
fi
EOF
chmod +x monitor.sh
crontab -e
# 添加一行：* * * * * /root/monitor.sh
```

---

## 七、总结
通过阿里云轻量服务器部署OpenClaw并接入Telegram，可快速打造专属AI助手，实现消息响应、系统控制、内容生成等功能。本文从零基础部署到避坑指南，覆盖全流程，所有代码可直接复制执行，新手也能轻松上手。需注意安全风险，保护API-Key和机器人Token，遵守相关规定，合理使用AI工具提升效率。