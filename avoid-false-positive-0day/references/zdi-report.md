# ZDI 报告模板

正文严格按以下六个一级标题组织，标题逐字使用、带编号、不加括号说明，不新增、合并或改写任何章节。报告全文写在 `zdi-report.md`，正文之前没有其他顶层标题。填写前核对实际 New Case 表单。

## 正文格式（六个一级标题）

# 1. Vulnerability Title

格式：`<Vendor> <Product> <Module> <Verified Vulnerability Class>`。标题只写已验证的影响，不把潜在结果写成既成事实。

# 2. High-level overview of the vulnerability and the possible effect of using it

简述问题、受影响的安全边界以及已验证效果；已验证效果与潜在后果分开写，潜在后果明确标为 unverified。

# 3. Exact product that was found to be vulnerable including complete version information

以条目列出厂商、产品与组件、验证版本（含精确提交 SHA 与核查日期）、部署/构建前提（如需特定构建开关或协议），并区分已验证版本与推断可能受影响的版本（后者注明未逐一验证）。

# 4. Root Cause Analysis (recommended but not required)

给出缺陷位置（文件:行号）、从输入到缺陷条件的代码流、与根因对应的实跑证据（如 ASAN 栈回溯并引用第 5 节日志），以及可选的修复建议。缺少证据时不要猜测。

# 5. Proof-of-Concept

PoC 代码通过文件附件上传（`zdi-reproduce/` 目录），不贴在正文中。正文逐个列出附件文件并说明各自作用（如驱动脚本、原始实跑日志），日志须来自按第 3 节版本真实构建运行的进程；补充说明构建方式与攻击输入。完整 exploit 不是必需项，crash 级演示即可。

# 6. Software Download Link

给出对应第 3 节产品及验证版本的官方下载链接（源码精确提交 + Releases 页）；不能公开下载时如实说明。
