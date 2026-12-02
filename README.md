# 立业说内容合规审核

面向 Codex、Claude Code 等 Agent 的短视频制作前置合规门禁。拟发布到抖音、小红书、快手或微信视频号的内容，会在写代码、渲染、剪辑或调用视频生成工具前先经过一次风险审核。

## 门禁规则

- 未发现违规，或只有低风险优化建议：直接进入制作。
- 发现中风险、高风险、明确违规或无法确认的问题：先暂停，说明问题和改法，等待用户明确同意审核过的具体版本。
- 明确违法、严重危害公共安全、严重侵权或涉及未成年人性化的内容，不因用户同意而制作。
- 内容发生实质变化后重新审核，之前的同意不会沿用。
- 制作视频不等于授权发布，只有用户明确要求时才进入发布流程。

## 能力范围

- 抖音、小红书、快手、微信视频号的平台规则与风险差异
- 标题、正文、口播、字幕、封面、视频画面、评论引导和商品页审核
- 广告宣称、行业资质、版权、商标、肖像、隐私和导流风险
- 本地视频抽帧、音轨、字幕和证据包生成
- 带货商品一致性、千川低质素材及高风险行业专项
- Dreammis `social-auto-upload` 的四个平台发布入口
- 结构化风险报告和机器可读 Schema

## 安装

将仓库克隆到 Codex 技能目录：

```bash
git clone https://github.com/rock1717/liyeshuo-content-compliance-gate.git \
  ~/.codex/skills/liyeshuo-content-compliance-gate
```

Windows PowerShell：

```powershell
git clone `
  https://github.com/rock1717/liyeshuo-content-compliance-gate.git `
  "$env:USERPROFILE\.codex\skills\liyeshuo-content-compliance-gate"
```

安装完成后新开一个 Codex 对话，使用：

```text
使用 $liyeshuo-content-compliance-gate
```

也可以让 Codex 通过 `$skill-installer` 安装本仓库。

## 固定门禁

要让某个项目强制使用该技能，把下面内容加入项目的 `AGENTS.md`：

```markdown
## 视频制作前的合规门禁

- 生成拟发布到抖音、小红书、快手或微信视频号的视频前，固定使用
  `$liyeshuo-content-compliance-gate` 审核策划、脚本、分镜和素材。
- 中高风险、明确违规或无法确认时，先暂停并提示用户，
  获得用户对指定版本的明确同意后再制作。
- 未发现违规时直接制作。
- 制作视频不等于授权发布，只有用户明确要求时才进入发布流程。
```

## 视频证据工具

完整视频抽帧需要本机安装 `ffmpeg` 和 `ffprobe`：

```bash
python references/upstream-june/tools/analyze_video.py \
  --video /absolute/path/video.mp4 \
  --output-dir /absolute/path/evidence-package \
  --platform douyin \
  --text-file /absolute/path/caption.txt
```

## 发布依赖

本仓库包含 Dreammis 发布 Skill 和安装说明，但不包含完整的 `social-auto-upload` Python 运行时。实际发布前需要：

1. 按 `integrations/social-auto-upload/docs/install.md` 安装上游项目。
2. 确认 `sau` 命令可用。
3. 由用户本人完成平台扫码或验证码验证。

不要提交 Cookie、账号令牌、二维码登录凭据或其他敏感信息。

## 来源与许可证

- 平台规则和视频证据工具来自 [JuneYaooo/self-media-compliance-review](https://github.com/JuneYaooo/self-media-compliance-review)，MIT。
- 发布 Skill 和 CLI 文档来自 [dreammis/social-auto-upload](https://github.com/dreammis/social-auto-upload)，MIT / MIT-0。
- 合并来源、提交版本和许可证位置见 [references/PROVENANCE.md](references/PROVENANCE.md)。

本项目是发布前风险控制工具，不替代平台官方审核、法律意见或资质认证，也不保证过审、流量或账号安全。
