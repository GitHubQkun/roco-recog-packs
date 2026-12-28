# roco-recog-packs

洛克异色记录本 App 识别模板与规则热更新静态仓库（仅含模板素材与 JSON 规则，不含可执行代码）。

- 主访问地址（Cloudflare Pages）：`https://recog.yisejilu.com/`
- 备选访问地址：`https://roco-recog-packs.pages.dev/`
- 国内镜像（Gitee）：`https://gitee.com/zhiun/roco-recog-packs/raw/main/`
- 国际镜像（GitHub）：`https://raw.githubusercontent.com/GitHubQkun/roco-recog-packs/main/`

## 发布新赛季/新设备模板流程

1. 修改 `source/manifest.json`、`source/seasons/<id>/` 或 `source/layouts/<id>.json`。
2. 在主工程运行签名打包脚本（生成 `public/` 与 ECDSA P-256 签名 `public/index.json.sig`）：
   ```powershell
   node d:\1ROCO\roco-startup-pack\tools\build-recog-pack.js --repo d:\1ROCO\roco-recog-packs
   ```
3. 提交并双推到 GitHub（触发 Cloudflare Pages 自动部署）与 Gitee：
   ```powershell
   git add .
   git commit -m "update recog packs"
   git push origin main
   git push gitee main
   ```
