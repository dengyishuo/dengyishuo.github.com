# Waline 后端部署清单

前端已经全部就绪并推送到仓库，**只差一个后端地址**。
下面 6 步大约 10 分钟，全程免费。做完把最后的网址发我，我改一行配置就上线。

> 为什么这一步得你自己点：Vercel 要求用你的 GitHub 账号登录授权，我没法代你登录，
> 也没法替你同意第三方的服务条款。

---

## 当前状态（2026-12-01）

**卡在 Vercel 账号风控，等人工审核中。**

登录时 GitHub 双因素认证已通过，但 Vercel 返回：

```
vercel.com/login?error=user_blocked
error_message=Your account requires further verification.
```

排查结论：**是账号被标记，不是网络问题**。已用干净的北京电信 IP（106.120.66.154，
proxy/hosting 标记均为 false）复测，同样被拦。重试、换 IP、换浏览器都无效。

唯一渠道是恢复表单：`https://vercel.com/accountrecovery`

| 表单项 | 选/填 |
|---|---|
| Issue category | **Access an existing Vercel account** |
| 说明 | 见下方「提交材料草稿」 |

审核通过后回到第 1 步继续，流程不变。

### 提交材料草稿（可直接粘贴）

```
My account is blocked at sign-in with the error "Your account requires further
verification" (vercel.com/login?error=user_blocked).

Timeline:
- I signed in via "Continue with GitHub".
- GitHub two-factor authentication was completed successfully.
- Vercel then redirected back to the login page with the user_blocked error.

I am not aware of any policy violation. I attempted the sign-in several times
and it fails identically each time.

Environment details:
- Network: China Telecom Beijing, residential IP 106.120.66.154
- The connection was verified to have no proxy/VPN flag (ip-api reports
  proxy=false, hosting=false)
- Browser: standard Chrome, no extensions blocking scripts
- Region: Beijing, China

Purpose: I want to deploy a small open-source comment backend (Waline) for my
personal blog at https://gewutang.cn. No commercial or abusive usage.

Please advise what additional verification you need.
```

### 如果审核被拒

不要在这个平台上继续耗。退回「自有服务器」方案：阿里云北京服务器
（101.200.201.73）已确认可装 Node 20 + Caddy 2.6.4，SQLite 存数据，用非标端口
绕开备案，成本 0。届时改 `hugo.yaml` 的 `serverURL` 一行即可，前端无需改动。

### 顺带记下的平台风险（2026-12）

选后端平台时，除了能不能用，还要看还能活多久：

| 平台 | 状态 |
|---|---|
| **Zeabur** | 2026-10-17 宣布停运，**12-31 全面关停**；10 月出过凭证泄露事件 |
| **LeanCloud** | 2027-01-12 停止对外服务（Valine 用户需迁移） |
| Gitalk | 1.x 已 EOL（2026-10-16 后不再维护） |
| Utterances | 基本停更（最后提交 2022） |

结论：评论数据别长期押在单一免费 PaaS 上。上线后记得定期导出备份。

---

## 1. 一键部署到 Vercel

打开：

```
https://vercel.com/new/clone?repository-url=https://github.com/walinejs/waline/tree/main/example
```

- 用 **Continue with GitHub** 登录
- 项目名随意，建议 `gewutang-comments`（会成为你的后端网址前缀）
- 点 **Create**，等 1 分钟，出现满屏烟花就是好了

## 2. 建数据库（Vercel 里操作）

进入项目 → 顶部 **Storage** → **Create Database** → 选 **Neon** → Continue

- 会提示创建 Neon 账号，点 **Accept and Create**
- 区域选 **Singapore** 或 **Tokyo**（离国内近，延迟低）
- 数据库名不用改，直接 Continue / Create

## 3. 初始化数据表（Neon 里操作）

在 Storage 页面点刚建好的库 → **Open in Neon** → 左侧 **SQL Editor**

把本目录下 `waline.pgsql` 的**全部内容**粘贴进去，点 **Run**。
执行成功后会多出 3 张表：`wl_comment`、`wl_counter`、`wl_users`。

## 4. 重新部署

回到 Vercel 项目 → 顶部 **Deployments** → 最新那条右侧 **⋯** → **Redeploy**

> 不重新部署，数据库连接变量不会生效，评论会报 500。

## 5. 认领管理员账号

打开 `https://<你的项目名>.vercel.app/ui/register`

注册的第一个账号自动成为**管理员**，之后在 `/ui` 后台审核、删除、回复评论。
建议就用你的常用邮箱，密码记好。

## 6. 把网址发我

形如 `https://gewutang-comments.vercel.app`（**结尾不要带斜杠**）。
我填进 `hugo.yaml` 的 `comments.waline.serverURL`，推送后评论就上线了。

---

## 可选：上线后建议补的 3 个环境变量

Vercel 项目 → **Settings** → **Environment Variables**，加完同样要 Redeploy。

| 变量 | 值 | 作用 |
|---|---|---|
| `SITE_NAME` | `格物堂` | 邮件通知里显示的站点名 |
| `SITE_URL` | `https://gewutang.cn` | 邮件里的回跳链接 |
| `COMMENT_AUDIT` | `true` | 新评论先进待审，你在后台放行后才公开 |

`COMMENT_AUDIT` 这条建议一定加：你的站开放匿名评论（只需填昵称），没有审核的话
垃圾广告会在几小时内灌进来。等流量稳定、确认没被盯上，再关掉它改成自动放行。

## 可选：邮件通知

想在自己博客有新留言时收到邮件，加这几个变量（用任意 SMTP 服务，如 QQ 邮箱、
阿里云邮件推送）：

| 变量 | 说明 |
|---|---|
| `SMTP_SERVICE` | 如 `QQ`、`Gmail`、`163`（Waline 内置常见服务商预设） |
| `SMTP_USER` | 发信邮箱 |
| `SMTP_PASS` | 邮箱的授权码，不是登录密码 |
| `AUTHOR_EMAIL` | 接收通知的邮箱 |

---

## 我这边的准备情况（已推送，commit `160c2ad`）

| 项 | 状态 |
|---|---|
| 评论区挂载 | 全站所有页面 + 文章页，404 除外 |
| 单页关闭开关 | front matter 写 `comments: false` 即可 |
| 客户端资源 | 已下载到 `static/vendor/waline/`（188K），**不走 unpkg** |
| 评论门槛 | 只填昵称即可，邮箱/网址选填，不需要任何账号 |
| 明暗模式 | 跟随站点，配色对齐卡片语言 |
| 未配置时 | `serverURL` 为空则整块不渲染，线上零影响 |

已发布的双语表情包走 jsdelivr CDN（微博 + B 站两套）。如果国内加载慢，
可以把 `hugo.yaml` 里的 `emoji` 两行删掉，用 Waline 内置的默认表情。
