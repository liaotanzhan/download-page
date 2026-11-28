# 熔岩巨像 · 下载页

这是「熔岩巨像 v1.5」的静态下载页，托管在 GitHub Pages 上，纯 HTML/CSS/JS，没有数据库也没有 PHP。

- 页面入口：`index.html`（单文件，黑金风格，无外部依赖）
- 下载文件：
  - `downloads/lava-colossus_v1.5.exe`（2.6 MB，游戏本体，双击即玩）
  - `downloads/lava-colossus_v1.5_source.zip`（3.5 MB，源码包，含 boss.cpp 与 raylib）
- 校验值：
  - exe：`9b3f5ea9e514959777c87fd2019341bcf0a2972663bf9a5ed1d5b557a6dacd8f`
  - 源码包：`c063fa4e5d420eec5490f1c66a10c07957a18e8ecc000b396f9e815ef63b54ac`

## 关于这个包

游戏本体是纯 C++ + raylib 手写渲染的一对一 Boss 战，Windows 64 位、静态链接（不依赖任何 DLL）、免安装。


源码包给想改代码的人：`boss.cpp` + `build.bat` + raylib 头文件与库 + 编译说明。
源码是跨平台写法，Linux 下配 raylib 编一遍也能跑。

## 换版本的时候

1. 把新的加密包放进 `downloads/`，文件名建议保持 ASCII（例如 `lava-colossus_v1.5_encrypted.zip`）。
2. 改 `index.html` 里的 `CONFIG`：`version`、`releaseDate`、`downloads[].file`、`downloads[].size`、`checksums[].name` 和 `hash`。
3. 算哈希：`sha256sum downloads/xxx.zip`。
4. 推送到 `main`，Pages 一两分钟自动更新。

## 部署

Settings 中的 Pages，Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`。
站点地址：`https://liaotanzhan.github.io/download-page/`
