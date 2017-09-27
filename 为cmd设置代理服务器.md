## 设置和ie一样的代理
```

C:\Users\gWX441205>netsh winhttp import proxy source=ie

当前的 WinHTTP 代理服务器设置:

    代理服务器:  proxy.huawei.com:8080
```
## 取消代理
```
netsh winhttp reset proxy
```

## 设置代理用户和密码
```
set http_proxy_user=gwx441205
set http_proxy_pass=123456
```