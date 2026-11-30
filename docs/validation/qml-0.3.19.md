# 0.3.19 插件库收录

- 清单写明 `minWinShun` 0.23.0：管理员权限与宿主 Qt 同时使用的最低宿主版本。
- 安装包随附 `README.md`、`README.en.md` 与 `LICENSE`；`tools/ci_release.py` 把 `README.md` 列为发布前必检文件，缺了就不发。
- 0.3.19 由 `v0.3.19` 标签上的工作流构建并发布（[运行记录](https://github.com/ra9fael/winshun-diskview/actions/runs/46490549855)），附件 `ra9fael.diskview.qml-0.3.19.wsplugin` 为 3222518 字节，sha256 `2ee19b3f72478c330177b85efadbb2a4403f42a8d73ddb66d86ba3a86871faa7`。
- 插件库工具检查这个包：0 处错误，只有「未审核原生插件」的提示。
- 在 WinShun 0.58.0 里从发布附件安装（替换 0.3.16），宿主显示 0.3.19 并已启用。
- 安装后的插件程序通过查询、打开、扫描、设置窗口、设置回写、文件夹右键与退出的协议冒烟。
