# 维护说明

本仓库是 [Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote) 的自维护版本，维护分支为 `xiaofei`。

- 上游：`https://github.com/Xpropel/Pi-Remote.git`
- 本仓库：`https://github.com/xf22001/pi-remote.git`
- Pi 扩展安装：`pi install git:github.com/xf22001/pi-remote@xiaofei`
- 服务端不使用安装脚本：nvm + clone + systemd 用户服务。

## 分支模型

| 分支 | 用途 |
| --- | --- |
| `main` | 只跟上游，保持可直接 fast-forward 到 `upstream/main` |
| `xiaofei` | 本仓库的改动分支：pi 包清单、客户端配置外置、systemd 模板、文档 |

`origin` 指向 `xf22001/pi-remote`，`upstream` 指向 `Xpropel/Pi-Remote`。

```bash
git remote -v
# origin   git@github.com:xf22001/pi-remote.git (fetch/push)
# upstream https://github.com/Xpropel/Pi-Remote.git (fetch/push)
```

首次接上自己的仓库（已完成，仅作记录）：

```bash
git remote rename origin upstream
git remote add origin git@github.com:<user>/pi-remote.git
git push -u origin main xiaofei
```

## 同步上游

```bash
git fetch upstream --tags

git checkout main
git merge --ff-only upstream/main
git push origin main

git checkout xiaofei
git rebase main
```

冲突处理：

```bash
# 修改冲突文件后
git add <files>
git rebase --continue
# 放弃本次 rebase
git rebase --abort
```

`xiaofei` 已推送过，rebase 后使用：

```bash
git push --force-with-lease origin xiaofei
```

不要强推 `main`。

## 目录与改动边界

| 路径 | 说明 |
| --- | --- |
| `extension/src/` | 扩展源码，改这里 |
| `extension/pi-remote-sync.ts` | 构建产物，不要手改 |
| `relay/` | relay 服务端 |
| `ui/` | 前端源码 |
| `web/` | 前端构建产物，已入库，clone 后直接用 |
| `deploy/systemd/` | systemd 用户服务模板 |
| `deploy/relay.env.example` | 服务端配置模板 |
| `deploy/client.env.example` | 客户端配置模板 |

不要提交：

- `relay.env`、`client.env`
- `data/`、`logs/`
- `node_modules/`、`ui/node_modules/`
- 任何真实 token、服务器地址、个人路径配置

## 客户端：pi 扩展

根 `package.json` 已声明：

```json
"pi": { "extensions": ["./extension/pi-remote-sync.ts"] }
```

安装和更新：

```bash
pi install git:github.com/xf22001/pi-remote@xiaofei
pi list
pi update --extensions
```

开发时也可以装本地路径：

```bash
pi install /path/to/pi-remote
```

配置放在仓库外，环境变量优先：

```bash
mkdir -p ~/.config/pi-remote
cat > ~/.config/pi-remote/client.env <<'EOF'
PI_REMOTE_RELAY=ws://<relay-host>:7001
PI_REMOTE_TOKEN=<relay 的 local token>
PI_REMOTE_PROJECTS=<项目目录，分号分隔>
EOF
chmod 600 ~/.config/pi-remote/client.env
```

扩展启动时读取 `~/.config/pi-remote/client.env`（或 `$XDG_CONFIG_HOME/pi-remote/client.env`），只接受 `PI_REMOTE_*` 键；同名环境变量优先。该配置只在 pi 进程内加载，单元测试直接 import 时不会读取真实用户配置。

## 客户端：attach daemon

扩展只负责当前 pi 进程的同步；跨设备遥控还需要 attach daemon，二者相互独立：

- 只装扩展：当前 pi 会话可同步，但网页不能新建会话，设备也不常驻在线。
- 只跑 attach：设备在线、可新建/恢复会话，但没有扩展的 pi 会话不会实时同步。

部署：

```bash
git clone -b xiaofei https://github.com/xf22001/pi-remote.git ~/pi-remote
cd ~/pi-remote
npm install --omit=dev
deploy/attach.sh --env ~/.config/pi-remote/client.env --init
```

前台运行：

