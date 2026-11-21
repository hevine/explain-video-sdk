# 发布到 npm 公开仓库 · 操作引导

> 目标：把 `waiyu-explain-video` 发布到 <https://www.npmjs.com>，然后在宿主项目中用版本号引用（不再用 `file:` 本地路径）。
> 全程约 10 分钟。所有命令都在 `explain-video-sdk/` 目录内执行。

## 已经替你配好的部分（发布前只需 2 处人工修改）

| 项目 | 当前状态 |
| --- | --- |
| 包名 | `waiyu-explain-video`（已实测未被占用；`@waiyu/*` 不可用，因为 npm 用户 `waiyu` 已被他人注册） |
| 许可 | `"license": "SEE LICENSE IN LICENSE.md"`，`LICENSE.md` 为 NCL-1.0 非商业许可 |
| 发布配置 | `publishConfig.access = public`、`engines.node >= 18` |
| 构建钩子 | `prepack` 自动 build；`prepublishOnly` 自动 typecheck + test（不会发旧产物） |
| 打包范围 | `files: ["dist", "LICENSE.md"]` + 自动 README → **不含 `src/`、`demo/`、`test/`** |
| 源码保护 | 已关闭 sourcemap（避免 `.map` 内嵌 TS 源码）；`.tgz` 已加入 `.gitignore` |
| 产物验证 | 已用 `npm pack` + 临时项目安装验证：ESM / CJS / `react` 子路径 / `styles.css` / `d.ts` 全部可用，包体 29 个文件 |

**你需要手工做的两件事**：

1. 把 `LICENSE.md` 里的 `【请替换为你的商业授权联系邮箱】` 换成真实邮箱；
2. `npm login` 后执行 `npm publish`。

---

## 0. 发布前先确认三件事（别跳过）

### ① 包名是否可用

已实测（2026-11-21）：

| 名称 | 状态 | 说明 |
| --- | --- | --- |
| `waiyu-explain-video` | **未被占用** | 当前配置，无需 org，可直接发布 |
| `@waiyu/explain-video` | **不可用** | npm 用户 `waiyu` 已被他人注册，你无法创建该 scope |
| `explain-video-sdk` / `explain-video` | 未被占用 | 过于通用，不建议 |

如果你要用自己的 scope（例如 `@yourname/explain-video`），必须先在 npm 创建**同名 org 或使用你的用户名**，然后：

```bash
npm pkg set name=@yourname/explain-video
npm pkg set publishConfig.access=public   # 已在 package.json 中；scoped 包必须 public 才能公开安装
```

> 改包名后记得同步宿主项目的 import（`src/main.tsx`、`ExplainVideoPanel.tsx`），或用下一节的切换脚本。

### ② 许可文件里的占位符必须替换

打开 `LICENSE.md`，搜索 `【请替换为你的商业授权联系邮箱】`，换成真实邮箱。
**这一项没改就发布，等于对外给了一个无效的联系方式。**

同时建议补上作者与仓库信息（可选，但影响包页面观感）：

```bash
npm pkg set author="你的名字 <you@example.com>"
npm pkg set repository.type=git
npm pkg set repository.url="git+https://github.com/<you>/explain-video-sdk.git"
npm pkg set homepage="https://github.com/<you>/explain-video-sdk#readme"
npm pkg set bugs.url="https://github.com/<you>/explain-video-sdk/issues"
```

### ③ 确认你要公开源码

npm 公开包 = **源码与构建产物对全世界可读**（tarball 可下载）。

- 本包的 `files` 只含 `dist/` + `LICENSE.md`，`README.md` 自动附带 → **`src/` 不会进 tarball**，但如果你同时公开了 git 仓库，源码仍然公开。
- 发布后**不能随意撤回**（见第 7 节）。若只是内部使用，改用私有 registry 或继续 `file:` 依赖更安全。

---

## 1. 准备账号

1. 注册 / 登录 <https://www.npmjs.com/signup>。
2. **开启 2FA**（Account Settings → Two-Factor Authentication）。npm 对发布操作强制二次验证，提前开好可避免发布到一半卡住。
3. 建议创建 **Granular Access Token** 而不是用密码发布（Settings → Access Tokens → Generate New Token → 勾选 *Read and write*，建议设置过期时间）。

---

## 2. 发布前自检

```bash
cd ~/WorkBuddy/2026-11-21-11-52-51/explain-video-sdk

npm run typecheck        # 类型
npm test                 # 16 个单测
npm run pack:check       # = npm pack --dry-run，会先跑 build，并列出将被打包的文件
```

