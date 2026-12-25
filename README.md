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
  runs/                  本地任务记录（不入库）
```

工作区根 `AGENTS.md` 由主仓 `docs/internal/流程/工作区规则.md` 经 `default.xml` 中 DevMux `<project>` 的 `<copyfile>` 生成，只做跨仓规则导流；修改请改主仓该文件，勿直接改根目录生成物。规则链：工作区根 `AGENTS.md` → `DevMux/AGENTS.md` → `plugins/<id>/AGENTS.md`。正式文档在主仓 `DevMux/docs/`，插件文档随插件仓。

- `master`：滚动基线，更新某个插件基线时只改对应 `<project>` 的 `revision`。
- tag：发布基线，整套 SHA 由该 tag 固定（如 `v3.3.5-plugin.1`）。
- 所有 `<project>` 的 `revision` 必须是 40 位小写十六进制 SHA。
- Gitee 镜像：https://gitee.com/liudaiyang/devmux-manifest

## 设计说明

见主程序仓 `docs/internal/设计/插件独立建仓设计.md`。Windows 无符号链接权限时，可用主仓 `tools/sync_baseline.py` 消费同一份 manifest（同样执行 `<copyfile>`）。
