---
title: "给搬上 VPS 的服务配上监控：Uptime Kuma + Cloudflare 免费邮件告警"
pubDatetime: 2026-11-27T00:00:00.000Z
tags:
  - 自托管
  - Docker
  - VPS
  - write by ai
description: "把 Uptime Kuma 部署到迁移后的 VPS 上，监控五个服务；告警通知走 Cloudflare 最新的免费邮件发送服务，零成本实现 downtime 即时提醒。"
---

## 起因

服务搬上 VPS 之后有个新问题：它们都“在跑”，但“跑着”和“能用”是两回事。

Traefik 会自动签证书、反代、DNS 记录指向这台机器——链路看起来是通的，可中间哪一环悄悄断了，没人会告诉我。之前的做法是靠 dsh 的定时任务去 ping 一遍，但那只能覆盖几个我关心的地址，而且它自己也在同一台机器上，机器整个挂掉的时候，监控和被监控对象一起没了，等于没监控。

所以这次补上了两个正交的东西：

- **Uptime Kuma**：一个部署在 VPS 上的监控面板，从外部视角盯住每个服务的存活、响应时间和证书有效期；
- **Cloudflare 的免费邮件发送服务**：Uptime Kuma 掉线时，往我邮箱里发一封告警邮件。

## 部署：又一个 compose 文件

Uptime Kuma 的接入方式跟仓库里其他服务完全一致，一个服务一个目录：

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    volumes:
      - uptime-kuma:/app/data
    networks:
      - traefik-public
    labels:
      - traefik.enable=true
      - traefik.http.routers.uptime-kuma.rule=Host(`uptime.misakatang.xyz`)
      - traefik.http.routers.uptime-kuma.entrypoints=websecure
      - traefik.http.services.uptime-kuma.loadbalancer.server.port=3001
      - traefik.http.routers.uptime-kuma.tls.certresolver=leresolver
volumes:
  uptime-kuma: null
networks:
  traefik-public:
    external: true
```

跟之前踩过的坑一致，这个 router 显式写了 `.service=`，漏写的话整组 router 会被 Traefik 丢掉、连带其他域名一起 404。数据落在命名卷 `uptime-kuma` 里，`docker compose up -d` 之后 `uptime.misakatang.xyz` 就能打开。

## 监控了什么

第一个监控项建好之后，剩下的复制粘贴改 URL 就行：

| 监控项 | 地址 | 说明 |
|---|---|---|
| Beszel | `beszel.misakatang.xyz` | 服务器监控面板 |
| Bitwarden | `bitwarden.misakatang.xyz` | 密码管理 |
| Dockge | `dockge.misakatang.xyz` | Compose 栈管理 |
| dsh | `dsh.misakatang.xyz` | AI 编程助理 |
| Synology NAS | `synology-nas` | 家里的群晖 |

检测频率统一设成 60 秒。面板长这样：

![Uptime Kuma 监控面板](/images/blog/uptime-kuma-panel.png)

Uptime Kuma 值得单独说一嘴的功能是**证书和域名有效期监控**：每个监控项都会顺带记录 TLS 证书的到期时间和域名的剩余天数。LetsEncrypt 证书 90 天一轮续签，域名一年一续，这两样只要有一个忘了续，站点就会毫无征兆地开始报证书错误——提前三十天看到“证书有效期 70 天”这种数字，比事后排查省事太多。

## 告警：Cloudflare 的免费邮件发送服务

Uptime Kuma 自带 Telegram、Discord、Slack、Webhook 等一堆通知渠道，邮件走的是标准 SMTP 配置。刚好最近 Cloudflare 把原本的 Email Routing 拆成了两块，其中“Email Sending”这块正好能做发信——**Workers Free 计划每月免费额度内，而且不额外计费**。

控制台长这样：

![Cloudflare 邮件发送控制台](/images/blog/cloudflare-email-sending.png)

配置过程大致是四步：

1. 在 Cloudflare 控制台的**电子邮件服务 → 电子邮件发送**里开通发送功能，并把 `misakatang.xyz` 这个域名加进去；
2. 按提示把 DNS 记录（SPF、DKIM 之类）配置好，界面上会显示“DNS 记录：已配置”；
3. 创建一个带 `Email Sending: Edit` 权限的 API Token；
4. 拿到 SMTP 提交端点的凭据，填进 Uptime Kuma 的通知设置里。

SMTP 端点是 `smtp.mx.cloudflare.net:465`，隐式 TLS（也就是 SMTPS），认证用户名是固定的字面量 `api_token`，密码填刚才那个 API Token。用 curl 测发一封的话长这样：

```bash
curl --ssl-reqd --url "smtps://smtp.mx.cloudflare.net:465" \
  --user "api_token:<API_TOKEN>" \
  --mail-from "alerts@misakatang.xyz" \
  --mail-rcpt "me@example.com" \
  --upload-file mail.txt
