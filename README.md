# firmware-app-integration-kit

固件与 APP 联合研发工程工具库：研发交接清单、通信接口定义模板、联合调试验收模板。

很多嵌入式项目的返工，不是出在“代码写不出来”，而是出在固件团队、APP 团队和产品方对同一件事的理解不一致：设备什么时候算“设置成功”、断线后设备该不该停、旧版 APP 能不能继续用新固件、OTA 中途断电后设备从哪里启动。本工具库把这些容易遗漏的约定整理成可以直接填写的清单、模板和表格，供设备固件、移动 APP、测试和项目负责人共同使用。

本仓库只包含通用文档和表格模板，不含任何具体产品的源码、协议或客户资料。所有示例命令、字段和数值均为演示用的通用示例，使用前请按实际产品修改。

## 适用对象

- 设备固件工程师、移动 APP（iOS / Android / 跨平台）工程师
- 测试工程师、联调负责人、项目经理
- 已有控制板或样机、准备委托或接手固件与 APP 开发的产品方

适用于 BLE、串口 / RS485、Wi-Fi / TCP / UDP、MQTT 等常见设备通信方式；模板中与具体链路相关的参数都留有填写位置。

## 目录

| 文件 | 用途 | 使用阶段 |
| --- | --- | --- |
| [docs/01-rd-handoff-checklist.md](docs/01-rd-handoff-checklist.md) | 研发交接清单：硬件、已有固件、通信协议、APP 与云端、交付与责任边界 | 阶段一：交接 |
| [templates/02-protocol-interface-spec.md](templates/02-protocol-interface-spec.md) | 通信接口定义模板：传输参数、帧格式、应答与通知、错误码、超时重试、版本协商、OTA、字节级示例 | 阶段二：协议冻结 |
| [templates/protocol-commands-template.csv](templates/protocol-commands-template.csv) | 命令表模板（可用 Excel / WPS / Numbers 直接编辑） | 阶段二：协议冻结 |
| [templates/03-integration-acceptance-template.md](templates/03-integration-acceptance-template.md) | 联合调试验收模板：四阶段准入、量化验收表、缺陷等级、测试环境记录、交付签收 | 阶段三：联调与验收 |
| [templates/integration-test-cases.csv](templates/integration-test-cases.csv) | 联调用例与执行记录模板 | 阶段三：联调与验收 |

## 快速开始

### 阶段一：交接（研发开始前）

1. 复制 `docs/01-rd-handoff-checklist.md`，由产品方和研发方逐项勾选。
2. 对每一项记录“已提供 / 缺失 / 不适用”，缺失项写明由谁在什么时间补齐。
3. 确认样板、源码、编译工具和协议资料的使用授权，以及既有硬件问题的排查责任。
4. 交接完成的标志：双方能在同一块样板上复现已有功能，并知道哪些资料仍然缺失。

### 阶段二：协议冻结（开发前）

1. 以 `templates/02-protocol-interface-spec.md` 为基础填写协议文档，逐节确认，不要只写报文格式。
2. 在 `templates/protocol-commands-template.csv` 中列出全部命令，包括方向、负载字段、是否需要应答、超时和重试次数。
3. 为每条会改变设备状态的命令写清楚：允许执行的条件、越界处理、是否断电保存、APP 显示的是用户输入值还是设备确认值。
4. 冻结协议版本号，并记录哪些旧命令和旧行为必须保持兼容。

### 阶段三：联调与验收

1. 按 `templates/03-integration-acceptance-template.md` 的四个阶段推进：协议模拟 → 单板回环 → APP 与设备端到端 → 异常、压力、掉电与 OTA 长稳。
2. 用 `templates/integration-test-cases.csv` 记录每条用例的固件版本、APP 版本、实际结果和问题编号。
3. 以“一次完整操作”为单位验收：例如在 APP 修改参数后，检查设备是否接受、实际值是否一致、重连后能否读回。
4. 按缺陷等级处理问题，完成交付签收表。

## 使用约定

- 模板中的 `< >` 表示需要填写的内容，`[ ]` 为勾选项。
- 示例中的命令编号、UUID、错误码和阈值均为演示值，不代表任何推荐标准。
- 涉及危险动作的设备，本地保护和安全措施需要单独评估，不能只依赖 APP 或通信连接。
- 欢迎通过 Issue 或 Pull Request 提出补充和修正；提交内容请勿包含客户名称、客户代码或未公开的产品资料。

## 许可

本仓库中的全部文档与表格模板（Markdown 与 CSV 文件）采用 **Creative Commons Attribution 4.0 International（CC BY 4.0）** 许可。

```text
Copyright (c) 2026 北京心玥科技有限公司 (Beijing Xinyue Technology Co., Ltd.)
Licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).
```

- 你可以自由共享（复制、分发）和改编（修改、转换、基于本材料创作）这些内容，包括商业用途。
- 使用时需要署名：注明来源为北京心玥科技有限公司，附上 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) 许可链接，并说明是否做过修改。
- 完整许可见 [LICENSE](LICENSE)，许可原文见 <https://creativecommons.org/licenses/by/4.0/legalcode>。

## 延伸参考 / References

- [已有控制板和通信协议，委托固件及 APP 联合开发前需要明确什么？](https://www.bjxykj.cn/solutions/1233.html)：从产品方视角说明交接资料、协议补充和验收范围的确认方法。
- [北京心玥科技 智能硬件与嵌入式开发](https://www.bjxykj.cn/fuwu/hardware/)：硬件、嵌入式固件、样机调试与软硬件联调的服务范围说明。
