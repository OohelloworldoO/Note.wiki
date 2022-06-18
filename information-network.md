當網頁無法正常使用時    
serch-cmd-ping檢測    
 * debug problem  
```
windows: check ip daaress "ipconfig/all TCP(傳輸控制協定)/IP(網際網路協定)
linux,MAC: "ifconfig"  
```
1.ping 127.0.0.1 (loopback)   
 * 檢查Hardware  
2.ping 網卡ip  
3.ping default gateway(預設閘道)  
 * 對於區域網路上主機而言，閘道會設定或任何一部可以直通往外界的機器    
4.ping 8.8.8.8  
DNS server:  
```
1.1.1.1 9.9.9.9
4.4.4.4 8.8.8.8
```
5.pign tw.yahoo.com  

---
internet是由很多協定(protocol,same standard)組合建構的   
Internet protocol:  
 * IPv4(32bit)
 * Ipv6(128bit)
```
Addresing
routing
Transmission control portocol
end-to-end service
IP->network(階層式處理)、host
```