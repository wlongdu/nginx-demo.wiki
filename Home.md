 Nginx实现一个域名访问两个项目（本地环境）

# repo列表

1. [Reverse Proxy(Nginx)](https://github.com/wlongdu/nginx-demo) Nginx使用[proxy_pass](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass)映射到不同应用
1. [primary-node-server](https://github.com/wlongdu/primary-node-server) 实现简单登录 iframe 嵌入 [trip-node-server](https://github.com/wlongdu/trip-node-server)
1. [trip-node-server](https://github.com/wlongdu/trip-node-server) 验证用户未登录，同域名cookie不存在 则页面跳转至[primary-node-server](https://github.com/wlongdu/primary-node-server)登录界面


# Reverse Proxy说明

/trade/开头的url均反向代理至[trip-node-server](https://github.com/wlongdu/trip-node-server) 项目配置的是http://127.0.0.1:8000/

其他url均映射至[primary-node-server](https://github.com/wlongdu/primary-node-server)

```

location / {
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host  $http_host;
    proxy_set_header X-Nginx-Proxy true;
    proxy_set_header Connection "";
    # jd site location
    proxy_pass   http://127.0.0.1:3000/;
}

# trip site location
location ^~ /trade/ {
    proxy_pass   http://127.0.0.1:8000/;
}
```


