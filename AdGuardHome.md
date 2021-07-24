## 安装完 AdGuardHome 需要进一步配置

1. 假设 Armbian 或 PVE 的 IP 是 **10.0.0.50**  
更改 DNSCrypt Proxy 的监听端口, 比如改成 5353  
可以手动更改 ~/dnscrypt-x.x.xx/dnscrypt-proxy.toml 中的 `listen_addresses =` 这一行
或者执行命令

````
cd ~/dnscrypt-x.x.xx/
sed -i "0,/^listen_addresses = .*/s//listen_addresses = ['127.0.0.1:5353', '10.0.0.50:5353']/" dnscrypt-proxy.toml
````

注意将命令中的 10.0.0.50 换成你的 Armbian 或 PVE 的 IP

然后重启 DNSCrypt Proxy

````
systemctl restart dnscrypt-proxy
````

2. 访问 http://10.0.0.50:3000
将 网页管理界面 端口还是设置为 3000, 以免冲突  
账户设置完成后进入后台  
在`设置 - DNS设置`中`上游 DNS 服务器`改成`127.0.0.1:5353`  
在`DNS服务设定 - 速度限制`改成 0