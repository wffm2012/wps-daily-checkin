# WPS 每日签到 Skill（wps-daily-checkin）

把「WPS 每日签到 + 任务中心做任务领奖励」整理成可复用的 Agent Skill：在 Windows 桌面版 WPS 上自动签到、逐项完成可做的任务、领取奖励，并在结束后自动清理生成的测试文件。

适用于支持 `SKILL.md` 且具备 Windows 桌面操作能力的 Agent 客户端。

## 特性

- 首次使用时询问并确认**上传文件所在文件夹**（PDF 转换 / 合并文档用），之后每次自动沿用
- 运行过程中可随时在对话里说「把上传文件位置改成 D:\xxx」，立即生效
- 严格遵守安全边界：不付费、不开通会员、不改用户文档，消费/充值/邀请类任务一律跳过
- 每次执行结束自动删除本次生成的测试文件（`001测试1_扫描版.pdf`、`PDF合并.pdf` 等），只保留原始文件

## 安装

把本仓库放到你的技能目录（不同客户端路径略有不同），例如：

```powershell
git clone https://github.com/wffm2012/wps-daily-checkin.git "<你的技能目录>\wps-daily-checkin"
```

没有 git 的话，点仓库右上角 Code → Download ZIP，解压后把 `wps-daily-checkin` 文件夹放进技能目录即可。

确认目录结构为：

```
wps-daily-checkin/
├── SKILL.md
└── references/
    ├── task-playbook.md
    └── troubleshooting.md
```

之后在对话里说「WPS 每日签到」「帮我做 WPS 每日任务」或输入 `/wps-daily-checkin` 即可触发。

## 首次使用

1. 准备一个文件夹，放两个 PDF：`001测试1.pdf`、`002测试2.pdf`（任意 PDF 改名即可，转换和合并都会用到）。
2. 触发技能后，Agent 会询问该文件夹的完整路径。
3. 回复路径后开始执行，配置会被记住，下次不再询问。

## 运行中修改上传位置

直接说：「把 WPS 签到的上传文件位置改成 `D:\我的文件\WPS签到`」。Agent 会校验路径并更新配置，下次执行即生效。

## 定时执行（可选）

用你的 Agent 的定时任务功能创建，建议：每天 9:00、12:05、16:00、18:05（Asia/Shanghai），再加一条「豆包打开后 5 分钟内若当天尚未执行则补执行」，任务内容写「执行 WPS 每日签到」。

## 注意

- 仅在本人已登录的 WPS 账号上使用，遵循 WPS 用户协议。
- 技能不会进行任何付费、开通会员或充值操作；遇到登录二维码需本人扫码。

## License

[MIT](LICENSE)
