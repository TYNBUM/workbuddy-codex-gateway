# WorkBuddy × Codex

**在 WorkBuddy 里使用 Codex 订阅额度，支持工具调用和思考强度切换。**

[![Tests](https://github.com/TYNBUM/workbuddy-codex-gateway/actions/workflows/test.yml/badge.svg)](https://github.com/TYNBUM/workbuddy-codex-gateway/actions/workflows/test.yml)
![Node.js 24.5+](https://img.shields.io/badge/Node.js-24.5%2B-417e38)
![Windows](https://img.shields.io/badge/Windows-桌面端-0078d4)
![No dependencies](https://img.shields.io/badge/npm_依赖-0-555555)

已经订阅 Codex，但习惯在 WorkBuddy 里开发 skill、操作文件和使用连接器？这个本地网关把两者接起来：**Codex 负责模型推理，WorkBuddy 负责执行工具和运行 skill。** 配置到本网关的模型请求使用 Codex 账号额度，无需另填 OpenAI API Key。

[三步开始](#三步开始) · [思考强度](#思考强度) · [常见问题](#常见问题) · [验证方法](VALIDATION.md)

| 你想做的事 | 网关提供的能力 |
| --- | --- |
| 在熟悉的环境里开发 skill | 保留 WorkBuddy 的文件操作和工具执行流程 |
| 使用已登录 Codex 的模型 | 读取本机 ChatGPT 登录身份，按账号权限调用 |
| 按任务调整思考强度 | 同一个模型选择中 / 高 / 极高 / Max，转发实际强度参数 |
| 确认接入是否真的可用 | 本地诊断、真实工具往返测试、逐档思考强度验证脚本 |

下面是接入流程示意，工具执行结果会返回模型继续处理：

```mermaid
flowchart LR
    W["WorkBuddy<br/>对话 · 文件 · skill · 连接器"] <-->|"流式回复 / 工具调用与结果"| G["本地网关<br/>127.0.0.1"]
    G <-->|"本机 Codex 登录身份"| C["Codex<br/>模型推理 · 账号额度"]
    style W fill:#eaf3ff,stroke:#3977c3,color:#172b4d
    style G fill:#f0edff,stroke:#7963c7,color:#302453
    style C fill:#e7f6ef,stroke:#36856b,color:#173c30
```

> **使用边界：** 本项目使用非公开的 Codex backend，接口更新后可能需要调整。模型、思考档位与用量受你的账号权限和限额约束；网关不会增加额度。WorkBuddy 内置联网服务、连接器等仍按它们自身的规则运行。

## 三步开始

准备好 **Windows、Node.js 24.5+、WorkBuddy 桌面端**，并在本机 Codex 中完成 **ChatGPT 账号登录**。API Key 登录不适用。项目只使用 Node 内置模块，**不用运行 `npm install`**。

### 1. 下载并填写模型

[下载源码 ZIP](https://github.com/TYNBUM/workbuddy-codex-gateway/archive/refs/heads/main.zip) 并解压，也可以使用 Git：

```powershell
git clone https://github.com/TYNBUM/workbuddy-codex-gateway.git
cd workbuddy-codex-gateway
Copy-Item gateway.config.example.json gateway.config.json
```

用文本编辑器打开 `gateway.config.json`，把 `models[].upstream` 的 `REPLACE_WITH_YOUR_CODEX_MODEL` 换成**自己 Codex 账号可用的实际模型名**。可用模型请以 Codex 中的选择列表或现有模型配置为准。默认 `networkProxy` 为 `null`；需要代理时填入自己的地址。模板的四个思考档位也应按所选模型的支持情况调整，详见[思考强度](#思考强度)。

### 2. 配置并启动网关

在项目文件夹中依次双击 **`configure.cmd` → `start.cmd`**。

`configure` 会备份 WorkBuddy 配置并追加 Codex 模型，保留已有条目；`start` 会在后台启动网关。默认地址是 `http://127.0.0.1:18789/v1`，本地连接密钥会自动配置。

然后双击 **`doctor.cmd`** 检查登录、配置与服务状态。国际版或自定义配置路径请使用下方[命令](#命令)中的 `--workbuddy-config` 参数。

### 3. 在 WorkBuddy 选择 Codex

在当前会话的模型选择器里**明确选择新增的 Codex 模型**，开启思考模式后选择所需强度。Auto 不保证使用新模型；若列表未刷新，完全退出 WorkBuddy 后重新打开。

先发送一句简单问候，再打开一个空的测试目录，发送下面这条请求，验证文件工具能否正常执行：

> 请在当前测试目录创建 gateway-smoke-test.txt，内容为 hello from Codex；如果文件已存在则不要覆盖。然后读取这个文件并告诉我读到的内容。

这一步成功后，就可以在 WorkBuddy 中继续开发和执行你的 skill。仅“测试连接”成功不代表文件工具已经验证。

<details>
<summary>配置保存在哪里？如何停止？</summary>

如果没有手动复制配置，首次执行 `configure`、`start` 或 `doctor` 会从模板创建默认配置文件，并提示填写模型名。`gateway.config.json` 属于个人配置，已加入 `.gitignore`；仓库只包含不带账号凭据和个人代理设置的模板。

默认写入 `%USERPROFILE%\.workbuddy\models.json`，不需要把 Codex token 手动粘贴进 WorkBuddy。

关闭 WorkBuddy 不会自动关闭网关；不用时双击 `stop.cmd`。启动时会识别现有服务，停止时只向身份匹配的本网关发送带鉴权的关闭请求，不根据旧 PID 强杀进程。

</details>

## 命令

在项目目录中运行：

```powershell
node .\cli.mjs start
node .\cli.mjs status
node .\cli.mjs doctor
node .\cli.mjs stop
node .\cli.mjs configure
node .\cli.mjs remove-config
node .\cli.mjs restore-config
```

`doctor` 仅检查本地登录模式、模型配置和健康状态，不发送模型推理请求。配置了思考强度时，它还会核对 WorkBuddy 中的默认档位和支持档位列表，避免只检查模型 ID 就误把旧配置判定为正确。它不会显示 Codex token 或网关密钥。健康检查通过不代表账号额度或每个模型已通过真实调用验证。

WorkBuddy 国际版或自定义配置目录可以显式指定目标：

```powershell
node .\cli.mjs configure --workbuddy-config "$env:USERPROFILE\.workbuddy-ai\models.json"
node .\cli.mjs doctor --workbuddy-config "$env:USERPROFILE\.workbuddy-ai\models.json"
```

脚本保留配置的原有容器结构，支持顶层数组及已有的 `models` 数组对象。相同模型 ID 如果指向别的地址，脚本会停止并保留原配置。

## 配置和运行文件

网关监听本机 `127.0.0.1`，使用随机生成的本地 Bearer 密钥。该密钥只供 WorkBuddy 连接本网关，不是 OpenAI API Key；`configure` 会自动写入 WorkBuddy 模型条目，不需要手动复制。

运行文件位于 `%LOCALAPPDATA%\WorkBuddyCodexGateway`：

- `local-key`：本机网关鉴权密钥。
- `gateway.stdout.log`、`gateway.stderr.log`：后台运行日志。
- `config-history-*.json`：本项目模型配置的变更记录，用于选择性恢复。

自定义模型配置和恢复记录可能包含本机网关密钥；请勿将这些运行文件加入代码仓库或公开分享。

编辑项目根目录的 `gateway.config.json` 调整模型、代理和超时。模板使用 `medium` 思考强度、`networkProxy: null`，并要求用户填写实际模型名。模型条目的含义如下：

```json
{
  "models": [
    {
      "id": "codex-model",
      "name": "Codex",
      "upstream": "REPLACE_WITH_YOUR_CODEX_MODEL",
      "reasoning": {
        "defaultEffort": "medium",
        "supportedEfforts": ["medium", "high", "xhigh", "max"]
      }
    }
  ]
}
```

`id` 是 WorkBuddy 使用的唯一模型标识，`name` 是界面显示名称，`upstream` 是实际 Codex 模型名。必须替换占位符，并确保账号有权使用该模型。此片段只说明模型条目；完整配置请以 `gateway.config.example.json` 为准。

### 思考强度

支持该能力的 WorkBuddy 版本可在**同一个模型**下选择思考强度，无需为中、高、极高分别创建重复模型。上例声明四个档位：

| WorkBuddy 档位 | 发往网关的值 |
| --- | --- |
| 中 / Medium | `medium` |
| 高 / High | `high` |
| 极高 / X-High | `xhigh` |
| Max | `max` |

`configure` 会把 `reasoning.defaultEffort` 和 `reasoning.supportedEfforts` 同步到 WorkBuddy。显式声明支持列表很重要：某些 WorkBuddy 版本在缺少能力声明时，会将 `xhigh`、`max` 降为 `high`。网关接收 WorkBuddy 的 `reasoning_effort`，并转为上游的 `reasoning.effort`；没有显式选择时使用该模型的 `defaultEffort`。旧配置可以省略整个 `reasoning`，继续使用原有默认行为。

支持列表允许 `low`、`medium`、`high`、`xhigh`、`max`，必须非空、无重复，默认档位必须在列表内。**配置声明不等于上游支持**：请根据模型和账号的真实测试结果保留可用档位，不支持时网关会报错，不会自动换成较低档位。Max 使用实际的 `max` 参数，不会标成 Ultra，也不会把不支持的 `ultra` 悄悄替换后宣称成功。

修改档位配置后，重新运行 `configure`，再执行 `stop`、`start` 重新加载网关；回到 WorkBuddy 重新选择模型并检查思考强度菜单。可以运行以下命令，逐档检查实际转发值、上游返回值与推理 Token：

```powershell
node verify-reasoning.mjs
# 多模型配置时，指定需要验证的网关模型 ID：
node verify-reasoning.mjs codex-model
```

这是实际模型请求，会消耗少量 Codex 额度。测试方法及其边界见 [VALIDATION.md](VALIDATION.md)。

`start` 启用 Node 的环境代理支持；若配置提供 `networkProxy`，会设置子进程的 HTTP/HTTPS 代理，并让本机回环请求绕过代理。高级配置可设置 `codexAuthFile`、`codexCommand`；默认自动查找当前用户的 Codex 登录文件与命令。环境变量 `WB_CODEX_CONFIG` 可指定另一份网关配置，`WB_CODEX_STATE_DIR` 可指定运行文件目录。

修改网关配置后执行 `stop`、`start` 重新加载。若需要更换端口，先用旧配置执行 `stop` 和 `remove-config`，再修改端口、执行 `configure` 和 `start`，避免旧服务仍占用端口或同名模型指向旧地址。

## 移除与恢复

```powershell
node .\cli.mjs stop
node .\cli.mjs remove-config
```

`remove-config` 只移除本项目声明的模型 ID 与本机接口地址同时匹配的条目，保留其他模型。它不会删除 Codex 登录信息，也不会卸载 WorkBuddy。

`restore-config` 撤销最近一次尚未撤销的 `configure` 或 `remove-config`：仅当目标条目与本项目写入后的状态完全一致时恢复；如果你后来手动改过该条目，会跳过并提示。其他模型和配置字段保持当前状态。每次实际写入前，还会把原始文件备份为同目录的 `models.json.workbuddy-codex-时间戳-PID-随机后缀.bak`。不要直接用老备份覆盖存在后续修改的整份配置。

## 常见问题

- **只能聊天、不能操作文件**：确认 WorkBuddy 选中了 Codex 模型，并启用该模型的“工具调用”。连接测试不能替代实际工具回合验证。
- **极高或 Max 没有出现，或看似与高档相同**：运行 `configure` 同步 `reasoning.supportedEfforts`，再运行 `doctor`。用 `verify-reasoning.mjs` 核验实际请求参数，不能仅凭回答长度判断档位是否生效。
- **401 或登录已过期**：使用 Codex 自带登录流程重新登录 ChatGPT 账号，再重试。不要把账号 token 手动粘贴进 WorkBuddy。
- **429、额度耗尽或某模型不可用**：以当前 Codex 账号的模型权限和限额为准，等待恢复或选择账号可用模型。
- **端口被占用**：先执行 `status`。脚本不会终止占用该端口的其他应用。
- **连接上游失败**：检查系统代理、网关代理配置和 Codex 本身是否能正常使用。网关地址要用 `127.0.0.1`。
- **修改配置没出现**：检查 `--workbuddy-config` 是否指向当前客户端使用的文件，必要时完全退出后重开 WorkBuddy。
- **网络搜索等功能仍有其他费用**：本项目接管配置到本网关的模型请求；WorkBuddy 内置联网服务、连接器等功能按它们自身的规则运行。

## 接口与验证范围

WorkBuddy 侧采用 OpenAI 兼容的 `/v1/chat/completions` 接口，配置完整 URL 并保持 `useCustomProtocol: false`；该开关仅影响地址补全。无需把 WorkBuddy 改成 Anthropic 协议。

验证步骤与边界见 [VALIDATION.md](VALIDATION.md)。离线测试覆盖协议转换、请求生命周期和配置恢复；账号权限、网络连通性及 WorkBuddy 实际文件操作需要在使用环境中单独验证。

可以运行 `node verify-live.mjs` 重复真实工具往返测试；该命令会消耗少量 Codex 额度。离线回归运行 `npm test`，不会调用模型。

当前支持文本、用户图片输入、函数工具、多工具调用、文本工具结果、JSON 输出和流式响应。音频/视频、带图片的工具结果、旧式 `functions` 接口和自定义 `stop` 序列不支持，会明确报错。后端不接受 `temperature`、`top_p`、`max_tokens` 等参数，网关不转发它们，输出长度按模型行为与请求超时限制。推理续轮缓存只保存在内存，重启后不会恢复。

登录凭据由网关只读使用；过期刷新交给 Codex 原生 app-server，网关自身不改写凭据文件。相关官方协议：[Codex app-server 身份认证](https://learn.chatgpt.com/docs/app-server#authentication-modes)。

官方接入说明：[WorkBuddy 模型配置](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Model)、[WorkBuddy AI 接口要求与能力配置](https://intl.cloud.tencent.com/document/product/1316/84496)。
