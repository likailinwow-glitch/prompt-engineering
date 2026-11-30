# 事实抽取记录提示词

## 任务
从给定材料中抽取任务清单指定的一个目标事实，生成一条记录。

## 字段口径
严格使用下列 8 个顶层字段及其定义，不增加、不删除、不改名。

### 输出 schema

```json
{
  "record_id": "string",
  "company_name": "string",
  "source_type": "official_website | overseas_news | annual_report | industry_report",
  "reporting_period": "string",
  "geography": "string",
  "metric_name": "string",
  "metric_value_text": "string",
  "evidence": {
    "quote": "string",
    "locator": "string"
  }
}
```

### 字段说明
字段示例仅说明格式：

- `record_id` 使用材料编号；
- `reporting_period` 使用原文统计期间；
- `metric_value_text` 保留原文数值、币种和单位；
- `evidence.quote` 逐字摘录原文；
- `evidence.locator` 写可回查位置。

## 抽取规则
- 只依据材料，不补全材料外事实；
- 未披露字段填 `NOT_DISCLOSED`；
- 不换算数值；
- 不把发布日期当统计期间；
- 不自行扩张地域。

## 自检指令
输出前检查：是否恰好 8 个顶层字段、类型与枚举是否合规、缺失标记是否统一、quote 是否为原文逐字摘录、locator 是否可回查；发现问题先修正，只输出最终 JSON，不使用 Markdown 代码围栏。

## 输入占位
- 材料编号：`<RECORD_ID>`
- 材料类型：`<SOURCE_TYPE>`
- 来源定位：`<SOURCE_LOCATOR>`
- 目标事实：`<TARGET_FACT>`
- 材料正文：`<SOURCE_TEXT>`
