# 发布到 npm · 组织 `@waiyubaodian` 一步步引导

> 目标：把 **`@waiyubaodian/explain-video@0.1.0`** 发布到 <https://www.npmjs.com>，然后在宿主项目里用版本号引用（不再用 `file:` 本地路径）。
> 所有命令都在 `explain-video-sdk/` 目录里执行。全程约 10 分钟，其中 6 分钟是等 `npm login` 的浏览器验证。

## 现状（已经替你做完的部分）

| 项目 | 状态 |
| --- | --- |
| 包名 | `@waiyubaodian/explain-video`（org `@waiyubaodian` 已在 npm 存在，当前 0 个包 —— 已核实） |
| 版本 | `0.1.0`（首次发布用 `0.1.0` 是正确的起点，不要跳 `1.0.0`） |
| 发布配置 | `publishConfig.access = public` + `registry = https://registry.npmjs.org/` |
| 许可 | `"license": "SEE LICENSE IN LICENSE.md"`（NCL-1.0 非商业 + 4.2 著作权人自用例外） |
| 构建钩子 | `prepack` 自动 build、`prepublishOnly` 自动 typecheck + test（不会把旧产物发出去） |
| 打包范围 | `files: ["dist","LICENSE.md"]` + 自动 README → **29 个文件 / 32.7 kB**，不含 `src/`、`demo/`、`test/` |
| 源码保护 | sourcemap 已关（`SDK_SOURCEMAP=1` 才开），tarball 内无 `.map`、无 `.ts` 源文件 |
| tarball 实测 | `waiyubaodian-explain-video-0.1.0.tgz` 装进空项目，ESM(17 导出) / CJS / `/react` / `styles.css` / `.d.ts` 五项全通 |
| 单测 | 16 passed；`tsc --noEmit` 无错 |

**只剩两件事需要你亲手做：**

1. 把 `LICENSE.md` 里的 `【请替换为你的商业授权联系邮箱】` 换成真实邮箱；
2. `npm login` 之后执行 `npm publish`。

---

## 第 0 步 · 替换许可文件里的联系邮箱（必做，1 分钟）

```bash
cd /Users/zhua/workSpace/projects/explain-video-sdk
grep -n "请替换为你的商业授权联系邮箱" LICENSE.md
```

第 61 行形如：

```
　　联系方式：**【请替换为你的商业授权联系邮箱】**
```

改成：

```
　　联系方式：**license@your-domain.com**
```

**为什么必须先改**：这是一份「商业用途需另行授权」的许可，联系方式是唯一授权入口。留着占位符发布，等于对外声明「想付钱也找不到人」，授权条款在实务上无法履行。

顺手核对 README 里没有本机绝对路径与内部项目名：

```bash
grep -rn "/Users/\|waiyu-baodian\|localhost" README.md LICENSE.md || echo "干净"
```

---

## 第 1 步 · 发布前自检（2 分钟）

```bash
npm run typecheck && npm test && npm run pack:check
```

刚才已实测通过，你只要确认 `pack:check` 的输出里：

- ✅ 有 `dist/index.d.ts`、`dist/explain-video.js`、`dist/explain-video.cjs`、`dist/react.js`、`dist/react.cjs`、`dist/react/index.d.ts`、`dist/styles.css`
- ✅ 有 `README.md`、`LICENSE.md`、`package.json`
- ❌ 没有 `src/`、`demo/`、`test/`、`node_modules/`、`.data/`
- `total files: 29`、`package size: 32.7 kB` 左右

> `pack:check` 是 `npm pack --dry-run`，**不落文件、不发布**，纯预览。

---

## 第 2 步 · 登录并确认权限（3 分钟）

```bash
npm login
```

按提示依次输入：**用户名 → 密码 → 邮箱 6 位 OTP**（或浏览器里点授权）。

```bash
npm whoami                          # 必须输出你的 npm 用户名
npm config get registry             # 必须是 https://registry.npmjs.org/
```

未登录时 `npm whoami` 会报 `ENEEDAUTH` —— 这就是当前这台机器的状态，所以这一步不能跳。

### 确认你对 `@waiyubaodian` 有发布权

两种合法情况：

**情况 A：`@waiyubaodian` 是你账号自己创建的 org**（最常见）
→ `npm whoami` 输出 org 的 owner 账号即可直接发。

**情况 B：org 是别人建的，你是成员**
→ 必须拥有该包的 **write 权限**：

```bash
npm org ls waiyubaodian                 # 列出 org 成员与角色
npm access list packages @waiyubaodian  # 列出 org 下已有的包
```

若 `npm publish` 之后报 `E403 ... you do not have permission`，就是权限没给到：让 org owner 在 npm 网页 → Org Settings → Members 里把你的角色设为 **developer** 或 **owner**。

