## 推荐设置

* 旁路由(openwrt)尽量不改变当前网络拓扑, 完全没必要将 DHCP 服务器设置在旁路由上, 这很关键, IPv6 设置也简单很多
* 在主路由 DHCP 设置中, 将默认网关和dns设置为旁路由地址, 在旁路由中将网关设置为主路由地址即可
* IPv6 只需要在主路由中设置就可以

具体到不同的主路由

### Merlin 主路由

高级设置 - 内部网络(LAN) - `默认网关` 和 `DNS server 1` 修改成旁路由地址. IPv6 设置选择类型 Native

### Openwrt 主路由

LAN 设置 - DHCP 服务器 - DHCP 选项  - 添加 `6,192.168.2.1` 和 `3,192.168.2.1` 这两项(指定dns和网关的意思), 192.168.2.1 替换成你的旁路由地址. IPv6 设置 默认即可

### 旁路由(openwrt)

* 只需要设置 LAN 口, 关闭 IPv6 即可. 
* 关键问题 LAN 口 DNS 设置什么? 指定 dns 可以设置为主路由 IP. 
当然如果你用的是一键脚本, host(Armbian/PVE) 都安装了 dnscrypt proxy, 所以你可以指定为 host 的 IP
* 如果你的 host(Armbian/PVE) 网关指定的是主路由 IP, 设置就到此为止. 如果 host 网关指定的是旁路由(你可能因为需要在 host 访问外网) IP, 这时候就需要注意 DNS 查询死循环的情况. 旁路由中的 v2ray 需要添加`额外的直连列表` IP, 比如一键脚本使用的 dnscrypt proxy 服务器是 dns.alidns.com, 你就要添加 IP `223.5.5.5` `223.6.6.6`, 你可以使用命令 `resolveip dns.alidns.com` 获得这些 IP

***


## 艰难设置

* DHCP 只是负责内网 ip 发放, 与网关、NAT 无关, 即使将旁路由设为 DHCP 服务器, NAT 转换也是主路由的工作, IPv6 也设置麻烦, 尤其是主路由下有多个二级路由的情况, IPv6 设置更是复杂
* 旁路由无需设置 `MASQUERADE`