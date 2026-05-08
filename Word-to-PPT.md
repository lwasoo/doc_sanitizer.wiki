# Word to PPT

## 功能目标

把法务月报 `Word(.docx)` 转成公司模板 `PPT(.pptx)`。

也支持 `.doc` / `.ppt`，但旧格式需要 LibreOffice 做临时转换。

## 当前原则

- 保留模板标题
- 只写内容区
- 放不下自动续页
- 优先使用正式汇报风格
- 模型失败时回退规则模式
- 只清理程序自己生成的 `AUTO_CONTENT_` / `AUTO_LAYOUT_` 元素
- 尽量从模板表格中写入统计指标

## 典型流程

1. 选择原始月报 `docx`
2. 选择目标模板 `pptx`
3. 选择输出路径
4. 选择模型
5. 点击开始转换

## 实现逻辑

```mermaid
flowchart LR
    A[Word 月报] --> B[解析标题 / 段落 / 章节 / OCR]
    B --> C[按 PPT 模板页标题选择素材]
    C --> D{是否启用模型}
    D -->|是| E[模型 API 改写为汇报要点]
    D -->|否| F[规则模式生成要点]
    E --> G[写入模板内容区]
    F --> G
    G --> H[表格指标填充 / 自动续页]
    H --> I[输出 PPT]
```

月报转换的对象化入口是 `report_converter.services.report_converter.ReportConverter`；`report_converter.engine.convert` 提供稳定的函数式入口。

程序会先解析 Word 月报，提取：

- 标题
- 段落
- 章节
- 图片中的 OCR 文本

然后读取 PPT 模板，跳过封面和末页，识别每个中间页的标题和表格结构。程序会根据页面标题选择对应素材，例如概述、基础运作流程数据、典型协议与合同管理、知识产权、仲裁与诉讼、合规事务等。

生成内容时：

- 启用模型时，通过模型 API 生成 PPT 汇报语言的要点。
- 模型失败或选择规则模式时，使用规则筛选和压缩原文要点。
- 对过于泛化、缺少关键细节或接近原文复制的句子进行回退处理。
- 对用印、专利申请、专利调查等指标进行规则提取和 OCR 补充。

相关实现拆在：

- `report_converter/drafting_parts/`：来源选择、指标提取、规则、文本清理和 LLM 调用。
- `report_converter/ppt/`：内容区域、正式版式、分页、页面操作和表格填充。
- `report_converter/models.py`：`ParsedReport`、`ReportSection`、`ReportParagraph` 等领域对象。

## 排版策略

支持两种排版模式：

- `classic`：在模板可用区域写入项目符号文本。
- `formal`：根据内容选择单栏、双栏、时间线、KPI 卡片或风险矩阵等正式汇报版式。

支持主题：

- `formal_blue`
- `corporate_gray`
- `legal_red`

## 风险提示

- OCR 表格数字仍需人工复核
- 模板结构变动较大时，建议先做一次小样测试
- 模型输出仍可能遗漏或概括过度
- 最终 PPT 仍建议人工检查页码、标题、表格和重点内容
