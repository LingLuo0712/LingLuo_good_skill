# Codex Cloud 开工前能力确认

- 先确认实际工具和已加载 Skill。账号启用不等于当前 Cloud 任务已加载；用户本地安装也不等于云端可访问。缺能力先区分是插件、依赖、凭据、还是必须由用户操作。
- 用官方文档或插件仓库核对可见的版本和能力。不要一股脑复制不同插件的 `skills/.`：可能覆盖同名入口，打断相对资源引用，或者遗漏浏览器、MCP、外部应用等依赖。仅在独立目录验证特定公开 Skill，保留它的目录结构、引用和许可证。
- 需要跨项目长期使用时，用 [可复用私有 Codex Cloud 环境](https://learn.chatgpt.com/docs/environments/cloud-environments)。具体项目最稳的是仓库根目录 [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)。首次配置后，从干净的 Cloud 任务验证这两件事：能读到目标规则，以及所需插件真的出现在当前任务。不要把这俩当一回事。
- 报告实际用的运行环境、版本、测试和限制。只有离线 CPU 图时，不声称浏览器、GPU、手机和高画质帧率已通过。