`pack:check` 的输出要满足：

- 包含 `dist/index.d.ts`、`dist/explain-video.js`、`dist/explain-video.cjs`、`dist/react.js`、`dist/react.cjs`、`dist/react/index.d.ts`、`dist/styles.css`
- 包含 `README.md`、`LICENSE.md`、`package.json`
- **不含** `src/`、`demo/`、`test/`、`node_modules/`、`.data/`
- `package size` 通常在 60–120 kB 量级（gzip 后更小）

再人工扫一遍 README 与 LICENSE：**不应出现本机绝对路径（如 `/Users/...`）、内部项目名、内网地址、密钥**。

---

## 3. 登录

```bash
npm login          # 按提示输入用户名 / 密码 / 邮箱 OTP
npm whoami         # 应输出你的 npm 用户名
npm config get registry   # 必须是 https://registry.npmjs.org/
```

> 若公司配了私服，`registry` 指向别处会导致「发布到错误的地方」。发布时也可显式指定：
> `npm publish --registry=https://registry.npmjs.org/`

---

## 4. 发布

```bash
npm publish
```

- 无 scope 的包默认就是 public，`publishConfig.access=public` 只是显式声明。
- 发布时会自动执行 `prepublishOnly`（typecheck + test）与 `prepack`（build），所以**不会把旧 `dist` 发出去**。

**首次发布成功后立刻验证：**

```bash
npm view waiyu-explain-video version dist.tarball
npm view waiyu-explain-video license
```

再在**临时目录**做一次真实消费测试（关键：验证 `exports` 映射与 `dist` 完整性）：

```bash
mkdir -p /tmp/ev-consume && cd /tmp/ev-consume
npm init -y
npm i waiyu-explain-video react react-dom
node -e "import('waiyu-explain-video').then(m=>console.log('core ok:', typeof m.computeTimeline))"
node -e "import('waiyu-explain-video/react').then(m=>console.log('react ok:', typeof m.ExplainVideoPlayer))"
ls node_modules/waiyu-explain-video/dist/styles.css
```

三条都通过，才算真正发布成功（包能装、能 import、样式能引）。

---

## 5. 版本管理

本项目处于 `0.x`，语义化版本约定：`0.MINOR.PATCH`，**MINOR 表示可能不兼容的协议变更**。

```bash
npm version patch -m "chore(release): %s"   # 0.1.0 -> 0.1.1  修 bug
npm version minor -m "chore(release): %s"   # 0.1.1 -> 0.2.0  新增分镜类型/协议字段
npm version major -m "chore(release): %s"   # 进入 1.0.0
git push --follow-tags
npm publish
```

发版清单（建议固化成习惯）：

1. 改 `src/types.ts` 协议 → 同步 `test/`、`demo/`；
2. 若是破坏性变更，在 README 加「迁移说明」；
3. `npm run pack:check`；
4. `npm version ...` → `npm publish` → 验证安装；
5. 提醒宿主升级依赖。

---

## 6. 宿主项目如何换成 npm 版本

发布后，在主项目里有两种方式（本仓库已提供切换脚本）：

```bash
cd ~/WorkBuddy/2026-11-04-12-41-53/waiyu-baodian

# 切到 npm 版本（默认 ^<package.json 里的 version>，也可显式指定）
node scripts/switchExplainSdk.mjs npm
node scripts/switchExplainSdk.mjs npm 0.1.0

# 切回本地 file: 依赖（边改 SDK 边联调时用）
node scripts/switchExplainSdk.mjs local

# 只改 package.json 不装依赖
node scripts/switchExplainSdk.mjs npm --no-install
```

切换后务必回归：

```bash
npm run typecheck && npm run build
```

> 之所以保留 `local` 模式：改 SDK 时用本地链接能秒级热更新；发版验证与 CI 用 npm 版本更贴近真实用户环境。

---

## 7. 更新、废弃与撤回

| 需求 | 做法 | 注意 |
| --- | --- | --- |
| 修 bug | 提版本 + `npm publish` | 旧版本仍然可安装 |
| 版本有问题想让人别装 | `npm deprecate waiyu-explain-video@0.1.0 "该版本存在 X 问题，请升级到 0.1.1"` | **推荐做法**，保留可复现性 |
| 彻底删除 | `npm unpublish waiyu-explain-video@0.1.0` | 仅 **发布后 72 小时内** 可自由撤回；超时需向 npm 申诉，且 24h 内同名不可重发 |
| 删除整包 | `npm unpublish waiyu-explain-video --force` | 限制更严，可能被拒 |

