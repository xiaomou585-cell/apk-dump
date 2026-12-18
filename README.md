# apk-dump

Android APK / 运行中进程的 DUMP、脱壳、自动修复和自动分析技能包。

## 获取

- 直接下载本仓库的 [`apk-dump.zip`](./apk-dump.zip)，解压后得到完整的 `apk-dump/` 技能目录。

压缩包内目录结构：

```
apk-dump/
├── SKILL.md                      # 完整工作流
├── README.md
├── scripts/
│   ├── analyze_maps.py           # 从 maps 计算连续 dump 范围
│   ├── extract_tool.py           # 从已有 DUMP 教程 zip 中只提取启动器和 .lib
│   ├── stage_tool.sh             # 在 Android 根 shell 中准备 /data/local/tmp
│   └── verify_dump.py            # 检查 ELF / DEX / APK 文件头
└── references/
    ├── tool-setup.md             # 工具准备
    ├── range-analysis.md         # 范围分析
    ├── verification.md           # 验证
    ├── troubleshooting.md        # 排错
    └── examples/                 # 教程样例与日志
```

## 安装

把 `apk-dump` 目录复制到 DSH 的用户技能目录：

```sh
cp -r apk-dump /root/.dsh/skills/
```

然后刷新 / 重开 DSH 会话，技能列表中应出现 `apk-dump`。

## 说明

- 技能包不携带第三方工具本体；工具由 `extract_tool.py` 从你已有的教程 zip 中提取。
- 技能包只包含流程和脚本，不携带第三方工具本体或外部资料。
- 范围只覆盖 dump / 脱壳 / 修复 / 分析，不包含游戏修改、悬浮窗、数值 hook 或运行时 hook。