```

把 Uptime Kuma 的监控项加进通知之后，Down 和 Up 都会发邮件，附上监控项名称、状态和出错原因（比如状态码）。

### 免费额度有两条限制，得先知道

一是 **Free 计划只能发给“已验证的目标地址”**——也就是这个 Cloudflare 账户里已经验证过的收件邮箱。所以拿它给自己发告警正好合适，想发给别人（比如给同事、给家人）就得多加一个验证地址。界面上那句提示写得很清楚：“此账户仅可向已验证目标地址发送邮件。升级至 Workers Paid，即可发送至任意收件人。”Workers Paid 是每月 3000 封免费、超出 $0.35/1000 封，对个人告警这种量级完全没必要升级。

二是**端口只支持 465 的隐式 TLS**，不支持明文 25 端口、也不支持 587 的 STARTTLS。这点在 Uptime Kuma 里配置时容易踩：我一开始按习惯填了 587，结果 TLS 握手直接失败，报错还比较含糊（`550 5.7.1 Sender denied`、`535 5.7.8 Authentication failed` 这类）。官方文档把常见错误码列得很全，其中 TLS 握手失败那条明确写了“用了 587 STARTTLS”是原因之一——但前提是别忘了把端口改成 465。

另外发信域名必须属于这个 API Token 所属的账户，`MAIL FROM` 写别的域名会被拒（`550 5.7.1 Sender denied`）。凭据等同密码，API Token 泄露就等于任何人都能用你的域名发信，泄露了直接重建。

## 第一次告警

配好没几天，监控就抓到了一次“故障”。上面那张面板截图右下角那条红色 toast 就是现场：

`[dsh.misakatang.xyz] [DOWN] Request failed with status code 401`

原因其实不算故障：dsh 的 Web UI 前面加了一层 Basic Auth，监控请求不带凭据，自然被挡在门外。也就是说**监控本身把“正常的鉴权”误判成了“服务挂了”**。在线时间那一栏因此被拉成 66.67%——响应时间、证书有效期这些数据其实都是好的，纯粹是状态码判错。

改法有两种：一是给监控项单独开一个不带鉴权的健康检查端点（最干净），二是在 Uptime Kuma 里把这个监控项的关键词改成匹配 401（能用但脏）。我先按第二种处理，因为 dsh 目前没有现成的健康检查端点，等后面给 dsh 补一个 `/health` 再换回第一种。

## 踩坑清单

1. **别把有 Basic Auth 的服务直接用 HTTP 状态码判活**。要么给一条免鉴权的健康检查路径，要么在监控项里配 keyword 匹配（比如 401）。否则服务好好的，在线率却被拉成三分之二，看着像天天在崩。
2. **Cloudflare 免费发信只能发给已验证地址**。要发给多个人，得挨个在控制台验证。
3. **SMTP 端口只能是 465 的隐式 TLS**。填 587 或明文端口会握手失败，报错信息还比较误导人。
4. **发信域名必须属于 token 所属账户**，跨账户会被 `550 5.7.1 Sender denied` 挡掉。
5. **API Token 等同密码**，泄露了按泄露处理、立刻重建，别只当普通配置项。
6. **Traefik 的 `.service=` 别忘写**，这条之前已经踩过一次了，新加监控服务时又差点顺手写错。

## 结尾

这次加的东西加起来不到一百行 compose，却是迁移之后最实用的一笔投入。

之前的服务是“我知道它在那儿”，现在是“它不在的时候我知道它不在”——把这件事从“我怀疑”变成“我被通知”，中间差的这一点点，全靠一个监控面板加一封免费邮件。

自托管的东西就是这样：每加一个服务，配置就多一份，监控就得跟着多一条。等哪天真出事的时候，回头看这点配置量，会觉得当初多花的那十分钟挺值的。