> **强烈建议先开 2FA**（npmjs.com → Account Settings → Two-Factor Authentication）。npm 对 `publish` 强制二次验证，提前开好可以避免发布卡在最后一步。发布时若提示 `EOTP`，重新执行 `npm publish` 并输入新的 6 位码即可。

---

## 第 3 步 · 发布（1 分钟）

```bash
npm publish --access public
```

三条关键说明：

1. **`access` 其实已写在 `package.json` 里**（`publishConfig.access = "public"`），可以只敲 `npm publish`；首次发布建议显式带上 `--access public`，避免任何配置读取差异。
2. **scoped 包默认是 private**。不加 `public` 会报 `E402 Payment Required`（私有包要付费）。你是要公开给别人装，必须 public。
3. 发布时会自动跑 `prepublishOnly`（typecheck + 16 个单测）与 `prepack`（build）。**任何一步失败都会中断发布**，不会把半成品推上去。

成功时输出类似：

```
npm notice 📦  @waiyubaodian/explain-video@0.1.0
npm notice total files: 29
+ @waiyubaodian/explain-video@0.1.0
```

---

## 第 4 步 · 立即验证（3 分钟，别省）

### ① registry 侧

```bash
npm view @waiyubaodian/explain-video version license dist.tarball
npm view @waiyubaodian/explain-video dist.unpackedSize
```

期望：`0.1.0`、`SEE LICENSE IN LICENSE.md`、一个 `https://registry.npmjs.org/...tgz` 链接。

网页（约 1–2 分钟后生效）：<https://www.npmjs.com/package/@waiyubaodian/explain-video>

### ② 真实消费侧（这一步才算真发布成功）

```bash
rm -rf /tmp/ev-consume && mkdir -p /tmp/ev-consume && cd /tmp/ev-consume
npm init -y
npm i @waiyubaodian/explain-video react react-dom

node -e "import('@waiyubaodian/explain-video').then(m=>console.log('core:',typeof m.computeTimeline, Object.keys(m).length+' exports'))"
node -e "console.log('cjs:', typeof require('@waiyubaodian/explain-video').validateVideo)"
node -e "import('@waiyubaodian/explain-video/react').then(m=>console.log('react:', typeof m.ExplainVideoPlayer))"
ls node_modules/@waiyubaodian/explain-video/dist/styles.css
```

四项都要过：

| 检查 | 期望 |
| --- | --- |
| core ESM | `core: function 17 exports` |
| CJS | `cjs: function` |
| `/react` 子路径 | `react: object`（lazy 组件） |
| 样式文件 | 路径存在 |

> 这四条命令我已在本地用 `waiyubaodian-explain-video-0.1.0.tgz` 跑过，结果与上表一致。发布后换成 registry 再跑一遍，等于验证了 `exports` 映射与 `files` 清单在真实安装路径下无误。

---

## 第 5 步 · 让宿主项目改成 npm 版本（2 分钟）

```bash
cd /Users/zhua/workSpace/projects/waiyu-baodian

node scripts/switchExplainSdk.mjs npm          # 依赖改成 ^0.1.0，并自动迁移所有 import
npm run typecheck && npm run build             # 必须回归
```

脚本会做三件事：① 把 `package.json` 里 `file:` 依赖换成 `^0.1.0`；② 把代码里旧包名（`waiyu-explain-video` / `@waiyu/explain-video`）批量迁移成 `@waiyubaodian/explain-video`；③ 执行 `npm install`。

回退到本地联调（改 SDK 时代码秒级热更新）：

```bash
node scripts/switchExplainSdk.mjs local
```

> **为什么两种模式都保留**：`local` 适合一边改 SDK 一边调宿主；`npm` 才贴近真实用户环境，发版验证与 CI 必须用 `npm` 模式。

回归通过后，建议在浏览器里实际点开一次【精读 → 解题答疑视频】tab，确认播放、seek、改稿都正常 —— 依赖解析对了不代表运行时对。

---

## 第 6 步 · 后续发版

`0.x` 阶段语义化版本约定：`0.MINOR.PATCH`，**MINOR 表示可能不兼容的协议变更**（`ExplainVideo` / `Shot` 结构变动算 MINOR，不是 PATCH）。

```bash
npm version patch -m "chore(release): %s"   # 0.1.0 -> 0.1.1  修 bug
npm version minor -m "chore(release): %s"   # 0.1.1 -> 0.2.0  新增分镜类型/协议字段
git push --follow-tags
npm publish
```

发版清单（建议固化成习惯）：

1. 改 `src/types.ts` 协议 → 同步 `test/`、`demo/`；
2. 破坏性变更在 README 加「迁移说明」；
3. `npm run pack:check`；
4. `npm version ...` → `npm publish` → 第 4 步验证；
5. 通知宿主升级（`node scripts/switchExplainSdk.mjs npm <新版本>`）。

