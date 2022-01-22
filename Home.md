 Nginx实现一个域名访问两个项目（本地环境）
涉及项目
1. [Reverse Proxy(Nginx)](https://github.com/wlongdu/nginx-demo) Nginx使用[proxy_pass](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass)映射到不同应用
1. [primary-node-server](https://github.com/wlongdu/primary-node-server) 实现简单登录 iframe 嵌入 [trip-node-server](https://github.com/wlongdu/trip-node-server)
1. [trip-node-server](https://github.com/wlongdu/trip-node-server) 验证同域名cookie不存在 则调整至登录界面
