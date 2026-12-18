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

## ZDI 受理标准（仅决定 ZDI 是否收购，不是 CVE 资格判据）

以下为 ZDI 官方收购标准原文：

> We are looking for the following criteria when determining to purchase submitted advisories:
>
> THE VULNERABILITY MUST EXIST IN THE LATEST AVAILABLE VERSION OF THE AFFECTED PRODUCT
> THE VULNERABILITY MUST EXIST IN PRODUCTS WITH WIDESPREAD DEPLOYMENT
> Preference will be given to:
> REMOTE CODE EXECUTION
> SOFTWARE AFFECTING ENTERPRISES
> SERVER-SIDE
> OS (DESKTOP OR MOBILE)
> BROWSERS
> SCADA/IIoT
> SANDBOX ESCAPES
> VM ESCAPES
> SECURITY PRODUCTS
> We do not commonly offer on bug reports involving: cross-site scripting (XSS), DLL planting, live websites, ActiveX, most consumer-only products, including gaming software (widely used security products and some IoT may be exceptions), beta-/pre-release software, and anything already publicly posted or otherwise known.
>
> If you have any questions or comments regarding our interest level in a particular advisory feel free to contact us directly or submit via our portal for review.

使用规则：

- 此标准只回答「ZDI 是否愿意收购」，比 CVE 通用标准更严格。不满足 ZDI 标准不代表不能申请 CVE；不得因 ZDI 偏好否定漏洞本身成立。
- 向 ZDI 提交前逐项对照：最新版本仍受影响、部署广泛度、偏好类型命中、是否落在不受理清单（XSS、DLL planting、live websites、ActiveX、消费级产品、beta/pre-release、已公开）。已公开或仅 beta 版本受影响的，不走 ZDI，另选渠道。
- 受理偏好不影响技术裁定：A/B/C 裁定只看缺陷与证据；ZDI 不收购的已确认漏洞照常记录并另选披露渠道（如 CVE 直接申请）。

## 正文骨架

# 1. Vulnerability Title

# 2. High-level overview of the vulnerability and the possible effect of using it

# 3. Exact product that was found to be vulnerable including complete version information

# 4. Root Cause Analysis (recommended but not required)

# 5. Proof-of-Concept

# 6. Software Download Link
