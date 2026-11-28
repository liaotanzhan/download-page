# 熔岩巨像 · 下载页

这是「熔岩巨像 v1.4」的静态下载页，托管在 GitHub Pages 上，纯 HTML/CSS/JS，没有数据库也没有 PHP。

- 页面入口：`index.html`（产品信息由文件末尾的 `CONFIG` 驱动）
- 下载文件：`downloads/lava-colossus_v1.4_encrypted.zip`（4.0 MB）
- 校验值：`629d90a1deaa3c8b2b6d11bb4d15c9c6294b2f62b1bdd375c05a67017bb89fc3`

## 关于这个包

游戏本体是纯 C++ + raylib 手写渲染的一对一 Boss 战，Windows 64 位、静态链接、免安装。
发给玩家的包做了 TR1 加密，仓库里只有两个文件：

| 文件 | 说明 |
| --- | --- |
| `熔岩巨像_v1.4.zip.tr1` | 加密后的游戏包（十六进制文本，不能直接解压） |
| `解密说明.txt` | 说明怎么向发布者索取工具与密钥 |

**解密工具和主密钥都不在本仓库、也不在网页上**，一律私下发。仓库只放密文，别提交工具、别提交密钥、也别提交明文包。

## 换版本的时候

1. 把新的加密包放进 `downloads/`，文件名建议保持 ASCII（例如 `lava-colossus_v1.5_encrypted.zip`）。
2. 改 `index.html` 里的 `CONFIG`：`version`、`releaseDate`、`downloads[].file`、`downloads[].size`、`checksums[].name` 和 `hash`。
3. 算哈希：`sha256sum downloads/xxx.zip`。
4. 推送到 `main`，Pages 一两分钟自动更新。

## 部署

Settings 中的 Pages，Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`。
站点地址：`https://liaotanzhan.github.io/download-page/`
