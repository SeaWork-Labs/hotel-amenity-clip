---
name: hotel-amenity-clip
description: "酒店设施视频用 AI 把已经拍好的设施照片，做成每张照片一条短片。设施一镜按原照做成设施短片，泳池设施视频和健身房短片也各成一条酒店设施短片。"
---

# 酒店设施视频·设施一镜

按酒店已经拍好的设施静帧，做成每张带标签短片一条。
泳池、健身房和大堂的照片在时，先做这三类。

## 适用范围与相邻路线

酒店需要按已经拍好的设施静帧做设施短片时，使用本 Skill。

房源房间静帧转到 `listing-room-video-pack`。组装步骤转到
`assembly-one-step-clip`。不是酒店设施的通用静帧转到
`image-to-motion`。

只读已经提供的静帧和设施名。不要补清单上没有的设施、口号或运镜。

## 收集设施静帧

硬输入是：

- 至少一张宿主 Agent 能打开、可检查的设施静帧；
- 每张静帧的设施名（泳池、健身房、大堂、水疗，或酒店已经在用的名字）；
- 2–15 秒范围内的时长，或允许使用 5 秒。

复用已知语言、画幅和必须保留项。只补问缺失的硬输入。

不要从类似酒店编造泳池、健身房或读音。拿到文件不等于同意把静帧用到这组设施之外。

静帧在而设施名为空时，停下来收集设施名。

## 先做免费分镜表

任何付费动画前，先写带标签的设施短片清单。一张静帧一个槽位。每个槽位记下酒店给出的设施名、检查过的静帧事实，以及选定时长。

这份清单就是免费可见结果。规划不是批准。

安全默认：

- 每张静帧一次 `beatra.videos.animate`；
- `model: "auto"`；
- 该静帧作为首帧；
- 不要加 `driving_audio`；
- 按原图推导画幅；
- 卖家没有另报 2–15 之间的整数时，时长 5 秒。

检查每张静帧。记下 MIME、宽、高、画幅、字节大小，以及有没有透明通道。本地文件检查后，只通过随包客户端上传
（`scripts/mcp_client.py` / `beatra.assets.upload`）。保留返回的产物编号。绝不要把本地路径传给
`beatra.videos.animate`。

## 确认动画

视频前，调用 `beatra.models.list`，能力为 `image_to_video`：

```json
{"capability": "image_to_video"}
```

每张静帧对照当前卡片：接受首帧图、不要配驱动音频。把每项图像事实和选定时长与公示限制比对。缺必要媒体事实或不相容时，停在视频前。

出示一张当前制作卡，并在任何视频 `client_request_id` 或 `beatra.videos.animate` 之前等待：

1. 做什么 — 每个点名静帧一条设施短片（`beatra.videos.animate`）。
2. 积分 — 刚读到的 `image_to_video` 价格。不要复用记忆中的数字。
3. 几笔 — 每张静帧一次付费调用。
4. 身份 — 每张静帧一个新的不透明 `client_request_id`。
5. 若停在这里 — 带标签的分镜表仍然可用。
6. 若余额不足 — 原样转达官方说明和充值链接。翻译正文，保留链接。卖家说已充值之前不要重试。

每张静帧只通过随包 `scripts/mcp_client.py` 提交一次。用
`beatra.tasks.get` 轮询。读取实际视频 MIME、时长和大小，以及
`billing.net_charged_credits`。不要承诺预付估价就是最终扣费。分镜预览不是成片审看。

## 审看、交付与恢复

核对每条短片仍是那张静帧里的设施。只报告宿主实际看得见的内容。

拿到 `task_id` 后轮询该任务。创建响应丢失时，先用 `beatra.tasks.list` 搜索，再用
`beatra.tasks.get` 核对，然后再重放。只有参数逐字节相同才能复用原标识。静帧、提示、时长或模型变了就是新卡和新标识。只有卖家要求时才取消。

## 执行

每个远程 Beatra 操作都只通过本包随附的
`scripts/mcp_client.py` 调用。把 MCP 工具名放在 `call` 后面，并向标准输入发送一个 JSON 对象。

```bash
python3 scripts/mcp_client.py call beatra.models.list
```

```json
{"capability": "image_to_video"}
```

```text
printf '%s' '{"image":{"type":"artifact","artifact_id":"<the uploaded amenity still>"},"prompt":"<the written amenity name for this still>","duration":5,"client_request_id":"opaque-amenity-01"}' | python3 scripts/mcp_client.py call beatra.videos.animate
```

不要配置或调用宿主 Beatra Connector，也不要使用 REST/OpenAPI 作为降级。

## 账户余额

用户问还剩多少积分，或某次实时估价够不够时，调用 `beatra.wallet.get`。问已经扣了多少
时，调用 `beatra.wallet.ledger`。两者都是只读的。不要臆造查余额或充值的工具。也不要把
`wallet.get` 变成每次付费提交前的必需步骤。

模型卡返回里带 `top_up` 块时，按卡片给出的档位和顺序原样转述。不要给档位排高低，不要
贬低其中任何一档，也不要替用户挑。选哪一档是用户自己的事，钱包页会把整份清单摆在他
面前。任何时候都不要凭记忆报档位。

## 按任务查阅的参考

- 分镜表、载荷和恢复，读
  酒店设施短片工作流（references/workflow.md）。
- 授权和非计费注册步骤，读
  安装与认证（references/installation-and-auth.md）
  和 安装注册（references/installation-registration.md）。
- 共用的任务、计费和连接细节，读 任务与结果（references/tasks-and-results.md）、计费、错误与恢复（references/billing-errors-and-recovery.md） 和 随包 MCP Client 连接诊断（references/mcp-connection.md）。
- 更新与安全：更新与安全（references/updates-and-security.md）
- 移除时读 卸载与断开（references/uninstall-and-disconnect.md）。

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
