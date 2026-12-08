# 本 fork 与上游的差异

上游：[loks666/get_jobs](https://github.com/loks666/get_jobs)（PolyForm Noncommercial License 1.0.0）

这个 fork 只做两处针对实际使用中暴露出的 bug 的修复，**没有改动业务目标**，也没有加入任何个人数据。
所有改动都写在 Java 源码里，可以直接对照上游 `main` 的 diff 查看。

---

## 1. `Boss.java`：AI 判定挪到点击「立即沟通」之前

**问题**：原实现在 `navigator.open(...)`（点击「立即沟通」进入聊天页）之后才调用 AI 生成/判定招呼语。
BOSS 的每日沟通额度是在进入沟通页那一步扣的，所以 AI 判定为「不匹配、应跳过」的岗位，
额度已经被白扣了一次；JD 为空的岗位同样会被点进去再跳过。

**改动**：

- 把整段 AI 判定前移到点击沟通入口之前。AI 返回 `false` 或 JD 为空时，
  直接关闭岗位详情页返回，**不点击任何沟通按钮**。
- AI 判定通过后，把生成的招呼语带到后面的输入步骤复用，避免重复调用模型。

**附带收益**：JD 来自列表卡片阶段已经拿到的 `/wapi/zpgeek/job/detail.json` 响应
（`job.getJobInfo()`），前移不需要额外请求。

## 2. `Boss.java`：AI 返回值的解析更稳

**问题**：模型偶尔不老实——

- 返回 `false（该岗位为媒体广告，建议跳过）` 这类带解释的拒绝。严格的 `^false$` 正则匹配不上，
  整段解释会被当成招呼语发给 HR。
- 返回 `第二类：`、`结果B：`、`招呼语：` 这类分类标签前缀。这类前缀一旦发出去，
  HR 一眼看出是模板群发。

**改动**：

- `isAiRejectResponse()`：除了原来的裸 `false`，额外识别 `false` 后紧跟括号 / 冒号 / 破折号 /
  空格的写法，统一判为拒绝。
- 新增 `stripAiLabel()`：剥掉招呼语开头的分类标签；剥完为空（说明整段只有标签）时
  退回兜底话术，不发空消息给 HR。

## 3. `AiService.java`：Responses API 解析失败时不再把原始 JSON 当招呼语

**问题**：原 `isResponsesModel()` 用名字里是否含 `4.1` 之类的字符串来猜要不要走 Responses API。
OpenAI 之外的模型（DeepSeek v4.1、Qwen 4.1 等）名字里也带 `4.1`，会被误判成 Responses API。
误判的后果不是报错而是**静默污染**：Responses 响应体里没有顶层 `output_text`，
兜底逻辑取不到内容就把整个响应体 JSON 当文本返回，最终被当作打招呼语发给 HR。

**改动**：

- 新增 `extractResponsesOutputText()`，按真实结构 `output[].content[]` 取文本。
- 取不到文本时**抛异常**（记 error 日志），不再回退成原始 JSON —— 宁可失败也不用脏数据发消息。
- 收紧 `isResponsesModel()`：只对真正的 OpenAI o-系列 / gpt-4.1 / reasoner 等走 Responses API，
  其余模型走标准 `chat/completions`。

## 4. `settings.gradle` / `build.gradle.kts`：国内可用的构建源

`pluginManagement` 与 `repositories` 里把阿里云镜像排在 `gradlePluginPortal()` / `mavenCentral()` 之前，
避免国内直连 Gradle Plugin Portal 超时导致构建失败。公共仓库仍然保留，非国内网络不受影响。

> `gradle.properties` 里上游自带的那段 `127.0.0.1:7897` 本地代理配置在这个 fork 里**没有**保留，
> 它只对原作者的自有机器有意义。

---

## 许可

上游采用 [PolyForm Noncommercial License 1.0.0](LICENSE)（非商业用途）。
本 fork 沿用同一许可，版权声明与 `Required Notice` 原样保留。
