# 鸿鸿小私厨开发约定

## 工程边界

- `wechat/` 是微信开发者工具的项目根目录，内部的 `miniprogram/` 和 `cloudfunctions/` 分别存放页面和云函数。小程序专用说明见 [wechat/CLAUDE.md](wechat/CLAUDE.md)。
- `web/` 是独立的自托管应用。React 前端在 `frontend/`，Express 和 SQLite 在 `backend/`，Docker 构建上下文为 `web/`。
- 两端分别构建和部署。修改一端时不要引入对另一端目录、依赖或服务的运行时引用。

## 修改功能

改动点菜、库存、膳谱权限、食记等共同功能时，先检查两端的页面和数据处理逻辑。共用功能保持操作顺序、名称、视觉风格与业务规则一致。平台专属改动注明适用范围。

修改导入或导出时，保留旧版 JSON 的识别字段。使用脱敏样本验证分类、菜品、份量、照片和食记，核对同名菜品处理与目标膳谱。两个版本不会自动同步数据。

## 验证和交付

- 在根目录运行 `npm --prefix wechat test`。涉及界面时，在微信开发者工具中导入 `wechat/` 验证，测试环境与家庭数据分开。
- Web 两端分别执行 `npm --prefix web/backend ci` 与 `npm --prefix web/frontend ci`，再执行 `npm --prefix web/backend test` 和 `npm --prefix web/frontend run build`。
- 调整部署路径时同步维护对应版本的 README、AI_DEPLOY、启动脚本和备份路径。汇报实际运行的测试、已有失败和未验证项。
- 真实 AppID、云环境配置、密钥、数据库、备份和家庭照片留在本地。提交前检查暂存区，确保 `wechat/project.config.json` 仍使用 AppID 占位符。
