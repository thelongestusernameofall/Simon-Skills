# ZDI New Case

按提供的 New Case 字段顺序填写，不增加顶层章节。填写前核对实际表单；以下只描述字段和既有材料的归档位置，不生成复现材料或执行说明。

## 1. Vulnerability Title

格式：`<Vendor> <Product> <Module> <Verified Vulnerability Class>`。标题只写已验证的影响，不把潜在结果写成既成事实。

## 2. High-level overview of the vulnerability and the possible effect of using it

简述问题、受影响的安全边界以及已验证效果。若提及潜在后果，明确标为未证实。

## 3. Exact product that was found to be vulnerable including complete version information

列出厂商、产品、组件、完整验证版本和必要的部署前提；区分已验证版本和推断可能受影响的版本。

## 4. Root Cause Analysis (recommended but not required)

若已有可靠分析，归档缺陷描述、从输入到缺陷条件的既有代码流证据、与根因相关的位置或参数，以及可选的修复建议。缺少证据时不要猜测。

## 5. Proof-of-Concept

- 表单要求 PoC 代码通过**文件附件**上传，而不是贴在字段中；只引用已有且已经审阅的附件。
- 表单将已有附件的补充说明放在本字段。区分附件、实跑日志与结论，不生成或补全利用步骤。
- 完整 exploit 不是必需项。

## 6. Software Download Link

填写供审核方核对的官方产品下载链接，确保链接对应第 3 节的产品及验证版本；若不能公开下载，如实说明。
