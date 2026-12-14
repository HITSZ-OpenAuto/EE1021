# EE1021 - 电路与电子技术实验I
<!-- TOML-META: repo_type="normal" -->

本课程为 1 学分、共 24 学时的必做实验课，包含 8 个基础实验（各 2 学时）与 2 个综合实验（各 4 学时），内容涵盖直流电路、交流阻抗与谐振、模拟电子技术（放大电路、运放、滤波与波形发生器）及综合设计。

本仓库用于收集课程实验报告参考、排错避坑经验、仿真文件与数据处理工具，帮助同学们更高效地完成实验。

## 新人须知
<!-- TOML-SECTION: title="新人须知" -->

<!-- TOML-ITEM: id="item-新人须知-1" -->

本课程共 1 学分、24 学时，**10 个实验均为必做**：

- 实验一至实验八：各 2 学时（共 16 学时），其中 **实验 1–4 为电路实验，实验 5–8 为模电实验**
- 实验九、实验十（综合实验）：各 4 学时（共 8 学时）
- **注意**：不同分组的同学做实验的先后顺序可能不同，请以本组课表安排为准。

### 实验流程与要求

- **课前预习**：在 [Easy云课堂](https://www.easyketang.com/) 上完成。
- **数据记录与实验报告**：实验原始数据记录以及实验报告均**必须在纸上完成**。

> [!CAUTION]
> **警告：直接抄袭仓库内的实验数据或实验报告作为自己的作业属于学术造假行为，一旦被发现将被严肃处理！**
>
> 请谨慎考虑随意引用数据可能导致的后果。我们绝不支持照抄仓库内的实验数据或报告原文，本仓库的正确使用方法是参考报告结构与思路、了解接线与仪器调试的避坑点，以及合理使用数据处理/仿真工具来更好地完成实验。

- 注：由于电路和模电实验所需的元器件较多，即使是同一次实验中测出的多组数据也会有比较大的误差，属正常现象。在 AI 的快速发展下，把测出的数据表格直接给 AI 即可获得效果较好的坐标图。

> 文 / [justice](https://github.com/just1cez)，2026-12

## 实验目录
<!-- TOML-SECTION: title="实验目录" -->

<!-- TOML-ITEM: id="item-实验目录-1" -->

各实验对应的资料与经验说明存放在 `labs/` 目录下。由于用于说明的 `README.md`、仿真工程或脚本文件可能需要进入 GitHub 仓库查看，以下直接列出各实验目录链接：

| 编号 | 实验名称 | 文件夹链接<br />(GitHub 仓库) | 学时 | 性质 |
| :--: | :------: | :---------------------------: | :--: | :--: |
| 01 | 直流电路实验 | [Exp01](https://github.com/HITSZ-OpenAuto/EE1021/tree/main/labs/Exp01) | 2 | 必做 |
| 02 | 元器件参数测量和阻抗的串并联 | [Exp02](https://github.com/HITSZ-OpenAuto/EE1021/tree/main/labs/Exp02) | 2 | 必做 |
| 03 | 互感电路实验 | [Exp03](https://github.com/HITSZ-OpenAuto/EE1021/tree/main/labs/Exp03) | 2 | 必做 |
| 04 | RLC元件的阻抗特性、谐振电路及RC选频网络特性 | [Exp04](https://github.com/HITSZ-OpenAuto/EE1021/tree/main/labs/Exp04) | 2 | 必做 |
| 05 | 单管交流放大电路 | [Exp05](https://github.com/HITSZ-OpenAuto/EE1021/tree/main/labs/Exp05) | 2 | 必做 |
| 06 | 集成运算放大器的应用实验 | [Exp06](https://github.com/HITSZ-OpenAuto/EE1021/tree/main/labs/Exp06) | 2 | 必做 |
| 07 | 有源滤波电路研究 | [Exp07](https://github.com/HITSZ-OpenAuto/EE1021/tree/main/labs/Exp07) | 2 | 必做 |
| 08 | 波形发生器实验 | [Exp08](https://github.com/HITSZ-OpenAuto/EE1021/tree/main/labs/Exp08) | 2 | 必做 |
| 09 | 综合实验Ⅰ | [Exp09](https://github.com/HITSZ-OpenAuto/EE1021/tree/main/labs/Exp09) | 4 | 必做 |
| 10 | 综合实验Ⅱ | [Exp10](https://github.com/HITSZ-OpenAuto/EE1021/tree/main/labs/Exp10) | 4 | 必做 |

## 关于本仓库与贡献
<!-- TOML-SECTION: title="关于本仓库与贡献" -->

<!-- TOML-ITEM: id="item-关于本仓库与贡献-1" -->

本课程仓库仍在持续建设中。如果你发现某个实验下的 `README.md` 缺少内容，或者想补充课程考核方式、预习/提交要求、接线避坑经验等，欢迎通过 Pull Request 或将文件打包发送邮件至 [📮hi@hoa.moe](mailto:hi@hoa.moe) 参与贡献。

即使是已经有人上传了资料的实验，你也可以在对应的 `labs/ExpXX/` 目录下添加自己的版本（建议在文件名中加上个人昵称或年份以作区分）。我们欢迎上传以下内容：

- 脱敏后的实验报告 PDF 成品（注意移除学号、姓名等个人隐私信息）
- 仿真工程文件（如 Multisim、LTspice 等）
- 数据处理与绘图脚本（任意编程语言均可）
- 实验报告排版模板（Word / LaTeX / Typst 等）

注意：**不要随意改动或删除别人的资料！**
