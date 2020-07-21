IP  | ping  |说明
--|---|---
140.238.6.153 | 247.764 |海信南非CRM proxy 测试环境
140.238.6.134| 240.745 |海信南非CRM proxy 生产环境
193.122.103.173 | 68.788 |海信南非CRM 新测试IP
140.238.2.186 |252.677 |海信南非CRM 新测试IP
140.238.6.13 | 245.534 |speed test vm
140.238.22.134 |67.709 | 中建三公局 韩国代理

### 0508 traceroute 140.238.6.13 68ms
```
2	bogon
3	bogon
4	123.126.27.37	China Unicom Beijing Province Network / AS4808
5	124.65.59.125	China Unicom Beijing Province Network / AS4808
6	61.149.203.121	China Unicom Beijing Province Network / AS4808
7	219.158.4.154	CHINA UNICOM China169 Backbone / AS4837
8	*
9	*
10	*
11	*
12	*
13	*
14	*
15	203.195.115.18	China Telecom Next Generation Carrier Network / AS4809
16	140.91.214.11	ORACLE-BMC-31898 / AS31898
17	140.238.6.13	ORACLE-BMC-31898 / AS31898
```
### 0721 traceroute 140.238.6.13 245.534ms
```
2	bogon
3	bogon
4	114.244.94.249	China Unicom Beijing Province Network / AS4808
5	61.148.156.253	China Unicom Beijing Province Network / AS4808
6	124.65.194.173	China Unicom Beijing Province Network / AS4808
7	*
8	219.158.8.114	CHINA UNICOM China169 Backbone / AS4837
9	219.158.20.222	CHINA UNICOM China169 Backbone / AS4837
10	219.158.102.158	CHINA UNICOM China169 Backbone / AS4837
11	100ge12-2.core1.lax2.he.net
12	*
13	kinx-inc.10gigabitethernet2-4.core1.hkg1.he.net
14	140.91.214.11	ORACLE-BMC-31898 / AS31898
15	140.238.6.13	ORACLE-BMC-31898 / AS31898
```

### 0721 traceroute 140.238.22.134  67.709ms

```
2	bogon
3	bogon
4	123.126.27.37	China Unicom Beijing Province Network / AS4808
5	61.148.6.161	China Unicom Beijing Province Network / AS4808
6	124.65.194.9	China Unicom Beijing Province Network / AS4808
7	*
8	219.158.9.42	CHINA UNICOM China169 Backbone / AS4837
9	202.97.17.145	Chinanet / AS4134
10	202.97.63.213	Chinanet / AS4134
11	*
12	*
13	*
14	*
15	*
16	203.195.115.18	China Telecom Next Generation Carrier Network / AS4809
17	140.91.214.13	ORACLE-BMC-31898 / AS31898
18	140.238.22.134	ORACLE-BMC-31898 / AS31898
```