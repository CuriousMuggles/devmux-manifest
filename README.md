# devmux-manifest

DevMux 官方插件独立建仓后的仓库基线清单。`default.xml` 固定主程序仓与四个官方插件仓的提交 SHA，发布 tag 打在本仓。

## 用法

```bash
repo init -u https://github.com/CuriousMuggles/devmux-manifest.git -b <基线tag或master>
repo sync -j4
```

同步后的工作区布局：

```
<workspace>/
  DevMux/                主程序、plugin_sdk、打包与发布工具、plugins/example
  plugins/usb-relay/
  plugins/db-flash/
  plugins/mijia/
  plugins/ebpf/
```

- `master`：滚动基线，更新某个插件基线时只改对应 `<project>` 的 `revision`。
- tag：发布基线，整套 SHA 由该 tag 固定（如 `v3.3.5-plugin.1`）。
- 所有 `<project>` 的 `revision` 必须是 40 位小写十六进制 SHA。
- Gitee 镜像：https://gitee.com/liudaiyang/devmux-manifest

## 设计说明

见主程序仓 `docs/internal/设计/插件独立建仓设计.md`。