**结论：第一次发布前一定要用 `pack:check` 和临时目录安装验证过。npm 不是可以随便回滚的地方。**

---

## 8. 常见报错对照

| 报错 | 含义 | 处理 |
| --- | --- | --- |
| `E401` / `ENEEDAUTH` | 未登录或 token 失效 | `npm login` 或换 token |
| `E403 Forbidden` / `you do not have permission` | 包名/scope 不属于你 | 换包名，或先创建 org |
| `E402 Payment Required` | 试图把 scoped 包发成私有但账号无私有额度 | `--access public` |
| `E404 Not Found`（publish 时） | scope 不存在或无权限 | 先 `npm org create <scope>` |
| `E409 Conflict` | 该版本号已存在 | 提版本号，不可覆盖已有版本 |
| `E426` / `EOTP` | 需要 2FA 一次性验证码 | 重新执行，输入 OTP |
| `EPRIVATE` | package.json 里有 `"private": true` | 删除该字段（本包已无） |
| 发布成功但装不上 | `files` 漏了产物 / `exports` 路径写错 | `npm pack` 解开 tarball 对照 `dist/` 实际文件名 |

---

## 9. CI 自动发布（可选，团队协作时建议）

```yaml
# .github/workflows/publish.yml
name: publish
on:
  push:
    tags: ['v*']
jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write          # 用于 provenance 签名
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          registry-url: https://registry.npmjs.org
      - run: npm ci
      - run: npm run typecheck && npm test
      - run: npm publish --provenance --access public
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

`--provenance` 会在包页面显示「Built and signed on GitHub Actions」，显著提升可信度。Token 放仓库 Secrets，**绝不写进 `.npmrc` 提交**。

---

## 10. 合规提醒（重要，请读完）

你提到「加上非商用备注就不涉及合规问题」。这里需要把话说清楚：

**非商用声明只限制「别人怎么用」，不减少你自己的合规义务。** 它解决的是「授权范围」，不是「合法性」。

三条实务影响，建议你权衡后再决定是否真的用非商用：

1. **非商用不是开源许可。** 它不符合 OSI 定义，很多公司的依赖扫描工具会把 `NCL` 类许可标为「需法务审批」，反而降低第三方采用意愿。若目标是「让别人用、建立生态」，MIT / Apache-2.0 更合适；若目标是「只给自己用、防止别人商用」，那**不发布**才是最干净的方案。
2. **对你自己没有额外保护，但可能带来尽调麻烦。** 许可第 4.2 条已写明「著作权人及其关联产品不受非商业限制」，你自用是安全的。但若产品将来融资或被收购，尽调会看到「核心依赖为非商业许可」，需要额外解释权属（即便权利人就是你）。
3. **公开即不可逆。** 发布 72 小时后无法撤回，源码/产物永久可下载。若 SDK 里含商业策略（例如分镜编排的教学方法论），公开等于送出。

如果你的真实目的是「**防止别人拿去做竞品，同时自己商用**」，更稳的组合是：

- **方案 A（推荐）**：`PolyForm Noncommercial 1.0.0`（成熟的非商业许可模板，国际可识别）+ 保留第 4.2 条自用例外；
- **方案 B**：`AGPL-3.0` + 商业双许可（用强 copyleft 逼商用者付费，同时自己可闭源商用）；
- **方案 C**：不公开发布，用**私有 registry**（Verdaccio / GitHub Packages private）或继续 `file:` / git submodule。

无论选哪种，请确认 `LICENSE.md` 的第 4.1 条留下了**真实可用的商业授权联系方式**，否则「需授权」在实操上等于「无法授权」。

> 以上为工程视角的风险提示，不构成法律意见。正式对外发布前，建议让法务过一遍许可文本，尤其是「商业用途」的定义范围。

---

## 11. 一页速查

```bash
# 自检
npm run typecheck && npm test && npm run pack:check

# 替换 LICENSE.md 里的联系邮箱占位符 → 检查 README 无本地路径

# 登录并发布
npm login && npm whoami && npm publish

# 验证
npm view waiyu-explain-video version
mkdir -p /tmp/ev-consume && cd /tmp/ev-consume && npm init -y \
  && npm i waiyu-explain-video react react-dom \
  && node -e "import('waiyu-explain-video').then(m=>console.log(typeof m.computeTimeline))"

# 宿主切换
cd ~/WorkBuddy/2026-11-04-12-41-53/waiyu-baodian
node scripts/switchExplainSdk.mjs npm
npm run typecheck && npm run build
```
