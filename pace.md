# Pace

记录 SiteHub（mvp_8）作为腾讯云开发演示宿主的进度。新的一天写在上面，旧记录保留。每条写清：提交落在哪里、当前事实、下一步。

## 目标

把 mvp1–34 里仍在腾讯云上线的产品，收进 **这一个** CloudBase 环境做演示子页。各独立环境到期后，只续费本环境个人版（约 19.9 元/月），用来继续挂另外 13–15 个在线演示产品。mvp35 生产环境不并进来。

## 宿主环境

| 项 | 值 |
| --- | --- |
| 产品 | SiteHub / mvp8 |
| 环境 ID | `cloudbase-1gnip2iaa08260e5` |
| 别名 | `cloudbase` |
| 地域 | `ap-shanghai` |
| 套餐 | 个人版，预付费 |
| 状态 | NORMAL |
| 到期 | 2027-02-26 23:59:59 |
| 自动续费 | 关 |
| 演示站 | https://site.mornscience.top |
| 云托管 | `sitehub`，状态 normal，公网可访问 |
| 自定义域名路由 | `/` → 云托管 `sitehub` |

同账号里还能看到 `contracthub-2go0kvke215f83c1`（MornContract / mvp21，到期 2027-02-14）和 `morncontract-0gw65qawd5e87c8b`（MornJob / mvp10，到期 2027-02-23，自动续费开）。它们仍是独立环境，尚未并进本宿主。

## 1 January 2027

本地工作区原先没有 `.git`。提交 `0abeaa8` 新增本文件，提交 `b5fabb5` 补记提交号；二者都在 GitHub `yuxuanzhouo3/mvp_8` 的 `main`。

上午已扫过 mvp1–34 的腾讯云开发到期日：多数个人版会在 2027 年 2 月集中到期，最早一批是 RentGuard / mvp13（2027-02-03）和 MornTool / mvp7（2027-02-04）。中午已用 SiteHub 账号登录 `tcb`，确认宿主环境 `cloudbase-1gnip2iaa08260e5` 为 NORMAL，到期 2027-02-26 23:59:59，自动续费关。https://site.mornscience.top 返回 200，页面标题为 SiteHub。默认云开发域名当前是 404。静态托管里只有 `cloud-admin/index.html`。mvp1–34 的演示子页还没有建到这个环境上。

当日仍能打开的演示站：

| 域名 | 状态 | 页面 |
| --- | --- | --- |
| https://site.mornscience.top | 200 | SiteHub |
| https://personalink.mornscience.top | 200 | 摩尔相亲 |
| https://mornxyz.mornscience.top | 200 | 辰汇个性推荐 |
| https://mornpricer.mornscience.top | 200 | 实时商品比价平台 |
| https://mornfake.mornscience.top | 200 | MornStudio |
| https://morntool.mornscience.top | 200 | morntool |
| https://mornjob.mornscience.top | 200 | AI 招聘与求职平台 |
| https://mornhome.mornscience.top | 200 | RentGuard |
| https://mornfront.mornscience.top | 200 | CodeGen AI |
| https://mornstack.mornscience.top | 200 | mornstack |
| https://multigpt.mornscience.top | 200 | MultiGPT |
| https://morncoach.mornscience.top | 200 | AI 教师助手 |
| https://morngpt.mornscience.top | 200 | MornGPT |
| https://mornspeaker.mornscience.top | 200 | MornSpeaker |
| https://mornclient.mornscience.top | 200 | MornClient |
| https://orbital.mornscience.top | 200 | Enterprise Chat |
| https://morncontract.mornscience.top | 503 | 暂不可用 |
| https://mornbusiness.mornscience.top | 404 | 无页面 |
| https://mornchat.mornscience.top | DNS 失败 | 无解析 |

下一步：在本环境为其余仍在线的 mvp1–34 产品建演示子页（路径或独立云托管服务），验收后再让旧环境自然到期，只续费本环境。
