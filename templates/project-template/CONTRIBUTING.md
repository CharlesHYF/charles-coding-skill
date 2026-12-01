# 贡献指南

## 分支策略
- `main`：稳定分支，禁止直接推送，只接受通过合并条件检查的 PR
- `agents/feature/<描述>`：AI 辅助开发的工作分支，AI 只能提交到此命名空间
- 功能分支（人工）：`feature/<描述>`，由项目负责人创建和管理

## AI 协作边界
- AI 助手只能在 `agents/` 开头的分支上生成代码和提交
- 禁止 AI 直接推送到 `main`；AI 可以发起、审查与合并 Pull Request
- AI 合并必须满足合并条件：CI 全绿、未参与编写的 agent 完成独立验证并附实跑证据；`main` 的 ruleset 把 `ci` 与 `independent-verification` 设为 required checks，未通过的合并由 GitHub 拒绝
- 仓库无法配置 ruleset 时（例如免费账号的私有仓库），AI 只发起 PR，由项目负责人合并

## 提交规范
- 遵循 Conventional Commits，例如：
  - `feat: add user login API`
  - `fix: resolve null pointer in order service`
  - `docs: update API documentation`
- author 与 committer 为提交者本人的 git 身份(`git config user.name` / `user.email`)，禁止 AI 身份与任何 AI 联合署名

## 代码审查要点
- 检查注释是否完整（文件头注释、函数注释）
- 是否启用了代码格式化工具
- 测试覆盖率是否达标（Python ≥80%）
- 安全相关：SQL 参数化、输入校验等

## 本地开发
- 使用 Docker Compose 启动依赖服务
- 各语言环境按技能说明书（SKILLS.md）配置