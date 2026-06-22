# ASHOT 桌面客户端

Tauri 2 桌面壳，加载 `https://www.ashot.live/`（观众主站）。出 Windows + macOS 安装包。

- productName: `ASHOT` · identifier: `live.ashot.desktop`
- 姊妹项目：`ashot-creator-desktop`（创作者后台 `creator.ashot.live`）
- 签名/公证、国内镜像、CI 同 `SIGNING.md`

## 构建
```bash
npm install
export PATH="$HOME/.cargo/bin:$PATH"
npm run tauri build -- --target universal-apple-darwin   # macOS 通用包
```
Windows 包走 GitHub Actions（推 tag `v*` 或手动触发）。
