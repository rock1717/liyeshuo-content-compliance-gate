# 合并来源与许可证

本技能创建于 2026-12-02，合并以下三个来源的流程与资源。

## 1. 本地内容合规门禁

- 原技能：`social-content-compliance`
- 本地路径：`C:\Users\Administrator\.codex\skills\social-content-compliance`
- 合并内容：制作前暂停与授权规则、四平台基础审查、风险等级、证据规则和报告结构。
- 本技能中的新入口、固定门禁、审批失效规则和发布边界是在原流程基础上的整合。

## 2. self-media-compliance-review

- 仓库：https://github.com/JuneYaooo/self-media-compliance-review
- 作者：JuneYaooo
- 导入提交：`8121d4835fabafc36e4a8bb7bc7c8cf73b293d79`
- 提交时间：2026-10-12T17:00:17Z
- 许可证：MIT，见 `references/upstream-june/LICENSE`
- 导入内容：平台参考、案例、规则来源、视频证据工具、Schema 和原始 Skill 指引，位于 `references/upstream-june/`。
- 导入方式：保持原始相对目录结构，未修改第三方规则正文。

该来源聚合的平台规则不等于平台官方实时规则。其 `SOURCES.md` 记录的最后一次集中核验时间为 2026-08-11；高风险发布前应重新核对官方页面。

## 3. social-auto-upload

- 仓库：https://github.com/dreammis/social-auto-upload
- 作者：dreammis 及其贡献者
- 导入提交：`ea113097bd14956975129f0008ecccd221d02218`
- 提交时间：2026-11-27T03:07:42Z
- 仓库许可证：MIT，见 `integrations/social-auto-upload/LICENSE`
- 平台 Skill 许可：相关 Skill frontmatter 标记为 MIT-0
- 导入内容：跨平台入口、抖音、小红书、快手、视频号发布 Skill，以及安装和 CLI 文档，位于 `integrations/social-auto-upload/`。

本次只合并发布 Skill 和说明，没有把整个 `social-auto-upload` Python 项目及其运行依赖打包进本 Skill。实际发布前仍需按 `integrations/social-auto-upload/docs/install.md` 安装并提供 `sau` 命令。

## 使用原则

- 第三方规则用于结构化风险预检，最终以目标平台当前官方规则为准。
- 发布自动化依赖用户自己的登录态和平台网页。页面改版、风控、Cookie 失效和平台条款变化都可能导致失败。
- 不得删除、遮蔽或改写来源与许可证来冒充原创。
