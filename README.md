# 熔岩巨像 · 下载页

这是「熔岩巨像 v1.4」的静态下载页，托管在 GitHub Pages 上，纯 HTML/CSS/JS，没有数据库也没有 PHP。

- 页面入口：`index.html`（产品信息由文件末尾的 `CONFIG` 驱动）
- 下载文件：
  - `downloads/lava-colossus_v1.4.exe`（2.6 MB，游戏本体，双击即玩）
  - `downloads/lava-colossus_v1.4_source.zip`（3.5 MB，源码包，含 boss.cpp 与 raylib）
- 校验值：
  - exe：`5dc486fc07eb1bb00cfcbc7b85352f7fbb2e8511e081b8386f595a04d917bb09`
  - 源码包：`478ae558e5d3e6bfa4e1a2c4b06204a30166223e60d01ab7b575cc237b17b863`

## 关于这个包

游戏本体是纯 C++ + raylib 手写渲染的一对一 Boss 战，Windows 64 位、静态链接（不依赖任何 DLL）、免安装。
玩家只需要下那个 2.6 MB 的 exe，双击就进开始界面；不需要解压、不需要运行库、不需要编译。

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
