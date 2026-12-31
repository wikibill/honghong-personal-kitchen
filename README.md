# 鸿鸿小私厨

一家人共用一本膳谱。想吃什么就点菜，采购时合并食材，开饭后把照片和评价留在食记里。

**[Web 自托管版](web/README.md)　·　[微信小程序版](wechat/README.md)**

## 选一个适合家里的版本

| | Web 版 | 微信小程序版 |
| --- | --- | --- |
| 家人怎么打开 | 浏览器访问，也可以添加到手机主屏幕 | 通过微信打开小程序体验版 |
| 需要准备 | 一台可运行 Docker 或 Node.js 的服务器 | 小程序 AppID、微信开发者工具、云开发环境 |
| 数据存在哪里 | 自有服务器的 SQLite 和照片目录 | 微信云数据库和云存储 |
| 工程入口 | [web/](web/) | [wechat/](wechat/) |
| 部署说明 | [Linux 与 Docker](web/AI_DEPLOY.md) | [微信云开发](wechat/AI_DEPLOY.md) |

两个版本都支持家庭膳谱、多人点菜、买菜清单、分步做菜和食记。可以只部署其中一个。两端独立登录、独立存储，菜谱和订单不会自动同步。

## 开始使用

```bash
git clone https://github.com/wikibill/honghong-personal-kitchen.git
cd honghong-personal-kitchen
```

- **Web**　进入 `web/`，按 [部署说明](web/README.md) 配置家庭邀请码并启动服务。已经在使用独立 Web 仓库的家庭，请先阅读 [旧版迁移步骤](web/MIGRATION.md)，保留原有账号、菜谱和照片。
- **微信**　在微信开发者工具中导入含 `project.config.json` 的 `wechat/` 文件夹，配置 AppID、云环境和云函数。详见 [小程序说明](wechat/README.md)。

从微信转到 Web 时，先在小程序中导出含照片的 JSON 备份，再在 Web 的目标膳谱中预览并导入。核对菜品、分类、照片和食记后再决定是否停用旧环境。详见 [Web 版数据导入](web/README.md#从微信小程序导入数据)。

## 开发与验证

两个工程各自管理依赖。以下命令在仓库根目录执行，建议使用 Node.js 22.13 或更高版本。

```bash
# 微信小程序，测试使用模拟云环境
npm --prefix wechat test

# Web 服务与前端
npm --prefix web/backend ci
npm --prefix web/backend test
npm --prefix web/frontend ci
npm --prefix web/frontend run build
```

开发约定见 [AGENTS.md](AGENTS.md)。小程序基于 [lazul1te/Xiaoliang_Kitchen](https://github.com/lazul1te/Xiaoliang_Kitchen) 二次开发，保留原项目的 [MIT 许可与版权声明](LICENSE)。