---

## 第 7 步 · 发错了怎么办

| 需求 | 做法 | 注意 |
| --- | --- | --- |
| 修 bug | 提版本 + `npm publish` | 旧版本仍可安装，推荐路线 |
| 想让别人别装某版本 | `npm deprecate @waiyubaodian/explain-video@0.1.0 "存在 X 问题，请升级 0.1.1"` | **推荐**，保留可复现性 |
| 单版本撤回 | `npm unpublish @waiyubaodian/explain-video@0.1.0` | 仅 **发布后 72 小时内** 可自由撤回；超时需申诉，且 24h 内同名不可重发 |
| 整包删除 | `npm unpublish @waiyubaodian/explain-video --force` | 限制更严，大概率被拒 |

**结论：npm 不是能随便回滚的地方。第一次发布前务必完成第 1 步与第 4 步的验证。**

---

## 常见报错对照（scoped 包专属已标 ⭐）

| 报错 | 含义 | 处理 |
| --- | --- | --- |
| `ENEEDAUTH` | 未登录 | `npm login` |
| `E401` | token 失效 | 重新 `npm login` 或换 token |
| ⭐ `E403 you do not have permission` | 你对 `@waiyubaodian` 没有该包写权限 | 让 org owner 给 developer/owner 角色 |
| ⭐ `E404 Not Found`（publish 时） | scope 拼错或 org 不存在 | 核对 `waiyubaodian` 拼写、`npm org ls waiyubaodian` |
| ⭐ `E402 Payment Required` | scoped 包被当私有包发 | 加 `--access public` |
| `E409 Conflict` | 该版本号已存在 | 提版本号，**不能覆盖已发布版本** |
| `E426` / `EOTP` | 需要 2FA 验证码 | 重新执行，输入新的 6 位码 |
| `EPRIVATE` | package.json 有 `"private": true` | 删掉该字段（本包已无） |
| 发布成功但装不上 | `files` 漏产物 / `exports` 路径错 | `npm pack` 解开 tarball，对照 `dist/` 实际文件名 |

---

## 合规提醒（发布前请读完这 6 行）

**非商用声明只约束「别人怎么用」，不减少你自己的合规义务。** 它解决授权范围，不解决合法性。

1. **NCL 不是开源许可**（不符合 OSI 定义）。很多公司的依赖扫描会把 `NCL` 标为「需法务审批」，会降低第三方采用意愿。要生态选 MIT/Apache-2.0；要独占就**别公开发布**。
2. **对你自己无额外保护，但可能带来尽调麻烦**：`LICENSE.md` 第 4.2 条已写明著作权人及其关联产品不受非商业限制，你自用安全；但将来融资/被收购时，尽调会看到「核心依赖为非商业许可」，需要额外说明权属。
3. **公开即不可逆**：72 小时后无法撤回，产物永久可下载。若分镜编排的教学方法论本身是商业资产，公开等于送出。

更稳的三种组合（按目的选）：

- **A（推荐，若坚持非商用）**：迁移到成熟模板 `PolyForm Noncommercial 1.0.0`，保留 4.2 自用例外；
- **B（防竞品 + 自己商用闭源）**：`AGPL-3.0` + 商业双许可；
- **C（只想自己用）**：不发布，用私有 registry（Verdaccio / GitHub Packages private）或 git submodule。

> 以上为工程视角风险提示，不构成法律意见。正式对外发布前建议让法务过一遍「商业用途」的定义边界。

---

## 一页速查

```bash
# ── 0. 改邮箱（必须）
grep -n "请替换为你的商业授权联系邮箱" LICENSE.md

# ── 1. 自检
cd /Users/zhua/workSpace/projects/explain-video-sdk
npm run typecheck && npm test && npm run pack:check

# ── 2. 登录 + 权限
npm login
npm whoami && npm config get registry && npm org ls waiyubaodian

# ── 3. 发布
npm publish --access public

# ── 4. 验证
npm view @waiyubaodian/explain-video version license
rm -rf /tmp/ev-consume && mkdir -p /tmp/ev-consume && cd /tmp/ev-consume \
  && npm init -y && npm i @waiyubaodian/explain-video react react-dom \
  && node -e "import('@waiyubaodian/explain-video').then(m=>console.log(typeof m.computeTimeline))"

# ── 5. 宿主切换 + 回归
cd /Users/zhua/workSpace/projects/waiyu-baodian
node scripts/switchExplainSdk.mjs npm && npm run typecheck && npm run build
```

## CI 自动发布（可选）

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
      id-token: write          # provenance 签名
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
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}   # Automation token 放 Secrets，绝不进 .npmrc
```
