# iptv-sources

自动更新的 IPTV 直播源，支持 M3U、TXT 和 TVBox 格式，并提供基于静态文件的 EPG（电子节目预告）服务。

**本项目仓库**：[yunnysunny/iptv-sources](https://github.com/yunnysunny/iptv-sources) 基于 [HerbertHe/iptv-sources](https://github.com/HerbertHe/iptv-sources) 开发。

## 直播源

| 来源 | 说明 |
|------|------|
| [epg.pw](https://epg.pw/test_channel_page.html) | 全球频道 |
| [whyun-pages/hotel-tvn](https://github.com/whyun-pages/hotel-tvn) | 酒店源 |
| [vbskycn/iptv](https://github.com/vbskycn/iptv) | IPv4 直播源（仅接入 `iptv4.m3u`） |
| [qwerttvv/Beijing-IPTV](https://github.com/qwerttvv/Beijing-IPTV) | 北京联通、移动 IPTV 直播源 |
| [xisohi/CHINA-IPTV](https://github.com/xisohi/CHINA-IPTV) | 全国各省电信、联通、移动、广电 IPTV 组播 / 单播源，见 [IPTV 分地区列表](/list/iptv.list) |

## 点播源

| 来源 | 说明 |
|------|------|
| [王小二放牛娃](https://www.xn--4kq62z5rby2qupq9ub.top/) | tvbox点播 |

## EPG 数据源

| 来源 | 说明 |
|------|------|
| [epg.51zmt.top:8000](http://epg.51zmt.top:8000/) | 央视、卫视及地方频道 |
| [epg.pw](https://epg.pw/) | 抓取中国地区频道列表, 生成 **`epg/pw-7/{date}/{NAME}.json`**（约 7 天滚动窗口）|

## 运营商 IPTV

各省运营商 IPTV 组播、单播源按地区整理在单独页面：**[IPTV 分地区列表](/list/iptv.list)**

## Channel

| channel | url | list | count |
| ------- | --- | ---- | ----- |
| whyun-pages/hotel-tvn | [hotel_tvn.m3u](/hotel_tvn.m3u) <br> [hotel_tvn.txt](/txt/hotel_tvn.txt) | [List for whyun-pages/hotel-tvn](/list/hotel_tvn.list) | 175 |
| epg.pw China | [cn.m3u](/cn.m3u) <br> [cn.txt](/txt/cn.txt) | [List for epg.pw China](/list/cn.list) | 31 |
| epg.pw All | [all.m3u](/all.m3u) <br> [all.txt](/txt/all.txt) | [List for epg.pw All](/list/all.list) | 795 |
| qwerttvv/Beijing-IPTV IPTV Unicom | [bj_iptv/q_bj_iptv_unicom_192_168_0.m3u](/bj_iptv/q_bj_iptv_unicom_192_168_0.m3u) <br> [bj_iptv/q_bj_iptv_unicom_192_168_0.txt](/txt/bj_iptv/q_bj_iptv_unicom_192_168_0.txt) | [List for qwerttvv/Beijing-IPTV IPTV Unicom](/list/bj_iptv/q_bj_iptv_unicom_192_168_0.list)<br> **[局域网 IP 列表](/list/bj_iptv/q_bj_iptv_unicom.more.list)** | 135 |
| qwerttvv/Beijing-IPTV IPTV Unicom Multicast | [q_bj_iptv_unicom_m.m3u](/q_bj_iptv_unicom_m.m3u) <br> [q_bj_iptv_unicom_m.txt](/txt/q_bj_iptv_unicom_m.txt) | [List for qwerttvv/Beijing-IPTV IPTV Unicom Multicast](/list/q_bj_iptv_unicom_m.list) | 135 |
| qwerttvv/Beijing-IPTV IPTV Mobile | [bj_iptv/q_bj_iptv_mobile_192_168_0.m3u](/bj_iptv/q_bj_iptv_mobile_192_168_0.m3u) <br> [bj_iptv/q_bj_iptv_mobile_192_168_0.txt](/txt/bj_iptv/q_bj_iptv_mobile_192_168_0.txt) | [List for qwerttvv/Beijing-IPTV IPTV Mobile](/list/bj_iptv/q_bj_iptv_mobile_192_168_0.list)<br> **[局域网 IP 列表](/list/bj_iptv/q_bj_iptv_mobile.more.list)** | 135 |
| qwerttvv/Beijing-IPTV IPTV Mobile Multicast | [q_bj_iptv_mobile_m.m3u](/q_bj_iptv_mobile_m.m3u) <br> [q_bj_iptv_mobile_m.txt](/txt/q_bj_iptv_mobile_m.txt) | [List for qwerttvv/Beijing-IPTV IPTV Mobile Multicast](/list/q_bj_iptv_mobile_m.list) | 135 |
| vbskycn/iptv ipv4 | [zbds_ipv4.m3u](/zbds_ipv4.m3u) <br> [zbds_ipv4.txt](/txt/zbds_ipv4.txt) | [List for vbskycn/iptv ipv4](/list/zbds_ipv4.list) | 333 |

## EPG

| epg | url | status |
| --- | --- | ------ |
| 51zmt.top | [51zmt.xml](/epg/51zmt.xml) | ✅ |
| 51zmt.top cc | [51zmt_cc.xml](/epg/51zmt_cc.xml) | ✅ |
| 51zmt.top difang | [51zmt_df.xml](/epg/51zmt_df.xml) | ✅ |
| epg.pw（中国地区聚合） | [epg_pw.xml.gz](/epg/epg_pw.xml.gz) | 独立构建 |



Updated at **Thu Dec 17 2026 22:48:05 GMT+0000 (Coordinated Universal Time)**

## TVBox EPG 使用
### 直接修改直播源 JSON
本站将 EPG 数据按日期和频道拆分为静态 JSON 文件，可直接在 TVBox 中使用。

EPG 链接格式（`{date}`、`{name}` 由 TVBox 自动替换）：

- 51zmt 当天聚合：`{site_url}/epg/51zmt/{date}/{name}.json`
- epg.pw 7天聚合：`{site_url}/epg/pw-7/{date}/{name}.json`

在 TVBox 直播源 JSON 的 `epg` 字段中填入上述任一完整 URL 即可查看节目预告。

可以通过以下两个链接来测试 tvbox 中的 json 地址是否正确：

- 51zmt 当天聚合测试链接：`{site_url}/epg/51zmt/{today}/CCTV1.json`
- epg.pw 7天聚合测试链接：`{site_url}/epg/pw-7/{today}/CCTV1.json`

### TVBox JSON 配置文件链接修改
某些第三方 TVBox 软件不支持直接修改直播源 JSON，必须使用 TVBox JSON 配置文件链接进行修改，这里基于 [王小二放牛娃](https://www.xn--4kq62z5rby2qupq9ub.top/) 提供的配置文件，将 EPG 配置为 `epg.pw 7天聚合`，并将直播源替换为本项目中采集的直播源。

TVBox JSON 配置文件链接：

- `{site_url}/tvbox/tvbox.json`

## LICENSE

GPL-3.0 &copy; yunnysunny

本项目基于 GPL-3.0 协议开源。
