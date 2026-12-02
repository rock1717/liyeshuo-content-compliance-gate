# Dreammis 发布交接

仅在用户明确要求发布，且待发布版本已经通过制作前置门禁时使用。

## 发布前条件

- 发布文件、标题、封面、正文、字幕和话题均属于已审核版本。
- `Medium`、`High` 或 `待核验` 项已经按规定获得用户对当前版本的明确同意。
- 没有未解决的 `Blocker`。
- 用户已指定平台、账号别名、可见范围和发布时间。
- 不自动公开。用户只要求“制作视频”时，不进入发布步骤。

## 平台入口

| 平台 | 发布 Skill |
| --- | --- |
| 抖音 | `skills/douyin-upload/UPSTREAM_SKILL.md` |
| 小红书 | `skills/xiaohongshu-upload/UPSTREAM_SKILL.md` |
| 快手 | `skills/kuaishou-upload/UPSTREAM_SKILL.md` |
| 微信视频号 | `skills/tencent-upload/UPSTREAM_SKILL.md` |
| 多平台总入口 | `skills/social-auto-upload/UPSTREAM_SKILL.md` |

先检查当前环境能否调用 `sau`：

```bash
sau --help
```

如果不可用，读取 `docs/install.md`，向用户说明需要安装的上游项目及依赖，获得授权后再安装。发布命令会立即发布或定时发布；只填写不发布的需求不要调用发布命令。

## 安全要求

- 登录必须由用户本人扫码或完成验证，不伪造 Cookie、不绕过验证码、不绕过访问控制。
- 不读取、打印、上传或提交 Cookie、令牌、二维码登录凭据和账号安全信息。
- 不在用户未指定账号时猜测默认账号。
- CLI 未返回可确认成功状态时，报告“结果待确认”，不宣称已发布。
- 发布失败时先保留错误和页面状态，不做高频重试或批量绕过式操作。
