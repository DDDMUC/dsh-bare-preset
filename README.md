# dsh-bare-preset

「裸模模式」agent 预设，做成一个**插件**（自己向 `agentPresets` 注册），顺手把宿主强加给 agent 的运行时开销一并剪掉。

## 安装

```
npm:  dsh-bare-preset@0.2.2
repo: https://github.com/DDDMUC/dsh-bare-preset
```

装法二选一：

1. **插件管理器**里搜 `dsh-bare-preset`，装上启用（这会往 profile 的 `dependencies` + `dsh.profile.bundles` 里登记）。
2. 手工改 `~/.dsh/profiles/<profile>/package.json`：`dependencies` 加
   `"dsh-bare-preset": "0.2.2"`（或 `"github:DDDMUC/dsh-bare-preset"`），
   `dsh.profile.bundles` 数组里加 `"dsh-bare-preset"`，然后重启。

重启后预设选择器里会出现 **「裸模模式」**（id `bare`），跟它开一个新会话即可。

## 为什么不用预设目录 + bundle patch

那些坑都踩过：bundle patch 里的行要注册进 registry，而 registry 用它**自己的** baseUrl 解析相对路径（`./persona-file.mjs` 直接 import 失败，预设从选择器里消失）；`id` 必须是字符串；声明归属还要和「预设工作台」的运行时声明抢所有权。

现在这个包自己做主：激活时 `presets.register()`，卸载时注销。组合里的提示词行用包内绝对 file URL，没有任何路径歧义。

## 剪掉的三层

| 层 | 谁加的 | 手段 | 省 |
|---|---|---|---|
| 系统提示词 | — | 人设行 `complete: true` + 空文本，`suppressRuntimeContext()` | 全部 |
| 全局工具 | 宿主各插件 | `tools.restrict({ allow: [] })`（persona 行） | 全部 |
| agent 本层注册的**所有**工具 | 任何插件用 `agent.ctx.tools.register()` 塞的（Agent Teams 的 9 个是其中之一） | 把注册对象的 `when` 换成恒假，`resolve()` 的 admit 阶段剔除；只动本层，不碰全局 | ~1.5K token |
| 所有 runtime context | `working-directory`、`tool-agent-team`、沙盒/审批、时长…… | 本层的 `required` 翻 false；祖先/全局层的在本层放 `required:false` 的影子 | ~90 token |

最后一项全部滤掉后，`joinContextSections([])` 是空串，`project()` 返回 `undefined`，那条 runtime-context user 消息整条不出现。注意**不能**在 `agent/pre-step` 里删它 —— agent-loop 在 append 之前会 `refreshContext` + `project` 重新算一遍，删的和追加的不是同一份。

## 剪裁是「全清」，不是名单

早期版本按名字剪（9 个团队工具 + 2 个 context），后来改成按**位置**剪：

- 工具：`tools.layers.peek(agent).tools` 里的每一条（agent 本层）都 deny；全局工具由 `tools.restrict` 负责。
- context：`layers.merge(agent, l => l.contexts)` 里除本层之外的每一条都在本层放 `required:false` 的影子；本层的直接翻 `required`。

所以以后哪个插件往 agent 作用域里注册工具或 context，都会在下一轮 `turn/start`（早于 `tools.resolve` 与上下文装配）被清掉，不需要改代码。

## 开关

- `noTools`（组合里 persona 行的 config）—— 关掉就不做全局工具 restrict
- **`keepTools`（插件 config，白名单）** —— 默认全清；想给 bare 留几个 agent 本层的工具，改 profile 里这一行的 `config` 即可，不用碰源码：

```yaml
- insert:
    - id: bare-preset
      name: dsh-bare-preset
      config:
        keepTools:
          - working_directory
```

  配置在插件加载时读取，改完重启（或重载该行）生效；名字写错不会报错，只是不匹配而已。

## 预期效果

同一 profile 下 `standard` 会话首步约 19K token；本预设约 **15–20 token**（你的那句话 + 服务端角色标记）。
## 备注

- `tools.restrict` / `when` / `required` 三处都是改注册对象本身（registry 返回的是真身，不是副本），不落盘；插件重载后由 `agent/created` 与 `turn/start` 重新施加。DSH 升级若改了内部结构，表现是"工具/上下文又冒出来"，不会崩。
- 预设 id 是 `bare`。
