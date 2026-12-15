# war wt 资源解包与整理工具集

对 War Thunder 游戏资源包进行解包、导出、分类与挂载整理的脚本工具集。

Deepseek V4.1flash Qwen4-35B-A3B共贡献约85%

## 功能

- 资源解包：vromfs/DxP/GRP 游戏资源包解包（wt_ext_cli）。
- 模型导出：.grp 转 OBJ/STEP，支持 LOD 选择与多进程并行。
- 分类整理：config 与 models 按载具类别自动归类、去重、生成说明文档。
- 弹药归类：按弹种（穿甲/破甲/高爆/训练等）整理弹药模型。
- 满挂架合成：挂载方案选择与合成，含弹舱门开合与发射点矩阵覆盖。
- 批量入口：all_unpack.ps1 提供 4 种模式（完整/仅 config/仅 models/满挂架）。

## 使用

1. 运行 `tools\models\setup.bat` 安装 Python 依赖（需 Python 3.10+）。
2. 运行 `tools\all_unpack.ps1`，按提示选择模式与游戏安装目录，结果输出至 `output\`。

单独转换 .grp：拖拽文件至 `tools\models\convert.bat`。

## 第三方组件

- `tools\config\wt_ext_cli.exe`：Warthunder-Open-Source-Foundation/wt_ext_cli（预编译版）。
- `tools\models\daelib\lib\daKernel-dev.dll`：Dagor Engine 解压内核。

可再生产物（`output/`、`tools/work/`、`tools/logs/`、`__pycache__/` 等）不纳入仓库，见 `.gitignore`。B
