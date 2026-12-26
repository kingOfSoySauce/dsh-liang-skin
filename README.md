# 滑动变祖 · DeepSeek Harness 皮肤

[![npm 版本](https://img.shields.io/npm/v/@leon___/dsh-client-liang-intensity-skin.svg?style=flat)](https://www.npmjs.com/package/@leon___/dsh-client-liang-intensity-skin) [![npm 月下载量](https://img.shields.io/npm/dm/@leon___/dsh-client-liang-intensity-skin.svg?style=flat)](https://www.npmjs.com/package/@leon___/dsh-client-liang-intensity-skin)

拖动输入框旁的滑块，从「小难梁」一路拉到「梁祖」。默认会同步调整模型的思考等级，也可以只换外观。

**[安装](#安装)** · [滑块演示](#滑块演示) · [只换外观](#外观开关) · [常见问题](#常见问题) · [在皮肤市场查看](https://kingofsoysauce.github.io/dsh-skin-market/s/king-of-soy-sauce.liang-intensity/)

<a id="效果展示"></a>
<p align="center">
  <img src="docs/preview.png" alt="原版梁祖，黑金界面和输入框旁的思考等级滑块" width="100%">
</p>

## 安装

<a id="方法二推荐安装皮肤市场插件后搜索滑动变祖一键安装"></a>

先停用其他会改变界面外观的皮肤，避免样式冲突。Web 和官方 Desktop 各自管理插件，请在你实际使用的一端安装。

- **已有[皮肤市场](https://github.com/kingOfSoySauce/dsh-skin-market#manual-update)**　在「设置 → 皮肤市场」搜索「滑动变祖」，点击「安装」并按提示启用。
- **官方 Desktop**　打开「插件 → 添加插件」，输入下面的包名。安装并启用后，完全退出桌面应用再重新打开。

```text
@leon___/dsh-client-liang-intensity-skin
```

<a id="方法三-或者命令安装运行前请关闭其他皮肤插件避免冲突"></a>
<a id="cli-install"></a>
<a id="命令安装"></a>
<a id="方式一从-npm-安装推荐"></a>
**DSH Web**　在终端运行以下命令，完成后重启 DSH Web。

```sh
dsh plugin --profile web add @leon___/dsh-client-liang-intensity-skin
```

<a id="方法一-提示词安装"></a>
<details>
<summary>让 Agent 检查冲突并安装（仅限 Web，展开后复制提示词）</summary>

```text
请帮我在 DeepSeek Harness 的 web profile 安装“滑动变祖”。先确认我使用的是 Web 版和当前实际的 web profile。若是官方 Desktop 或无法确定，请停下来问我，不要执行 Web 命令。

1. 只读核对 web profile 的 package.json 中的 dependencies 和 dsh.profile.bundles，以及宿主显示的实际启用状态。不要读取 .env、凭据、聊天记录或含密钥的配置，不要输出完整配置。
2. 根据已启用插件的名称、描述和 dsh.client / dsh.bundle 声明识别其他皮肤、主题或外观插件。排除 @deepseek-ai/dsh-base、@deepseek-ai/dsh-web-app、dsh-skin-market 和目标包 @leon___/dsh-client-liang-intensity-skin。
3. 若发现其他已启用的皮肤，列出名称并提醒我先停用。若无法排除冲突，先向我确认。上述两种情况都不要直接安装或修改配置。
4. 确认没有冲突后告诉我检查结果，再执行：
dsh plugin --profile web add @leon___/dsh-client-liang-intensity-skin
5. 安装后确认同一 profile 的 dependencies 和 dsh.profile.bundles 中都有目标包，检查包内 dsh.client、dsh.bundle 和 liang-intensity-skin 加载项。缺少任何一项都要说明，不要把安装成功当成界面已经生效。
6. 告诉我如何自行重启 DSH Web。不要替我停进程、重启或安装、停用、卸载其他皮肤。
```

</details>

<details>
<summary>通过指定版本、GitHub、压缩包或本地目录安装（仅限 Web）</summary>

默认安装 npm 上的最新版本。需要固定版本时，在包名后加版本号，例如 `@leon___/dsh-client-liang-intensity-skin@0.1.21`。

<a id="方式二从-github-安装最新版"></a>

**从 GitHub 安装主分支**

主分支可能包含还没发布到 npm 的改动。

```sh
dsh plugin --profile web add 'github:kingOfSoySauce/dsh-liang-skin'
```

<a id="方式三从-tarball-安装"></a>

**从 tarball 安装**

[GitHub Releases](https://github.com/kingOfSoySauce/dsh-liang-skin/releases) 里的安装包只到 `0.1.12`。较新版本从 npm 下载，以下以 `0.1.21` 为例。

```sh
curl -fL -o dsh-client-liang-intensity-skin-0.1.21.tgz \
  "https://registry.npmjs.org/@leon___/dsh-client-liang-intensity-skin/-/dsh-client-liang-intensity-skin-0.1.21.tgz"
dsh plugin --profile web add ./dsh-client-liang-intensity-skin-0.1.21.tgz
```

<a id="方式四克隆后从本地路径安装开发迭代"></a>

**从本地目录安装**

```sh
git clone https://github.com/kingOfSoySauce/dsh-liang-skin.git
cd dsh-liang-skin
dsh plugin --profile web add .
```

在克隆目录运行 `add .` 会链接到这个目录。修改源码后运行 `npm run build` 并重启 DSH Web 即可。

### 验证与重启

先等手头的任务结束。在原来运行 DSH Web 的终端按 Ctrl+C，再运行 `dsh web`。重新打开「设置」检查「滑动变祖」入口。使用自定义端口时沿用原来的启动参数。

</details>

## 滑块演示

从「小难梁」滑到「梁祖」，人物会随滑块变化，到了「梁神」这一档，界面就会从浅色切换成黑金色。

<p align="center">
  <img src="docs/slider.gif" alt="在 DSH Web 中拖动原版滑块，从小难梁到梁祖，途中停在梁子，再滑回起点" width="100%">
  <br>
  <sub>查看静态大图　<a href="docs/slider-low.webp">小难梁</a> · <a href="docs/slider-mid.webp">梁子</a> · <a href="docs/preview.png">梁祖</a></sub>
</p>

## 外观开关

打开 **设置 → 滑动变祖**，也可以从 **插件 → 滑动变祖** 进入。开关即时生效，偏好保存在当前浏览器或客户端。

- **只想换外观**　关闭「绑定思考等级」，拖动滑块就能试遍不同造型，模型档位保持不变。
- **想切到首图的黑金外观**　保持原版人物，关闭「绑定思考等级」和「背景遮罩」，再把滑块拉到最右端。
- **想恢复原来的界面**　关闭「启用滑动变祖」。其他设置会保留，下次可以直接打开。

<a id="交互规则"></a>

**如果开启了「绑定思考等级」**，拖动时先预览外观，松手后才会选择最近的模型档位。在支持智能体团队的会话中，滑到标有「智能体团队」的终点会同时选择最高思考档并开启团队，退回普通档会关闭团队。如果不希望滑块控制团队，请先关闭「滑块绑定智能体团队」。

<details>
<summary>查看全部设置、默认值和档位规则</summary>

### 插件设置

| 开关 | 默认 | 作用 |
| --- | --- | --- |
| 启用滑动变祖 | 开 | 控制皮肤整体外观，关闭后仍能进入设置。 |
| 绑定思考等级 | 开 | 让滑块和模型的思考档位联动。 |
| 滑块绑定智能体团队 | 开 | 绑定思考等级且会话支持团队时，增加一个团队档。 |
| 31 档细分 | 关 | 可停在 0–30 的每一级外观。模型仍使用它本身支持的思考档位。 |
| 隐藏滑块 | 关 | 隐藏输入框旁的滑块，绑定时外观仍跟随模型档位。 |
| 背景遮罩 | 开 | 降低人物背景对文字的干扰。 |
| 不透明面板 | 关 | 让输入框、气泡、菜单和卡片更容易看清。 |
| 仙侠风 | 关 | 切换人物造型，粒子效果单独控制。 |
| 粒子效果 | 关 | 在人物背景上显示装饰粒子。 |
| 空闲时淡化 | 关 | 空闲时淡化人物，生成回复或拖动时突出人物。 |

普通模型档位会均匀分布在滑轨上。例如不含团队档时，三个档位分别落在 0、15、30。外观从第 24 级开始切换为黑金配色。键盘操作结束或滑块失去焦点时也会提交选择。

</details>

<a id="更新"></a>
<a id="卸载"></a>
<details>
<summary>更新或卸载</summary>

在「设置 → 滑动变祖」中点「检查更新」，核对目标版本后再更新。更新会保留外观偏好。若 Desktop 拒绝覆盖安装，可从皮肤市场更新，再按提示重启。

官方 Desktop 在插件管理器卸载。DSH Web 可运行下面的命令，完成后重启 Web。

```sh
dsh plugin --profile web remove @leon___/dsh-client-liang-intensity-skin
```

</details>

## 常见问题

**没有滑块？** 先检查「启用滑动变祖」已开启、「隐藏滑块」已关闭。绑定模式下，模型需要至少两个可选思考档位。只想看外观，可以关闭绑定。向指定子智能体发送消息时不显示滑块。

**弹窗文字看不清？** 先试试「不透明面板」。如果是背景人物太抢眼，打开「背景遮罩」或「空闲时淡化」。

<details>
<summary>触屏拖动、空闲时人物缩小、第三方插件弹窗</summary>

npm `0.1.21` 尚未包含主分支中的[触屏拖动修复](https://github.com/kingOfSoySauce/dsh-liang-skin/pull/28)、[空闲时保持人物原尺寸](https://github.com/kingOfSoySauce/dsh-liang-skin/issues/29)和[第三方弹窗配色修复](https://github.com/kingOfSoySauce/dsh-liang-skin/pull/27)。在已包含触屏修复的版本中，可点按滑轨跳到指定位置，或按住滑块拖动。遇到空闲时人物缩小，可以先关闭「空闲时淡化」。

</details>

<details>
<summary>Web 安装失败、找不到 pnpm 或端口被占用</summary>

- npm 安装使用预构建包，无需执行本包的构建脚本。遇到构建拦截时，先核对报错中的具体依赖和版本，不要放开全局限制。
- 从 npm 安装需要能访问 npm registry，从 GitHub 安装需要能访问 GitHub 和 codeload。提示缺少 pnpm 时，请确认运行 DSH 的终端能找到 `pnpm`。
- 默认端口 3080 被占用时，先确认原来的 DSH Web 是否还在运行。也可以用 `dsh web --port <端口号>` 选择其他端口。

</details>

<a id="windows-desktop-故障诊断"></a>
<details>
<summary>Windows Desktop 上人物异常、遮罩失效或滑块无反应</summary>

打开 DSH 的开发者工具（可尝试 Ctrl+Shift+I），在 Console 中运行[诊断脚本](scripts/dsh-liang-diagnostic.js)。脚本会打印 `[dsh-liang-diagnostic]` 和诊断结果，并尝试复制到剪贴板。

- `document.bodyData.liangSkin` 为空时，先检查插件和皮肤开关。
- `nodes.portrait.naturalWidth` 为 0 时，检查资源路径和安装包。
- `nodes.scrim.display` 为 `block` 时，可以在「设置 → 滑动变祖」关闭「背景遮罩」对比。
- 如果 `stacks` 中有不透明面板遮住人物，请记录对应节点的背景色、透明度和层级。

结果包含站点来源、设备信息和资源路径。请先检查并删去个人信息，再附上 Desktop 和皮肤版本[反馈问题](https://github.com/kingOfSoySauce/dsh-liang-skin/issues)。Windows 原生效果仍需实机反馈。

</details>

<a id="本地开发"></a>
<details>
<summary>本地开发和兼容性测试</summary>

```sh
npm install
npm test
npm run build
npm run test:compatibility
```

修改客户端源码后，提交重新构建的 `lib/client.js` 和 source map。浏览器测试使用本机 Chrome 或 Chromium，可用 `CHROME_PATH` 指定可执行文件。[兼容性测试](docs/compatibility-validation.md)使用模拟宿主布局，官方 Desktop 需要另外实测。

</details>

<a id="更多-dsh-皮肤"></a>

## 微信交流群

和[皮肤市场](https://kingofsoysauce.github.io/dsh-skin-market/)的用户、作者一起聊皮肤。欢迎晒出你最喜欢的档位，分享前记得遮住聊天内容和账号信息。

<p align="center">
  <a href="https://github.com/kingOfSoySauce/dsh-skin-market#微信交流群"><img width="188" src="https://raw.githubusercontent.com/kingOfSoySauce/dsh-skin-market/main/docs/assets/wechat-group.png" alt="用微信扫码加入 DSH 皮肤市场交流群"></a>
</p>

群码过期了？到[皮肤市场讨论区](https://github.com/kingOfSoySauce/dsh-skin-market/discussions/9)提醒我换码。

## 请作者喝杯咖啡

如果滑动变祖给你带来了点乐趣，欢迎请我喝杯咖啡，支持我继续维护这款皮肤。

<p align="center">
  <img width="220" src="docs/support-wechat.png" alt="微信支付，赞赏滑动变祖插件作者">
  <img width="220" src="docs/support-alipay.png" alt="支付宝，赞赏滑动变祖插件作者">
</p>

## 灵感与素材来源

「滑动变祖」的视觉创意和原版人物素材来自 [Lichtspektrum/liang-intensity-calibrator](https://github.com/Lichtspektrum/liang-intensity-calibrator)。本插件将原项目的 0–30 强度轴接入 DeepSeek Harness 的思考等级选择。

可选的仙侠风人物由 [@so2bin](https://github.com/so2bin) 在 [#21](https://github.com/kingOfSoySauce/dsh-liang-skin/pull/21) 中提供，后续在 [#22](https://github.com/kingOfSoySauce/dsh-liang-skin/pull/22) 中做成独立开关。两套人物各有 24 张图片，随插件提供，无需另行下载。
