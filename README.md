# Cloudflare 优选IP · CF 优选域名 · 优选 IP 每日更新（免费入口）

> 每天 03:00（北京时间）自动更换的三个**免费优选域名**入口：CF 官方优选、阿里云香港反代、搬瓦工美西反代。
> 可用时段 12:00–22:00，登录后可见当天完整域名。

[![update](https://img.shields.io/badge/更新-每日%2003%3A00-35d07f)](https://cf.tangsengai.com/free)
[![price](https://img.shields.io/badge/价格-免费-4f8cff)](https://cf.tangsengai.com/free)
[![license](https://img.shields.io/badge/license-MIT-8b93a7)](LICENSE)

**👉 直达入口：[cf.tangsengai.com/free](https://cf.tangsengai.com/free)**

**关键词**：Cloudflare 优选IP · CF 优选IP · CF 优选域名 · Cloudflare 优选域名 · Cloudflare IP 优选 · 免费优选域名 · 三网优选IP · 优选域名每日更新

> 这份清单每天 03:00 自动重测并更新。如果它对你有用，点一下右上角的 **Star** 让更多人搜到它。

---

## 这个仓库是什么

国内访问套了 Cloudflare 免费套餐的站点，经常会遇到「明明服务器在国外、速度却像蜗牛」的情况。原因不复杂：Cloudflare 的 anycast 会把你的请求分配到离你最近的边缘节点，但「最近」是按网络拓扑算的，不是按物理距离。分配到的节点如果绕路，延迟就会翻几倍。

**优选 IP / 优选域名**做的事，就是绕开这个默认分配，手动指定一个当前对你线路最快的入口。

这个仓库记录每日的**优选域名**结果、三网测速方法与 Anycast 实测数据。入口域名每天凌晨 3 点自动更换。

---

## 每日更新的免费入口

不想自己搭测速脚本的话，这里有每天自动测好并更换的入口：

**https://cf.tangsengai.com/free**

覆盖三类，全部**免费使用**：

| 入口 | 说明 | 适合 |
|---|---|---|
| **Cloudflare 官方优选** | 从 CF 官方 IP 段里按三网分别测速，自动调度 | 建站、改 hosts、自建节点 |
| **阿里云香港（反代）** | 香港机房反代，国内三网延迟友好 | 建站与日常访问 |
| **搬瓦工美西（反代）** | IT7 Networks 洛杉矶机房，中国大陆三网优化，延迟约 155ms | 源站没开橙云时的中转 |

每天凌晨 **03:00** 更换，**12:00–22:00（北京时间）** 可用；其余时段解析仍在，但连不上。

> 完整域名对登录用户展示（免费注册，不需要兑换码）。原因是免费域名每天会被自动化脚本批量抓取，限定时段 + 登录可见是为了让它能一直免费下去。

---

## 三种方案怎么选

| 方案 | 原理 | 适合谁 | 维护成本 |
|---|---|---|---|
| **官方优选 IP** | 从 Cloudflare 公布的 IP 段里测出当前最快的几个，直接填进客户端 | 自建节点、改 hosts | 低，但 IP 会失效，要重测 |
| **优选域名（CNAME）** | 把一个自己的域名 CNAME 到优选 IP，客户端只填域名 | 建站、多设备共用 | 最低，换 IP 只改 DNS |
| **反代** | 找一台同地区的机器反代回源站 | 源站没开橙云 | 中，要维护反代机 |

大多数人卡在第一步：不知道从哪测、测完怎么用。下面分开说。

---

## 官方优选 IP

Cloudflare 的 IPv4 段是公开的，一共 15 个网段。测速思路很简单：对每个网段抽样，测 TCP 握手延迟和 TLS 握手时间，取最快的几个。

```bash
# 从官方段里抽样（示例，实际要跑完整段）
for ip in 104.16.0.1 104.17.0.1 172.64.0.1 172.67.0.1; do
  curl -o /dev/null -s -w "%{time_connect} %{time_appconnect} $ip\n" \
    --resolve example.com:443:$ip https://example.com/
done | sort -n
```

**注意两个坑：**

1. **只看延迟不够。** 有些 IP TCP 握手很快，但 TLS 握手慢，实际打开网页反而卡。`time_connect` 和 `time_appconnect` 要一起看。
2. **单次测速不准。** 晚高峰和凌晨的结果能差一倍。至少测三轮取中位数。

### 三网要分开测

这是最容易被忽略的一点。电信、联通、移动走的是完全不同的骨干网：

- 电信：163 / CN2 GT / CN2 GIA
- 联通：169 / AS9929 / AS4837
- 移动：CMI / CMI2

同一批 IP，移动测出来最快的那个，电信测可能慢一倍。拿一张通用表全用，等于放弃了一半的优化空间。

**做法**：三网各跑一遍，分别出一张表，客户端按自己的运营商选。

---

## 优选域名（推荐给建站用户）

优选 IP 的问题是会失效。今天测出来 1.2.1.1 最快，下周可能就绕路了，你得重新测、重新分发配置。

优选域名的思路是把这层变化挡在 DNS 后面：

```
你的域名  CNAME  →  优选入口域名  →  当日最优 IP
```

客户端和浏览器只认你的域名，后端 IP 换了，你改一条 DNS 记录就行，不用碰任何客户端配置。

代价是需要一个域名，以及每天更新 CNAME 指向。

---

## 自己搭一套测速脚本

如果不想用现成的，最小可用版本大概是这样：

```bash
#!/bin/bash
# 1. 拉官方 IP 段
curl -s https://www.cloudflare.com/ips-v4 > cf-ips.txt

# 2. 每段抽 20 个 IP
while read cidr; do
  prips "$cidr" | shuf -n 20
done < cf-ips.txt > candidates.txt

# 3. 逐个测 TLS 握手
while read ip; do
  t=$(curl -o /dev/null -s -w "%{time_appconnect}" \
      --resolve yourdomain.com:443:$ip https://yourdomain.com/ --max-time 5)
  echo "$t $ip"
done < candidates.txt | sort -n | head -5
```

跑完拿到前 5 个 IP，CNAME 或者直接填进客户端。

**局限**：单机测的是「你这台机器到 CF 边缘」的延迟，不等于「你的用户到 CF 边缘」。做站的话，测速机器最好放在目标用户所在的网络里。

---

## 常见问题

**Q：Cloudflare 优选域名是什么？**

Cloudflare 在全球有几百个边缘节点，不同线路访问到的节点质量差别很大。优选域名的作用，就是把你的域名指向一个「当前最快的入口」，让访问走更短的路。本仓库配套的入口每天会重新测一遍并换成当天的结果。

**Q：优选 IP 和优选域名有什么区别？**

IP 是具体地址，域名是指向地址的一层。IP 变了要改客户端，域名变了只改 DNS。

**Q：为什么我优选完反而更慢了？**

大概率是只看了延迟没看握手，或者用了别人测好的表——别人的网络环境和你的不一样，命中率差很多。

**Q：每天换域名会不会影响 SEO？**

CNAME 指向变化对搜索引擎透明，只要你的域名不变就没影响。

**Q：为什么每天都要换？**

IP 的可用性一直在变——有的机器白天好晚上差，有的过几天就下线了。与其让你用一个「看起来固定但其实在变慢」的地址，不如每天换一次，保证你拿到的始终是当天验证过能用的。

**Q：这三个域名收费吗？**

免费。每天 03:00 自动更新，不需要注册也能用（完整域名需登录查看）。不想每天回来手动替换，也可以购买固定域名，一次配置长期有效。

**Q：免费的和付费的差别在哪？**

主要在测速节点的数量和更新频率。自己搭一套也能用，就是要花时间维护。

---

## English

A daily-updated list of free **Cloudflare preferred domains / optimized IPs** for users in mainland China: three entries (official Cloudflare anycast, Aliyun Hong Kong reverse proxy, Bandwagon LA reverse proxy), rotated daily at 03:00 CST, usable 12:00–22:00 CST. See [cf.tangsengai.com/free](https://cf.tangsengai.com/free) for today's list.

---

## 相关

- Cloudflare 官方 IP 段：https://www.cloudflare.com/ips/
- 实测笔记（GitHub Pages）：https://zhaohuiqin1011-boop.github.io/cloudflare-ip-tools/
- 每日优选入口：https://cf.tangsengai.com/free
- 实时监测：https://cf.tangsengai.com/

## License

MIT

---

如果这份清单对你有用，欢迎点右上角 **Star** ⭐ 支持一下。

