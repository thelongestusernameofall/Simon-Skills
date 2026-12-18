# ZDI New Case 编制要求（必读）

以下为 ZDI New Case 官方要求原文，逐字保留，作为 `zdi-report.md` 的唯一格式依据：

> 1. Vulnerability Title
>    a. e.g. Vendor Product Module Vulnerability Remote Code Execution Vulnerability
> 2. High-level overview of the vulnerability and the possible effect of using it
> 3. Exact product that was found to be vulnerable including complete version information
> 4. Root Cause Analysis (recommended but not required)
>    a. Detailed description of the vulnerability
>    b. Code flow from input to the vulnerable condition
>    c. Buffer size, injection point, etc.
>    d. Suggested fixes are also welcomed
> 5. Proof-of-Concept
>    a. Upload all proof-of-concept code *via file attachment*
>    b. Put any additional instructions or explanation for executing the proof-of-concept here
>    c. Full exploit code is optional
> 6. Software Download Link
>    a. For vetting purposes

硬性规则：

- 六个章节全部必须出现，标题逐字使用上表原文（含编号），不得增删、合并、改写或加括号说明。
- 第 4 节 a–d、第 5 节 a–c、第 6 节 a 的子项内容逐项覆盖，不得遗漏；正文不必抄写子项字母，但每项内容必须能在对应章节中找到。
- 第 5 节 PoC 代码一律通过文件附件（`zdi-reproduce/`）上传，正文中写附件清单和执行说明，不内联完整 PoC 代码。
- 写完后对照原文逐项自查一遍：六章节齐全、子项齐全、无自创章节，才允许定稿。

## 正文骨架

# 1. Vulnerability Title

# 2. High-level overview of the vulnerability and the possible effect of using it

# 3. Exact product that was found to be vulnerable including complete version information

# 4. Root Cause Analysis (recommended but not required)

# 5. Proof-of-Concept

# 6. Software Download Link