```bash
deploy/attach.sh --env ~/.config/pi-remote/client.env --allow-remote
```

`--allow-remote` 必须保留；连接非 `127.0.0.1` 的 relay 时，attach 的本地保护会拦截。

systemd 用户服务：

```bash
mkdir -p ~/.config/systemd/user
cp deploy/systemd/pi-remote-attach.service ~/.config/systemd/user/pi-remote-attach.service
# 按实际路径和 Node 版本修改 unit：WorkingDirectory、ExecStart、PATH 里的 v22.22.0
systemctl --user daemon-reload
systemctl --user enable --now pi-remote-attach
sudo loginctl enable-linger $USER   # 未登录也运行
```

日志：

```bash
journalctl --user -u pi-remote-attach -f
```

## 服务端：relay

服务端不使用安装脚本。Node 用 nvm 安装，relay 由 systemd 用户服务运行。

```bash
nvm install 22
nvm alias default 22
git clone -b xiaofei https://github.com/xf22001/pi-remote.git ~/pi-remote
cd ~/pi-remote
npm install --omit=dev
cp deploy/relay.env.example ~/pi-remote/relay.env
```

编辑 `~/pi-remote/relay.env`：

```dotenv
PI_REMOTE_LOCAL_HOST=0.0.0.0
PI_REMOTE_VIEWER_HOST=0.0.0.0
PI_REMOTE_LOCAL_PORT=7001
PI_REMOTE_VIEWER_PORT=7002
PI_REMOTE_LOCAL_TOKEN=<随机 token，至少 16 字符>
PI_REMOTE_VIEWER_TOKEN=<随机 token，至少 16 字符>
PI_REMOTE_ADMIN_TOKEN=<随机 token，至少 16 字符>
PI_REMOTE_SERVER_NAME=<显示名>
```

```bash
chmod 600 ~/pi-remote/relay.env
mkdir -p ~/.config/systemd/user
cp deploy/systemd/pi-remote-relay.service ~/.config/systemd/user/pi-remote.service
# 按实际路径和 Node 版本修改 unit
systemctl --user daemon-reload
systemctl --user enable --now pi-remote
systemctl --user status pi-remote
journalctl --user -u pi-remote -n 50 --no-pager
curl -s http://127.0.0.1:7002/healthz
```

`web/` 是已构建的前端产物，clone 后可直接运行；如果改过 `ui/`，手动重建：

```bash
cd ~/pi-remote/ui
npm ci
npm run build
```

## 更新流程

客户端：

```bash
pi update --extensions
# 重启 pi 让新扩展生效
systemctl --user restart pi-remote-attach
```

服务端：

```bash
ssh <server>
cd ~/pi-remote
git pull --ff-only
npm install --omit=dev          # package.json / lock 有变化时
systemctl --user restart pi-remote
curl -s http://127.0.0.1:7002/healthz
```

改了 `ui/` 的版本还要重新构建并提交 `web/`。

## 发布前检查

```bash
npm run build:extension
npm run check:extension
node --test test/extension.test.mjs test/extension-v4.test.mjs
```

需要前端类型检查时：

```bash
cd ui
npm ci
cd ..
npm run check:js
```

`extension/pi-remote-sync.ts` 是生成文件，不要手改。

## 局域网访问

- 手机/浏览器：`http://<relay-host>:7002`
- 本机/其他 pi：`ws://<relay-host>:7001`
- 只在局域网使用：不要把 7001/7002 转发到公网；token 仍然要设置。
- 如果 relay 与本机 pi 同机，`PI_REMOTE_LOCAL_HOST` 可改为 `127.0.0.1`。

## 常见问题

- attach 报“检测到非本地 relay”：运行时漏了 `--allow-remote`。
- systemd 启动找不到 node：unit 的 `PATH`/`ExecStart` 写绝对路径，或把 nvm 的 node 链到 `~/.local/bin`。
- 改了服务端配置不生效：`systemctl --user restart pi-remote`。
- 网页打不开：先看 `journalctl --user -u pi-remote`，再 `curl http://127.0.0.1:7002/healthz`。
- 反向代理 WebSocket 失败：需要转发 `Upgrade`/`Connection` 头。
