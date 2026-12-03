# 嘉立创 EDA PCB 绘制：项目调研与可复用流程

> 调研日期：2026-12-03。本文基于嘉立创 EDA 官方 GitHub 示例与扩展说明整理；实际 CLI/API 能力、安装方式、器件库存和制造规则会随版本变化，开始设计前应复核官方文档。

## 参考项目

- [easyeda/using-easyeda-cli-to-design-pcb-with-ai](https://github.com/easyeda/using-easyeda-cli-to-design-pcb-with-ai)：官方 CLI 示例，演示用提示词驱动完整板卡流程，并提供参考工程。
- [easyeda/eext-freerouting-intergration](https://github.com/easyeda/eext-freerouting-intergration)：官方扩展，将 PCB 交给 FreeRouting 自动布线，再把结果导回 EasyEDA Pro。
- [zhoushoujianwork/easyeda-agent](https://github.com/zhoushoujianwork/easyeda-agent)：第三方开源 Agent 工作流，采用 CLI/daemon、EDA Connector 和 Skill 协作，强调 typed 操作、写后回读和审计。

## 从需求到制造文件

官方 CLI 示例体现的端到端顺序：

1. **确认环境**：安装桌面版 EasyEDA Pro；核实版本、命令行客户端、连接端点和工程目录。示例要求先执行 `easyeda-pro doctor` 并按 CLI 指南确认项目。
2. **冻结设计输入**：明确功能、电气接口、板框尺寸、层数与叠层、器件封装、LCSC 编号、装配要求和验收项。将需求拆成可检查约束。
3. **建立原理图**：按功能分块，添加器件、供电与接口，连线并检查引脚和网络。选料时用准确型号、数据手册、封装和立创库存交叉核验，不能仅凭相似名称选件。
4. **同步 PCB**：从原理图生成或更新 PCB，确认器件、网络和封装映射一致；设置板框、层叠、设计规则和禁布区。
5. **布局布线**：先按功能、信号流和电源路径放置，再布关键高速/时钟/差分/敏感网络，最后处理一般信号、回流路径和铺铜。
6. **逐项验证**：检查原理图连接、网表、PCB DRC、板框、层叠、阻焊/丝印、间距和制造限制。对自动操作的结果进行回读，不能把命令返回成功等同于设计正确。
7. **导出并复核**：生成 Gerber、BOM、坐标/贴片文件；确认文件存在且非空，并检查料号、位号、坐标、旋转角、板框尺寸和层名。
8. **人工审查后下单**：AI/自动布线只能提供候选结果。电源、USB、时钟、射频、保护电路及关键引脚需要按数据手册与原理图人工审查；确认制造文件后再提交生产。

官方示例使用一块四层 LED 徽章演示流程，并明确提醒每次生成的布局走线和 BOM 可能不同；其验收包含 DRC、叠层、外形、BOM、导出文件和网表检查。零 DRC 是必要检查之一，不代表电路功能必然正确。

## 自动布线：适用范围与风险

官方 FreeRouting 扩展支持快速/自定义布线、进度预览、停止布线、层名转换和完成后 DRC。可调参数包括最大迭代轮数、过孔成本、线程数、走线拉紧精度、撕线成本、自动缩颈和允许过孔类型。

需要特别注意：该扩展说明每次启动时会清理 PCB 上未锁定的既有走线与过孔，再导入新结果。需要保留的手工路线应按扩展说明锁定，并在自动布线前保存版本。自动布线结果仍需检查拓扑、回流路径、关键网络时序、过孔数量和 DRC；不要用“已完成布线”作为电气验收结论。

## 对 Agent 工作流的启示

- 先把需求转成可验证的规格，再调用 EDA 操作；避免单条超长提示词同时要求选型、画图、布线和下单。
- 对关键命令检查结构化成功字段，并核对工程文件/画布状态。
- 写入后回读元件、引脚、网络、几何与绑定关系；源数据和显示截图应相互印证。
- 将检查拆开报告：原理图连通性、PCB 几何/DRC、BOM/库存、制造输出各有独立证据。
- 设计期间分阶段保存，重大自动修改前保留可恢复版本；失败或结果不确定时先检查现场状态，不盲目重试。
- 对模拟、热/电磁分析和 3D 渲染等未被 CLI 支持的环节，不应声称自动完成；按示例说明，必要时在 GUI 或外部工具单独处理。

## 实用验收清单

- [ ] 器件型号、封装、引脚和 LCSC 编号有数据手册/库证据
- [ ] 原理图网络与器件引脚映射正确，NC/悬空项已解释
- [ ] PCB 元件全部同步，板框、叠层、规则和禁布区符合需求
- [ ] 关键网络、回流路径、电源宽度及接口保护已人工复核
- [ ] DRC 无未解释错误；警告已分类并处理
- [ ] BOM 与装配库存核验，坐标文件位号/角度正确
- [ ] Gerber、BOM、坐标文件已打开或解析复核，版本一致
- [ ] 保存最终工程，并记录工具版本、检查结果和未解决事项

## 来源

- [EasyEDA 官方：Using EasyEDA Pro CLI to Design a PCB with AI](https://github.com/easyeda/using-easyeda-cli-to-design-pcb-with-ai)
- [EasyEDA 官方：FreeRouting integration](https://github.com/easyeda/eext-freerouting-intergration)
- [easyeda-agent](https://github.com/zhoushoujianwork/easyeda-agent)
