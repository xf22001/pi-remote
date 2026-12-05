# 维护说明（xiaofei 分支）

本仓库是 [Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote) 的自维护版本。

| 分支 | 用途 |
| --- | --- |
| `main` | 原作者的原始分支，只用于跟进上游 |
| `xiaofei` | 我们的改动分支：pi 包清单、客户端配置外置、服务端部署模板 |

## 首次接上自己的仓库

```bash
git remote rename origin upstream
git remote add origin git@github.com:<你的用户名>/pi-remote.git
git push -u origin main xiaofei
```

之后同步上游：

```bash
git fetch upstream --tags
git checkout main
git merge --ff-only upstream/main
git checkout xiaofei
git rebase main
git push origin xiaofei
```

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

扩展的运行配置放在仓库外，环境变量优先：

```bash
mkdir -p ~/.config/pi-remote
cat > ~/.config/pi-remote/client.env <<'EOF'
PI_REMOTE_RELAY=ws://<relay-host>:7001
PI_REMOTE_TOKEN=<relay 的 local token>
PI_REMOTE_PROJECTS=<项目目录，分号分隔>
EOF
chmod 600 ~/.config/pi-remote/client.env
```

扩展启动时读取 `~/.config/pi-remote/client.env`（或 `$XDG_CONFIG_HOME/pi-remote/client.env`），只接受 `PI_REMOTE_*` 键；同名环境变量优先。

## 客户端：attach daemon

扩展只负责当前 pi 进程的同步；跨设备遥控还需要 attach daemon。仓库外配置与扩展共用：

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

systemd 用户服务：

```bash
cp deploy/systemd/pi-remote-attach.service ~/.config/systemd/user/pi-remote-attach.service
# 按实际 Node 版本修改 unit 里的 v22.22.0
systemctl --user daemon-reload
systemctl --user enable --now pi-remote-attach
sudo loginctl enable-linger $USER   # 注销后继续运行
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
# 按实际 Node 版本修改 unit 里的 v22.22.0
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

## 局域网访问

- 手机/浏览器：`http://<relay-host>:7002`
- 本机/其他 pi：`ws://<relay-host>:7001`
- 只在局域网使用：不要把 7001/7002 转发到公网；token 仍然要设置。
- 如果 relay 与本机 pi 同机，`PI_REMOTE_LOCAL_HOST` 可改为 `127.0.0.1`。

## 发布前检查

```bash
npm run build:extension
npm run check:extension
npm run check:js
node --test test/extension.test.mjs test/extension-v4.test.mjs test/deploy-scripts.test.js
```

`extension/pi-remote-sync.ts` 是生成文件，不要手改。
