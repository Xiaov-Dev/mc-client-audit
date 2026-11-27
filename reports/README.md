# Minecraft Client Audit

静态审计来源不明的 Minecraft 客户端（尤其是破解版、二次打包的 jar），
只发布**哈希、结构、注入点与结论**，**不分发样本**。

![Reports](https://img.shields.io/badge/Reports-1-blue)
![Samples](https://img.shields.io/badge/Samples-Not%20Included-lightgrey)
![License](https://img.shields.io/badge/Docs-CC%20BY%204.0-green)

> **这个仓库是什么**：给"这个客户端能不能用"提供一个可复核的判断依据。
> 每份报告都能按哈希复现，结论后面附检测边界。
>
> **这个仓库不是什么**：不是破解客户端下载站，不是"安全认证"，也不是作弊教程。

---

## 收录总表

| 客户端 | 版本 | MC | SHA-256（前 12 位） | 结论 | 风险 | 日期 | 报告 |
|---|---|---|---|---|---|---|---|
| RusherHack | 2.0.5-free | 1.21 | `bc62a295242e` | 未发现后门 | ![](https://img.shields.io/badge/-Medium-orange) | 2026-11-27 | [查看](reports/rusherhack/2.0.5-free_2026-11-27.md) |

> 表格按时间倒序排列。风险含义见下方「风险分级」。

---

## 风险分级

| 等级 | 含义 |
|---|---|
| ![](https://img.shields.io/badge/-None-brightgreen) | 与官方发行版字节一致，或仅有良性差异 |
| ![](https://img.shields.io/badge/-Low-green) | 存在混淆或联网，但未发现敏感行为 |
| ![](https://img.shields.io/badge/-Medium-orange) | 破解 / 强混淆 / 关键部分不可静态核验，能力存在但无实证 |
| ![](https://img.shields.io/badge/-High-red) | 具备完整攻击链能力（如下载即执行），但未观察到触发 |
| ![](https://img.shields.io/badge/-Critical-critical) | 有远程执行、窃密、持久化的实证 |

评级标准：Level 由「恶意行为实证 + 攻击链完整性 + 可分析程度 + 分发性质」四项加权，
不是单看"有没有抓到东西"。`Medium` 通常意味着：代码层面没抓到问题，但存在看不见的部分。

---

## 检测流程

每份报告都按同一套流程产出，方便横向对比：

1. **哈希与来源核对** —— SHA-256 / SHA-1 / MD5、文件大小，确认是否与公开分发版一致
2. **结构盘点** —— 条目数、类数、第三方库、原生库、是否有内嵌可执行载荷
3. **入口点与改动定位** —— `fabric.mod.json` / `META-INF` / 启动器类，找出非官方改动
4. **能力扫描** —— 常量池级扫描：`Runtime.exec`、`Socket`、`URLClassLoader`、
   `defineClass`、`Instrumentation`、`Robot`、剪贴板、敏感路径、持久化
5. **原生库校验** —— dll / so / dylib 与随附 `.sha1` 比对，排除掉包
6. **边界声明** —— 明确写出"看不到什么"，避免把"未发现"说成"安全"

---

## 目录结构

```
reports/<client>/<version>_<date>.md   # 审计报告（带 YAML 头）
reports/<client>/assets/               # 截图、关键代码片段
```

后续会补：`samples/index.json`（哈希清单）、`tools/`（解包与扫描脚本）、
`templates/report-template.md`（新报告模板）。

---

## 如何新增一份报告

1. 复制 `reports/rusherhack/2.0.5-free_2026-11-27.md` 作为模板，按 `<client>/<version>_<date>.md` 命名
2. 填好 YAML 头（客户端、版本、哈希、MC 版本、审计日期、风险、结论）
3. 按「检测流程」六步走完，把结果填进对应章节
4. 在上面的「收录总表」加一行
5. 开 PR

---

## 提交样本

**不要在 Issue 或 PR 里直接上传 jar。** 请提供：

- 客户端名称、版本、来源链接
- SHA-256 与文件大小
- 你关注的点（例如"启动时会不会外连""有没有读账号文件"）
- 是否愿意提供解包产物或反编译结果

---

## 为什么不分发样本

1. **版权**：付费客户端的二进制归原作者，公开分发属于侵权，仓库会被 DMCA 下架
2. **平台政策**：把仓库当样本分发站，可能触发滥用判定，牵连整个账号
3. **可复现性不需要样本**：哈希是稳定的，读者自行获取后核对哈希即可复现结论

---

## 免责声明

- 本仓库内容仅用于**安全研究**，不构成对任何软件合法性的认可
- "未发现后门"仅表示**在静态可读范围内**没有发现，不等于"可以安全运行"
- 报告不含可直接使用的作弊指引，也不提供绕过服务端检测的方法
- 若你是版权方并认为某份报告侵犯权益，请开 Issue 联系，核实后会调整或移除

---

## License

- 文档与报告正文：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- `tools/` 下的脚本：MIT

转载报告请注明作者与仓库地址。
