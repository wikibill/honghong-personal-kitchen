# 从独立 Web 仓库切换到合并仓库

适用于已部署 [独立 Web 版](https://github.com/wikibill/honghong-personal-kitchen-web) 的家庭。新项目把 Web 工程整体移到了 `web/`。只合并 Git 仓库不会迁移或修改服务器数据。小程序用户无需执行下列步骤。

## 先确认数据位置

在原部署目录查看当前容器挂载或 systemd 的工作目录，记下实际使用的数据库、上传目录、配置文件、端口和备份任务。不要把含密钥的输出贴到公开位置。

```bash
# Docker Compose
docker inspect honghong-kitchen --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}'

# systemd
systemctl show honghong-kitchen -p WorkingDirectory -p EnvironmentFiles
```

以下示例仅适用于原服务将数据保存在旧目录的 `data/`，且使用同目录的 `.env`。若使用外置卷、独立密钥、绝对路径或自定义端口，先按真实配置调整，保留现有卷和访问权限。先记录菜谱数量和几张照片用于验收。

## 准备新代码

使用有权限的部署账号，在可写的父目录下拉取新代码，保留旧目录以便回退。以下示例使用 Bash，分段执行并在报错时停止。

```bash
set -eu
OLD=/opt/HonghongPersonalkitchen-Web
REPO=/opt/honghong-personal-kitchen
NEW="$REPO/web"
test -f "$OLD/.env" && test -s "$OLD/data/kitchen.sqlite" || exit 1
git clone https://github.com/wikibill/honghong-personal-kitchen.git "$REPO"
test -f "$NEW/docker-compose.yml"
test ! -e "$NEW/.env"
test ! -e "$NEW/data"
```

如使用 Docker，可先在新目录中用原配置检查构建环境。使用 systemd 时，另行备份旧的服务单元和覆盖配置。

## 停写、备份和切换

1. 预留维护时间。Docker 在旧目录运行 `docker compose down`，保留数据卷。systemd 运行 `sudo systemctl stop honghong-kitchen`。确认旧实例已停止。
2. 在同一终端备份并复制。完整复制 `data/`，包括 SQLite 的辅助文件、照片及可能存在的 `.jwt-secret`。保持原文件属主和权限。

```bash
umask 077
BACKUP="$(mktemp -d "$HOME/honghong-backup.XXXXXXXX")"
tar -C "$OLD" -czf "$BACKUP/kitchen.tar.gz" .env data
tar -tzf "$BACKUP/kitchen.tar.gz" >/dev/null
cp -a "$OLD/.env" "$OLD/data" "$NEW/"
cmp "$OLD/.env" "$NEW/.env"
diff -qr "$OLD/data" "$NEW/data"
cd "$NEW"
```

3. 恢复原部署的自定义设置，包括端口绑定、反向代理和外部数据路径。确认服务账号可读写数据。Docker 运行 `docker compose up -d --build`，systemd 运行 `bash deploy/install-linux.sh --mode systemd`，二选一。
4. 按实际端口访问 `curl -fsS http://127.0.0.1:3000/api/health`。核对表记录数、原账号登录、家庭成员、菜谱照片和食记。更新定时备份与更新脚本的工作目录，再恢复家庭访问。保留旧目录与离线备份。

## 回退

验收失败时，保持停止写入。先停止新服务。Docker 回到旧目录运行 `docker compose up -d`。systemd 恢复原服务单元和覆盖配置后运行 `sudo systemctl daemon-reload` 及 `sudo systemctl start honghong-kitchen`。重新检查数据。若新服务已产生新记录，先单独备份并比对两份数据，避免覆盖新增内容。
