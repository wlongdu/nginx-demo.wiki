 Nginx实现一个域名访问两个项目（本地环境）

# 假设条件

假设域名为www.airchinacc.com  本地测试可修改hosts文件

# 优点
primary-node-server和trip-node-server完全隔离，代码仓库分离；不同页面由不同团队开发、打包、部署，可使用不同的前端框架。


# repo列表

1. [Reverse Proxy(Nginx)](https://github.com/wlongdu/nginx-demo) Nginx使用[proxy_pass](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass)映射到不同应用
1. [primary-node-server](https://github.com/wlongdu/primary-node-server) 
 iframe 嵌入 [trip-node-server](https://github.com/wlongdu/trip-node-server)
1. [trip-node-server](https://github.com/wlongdu/trip-node-server) 验证用户未登录，同域名cookie不存在 则页面跳转至[primary-node-server](https://github.com/wlongdu/primary-node-server)登录界面




# Reverse Proxy说明

/trade/开头的url均反向代理至[trip-node-server](https://github.com/wlongdu/trip-node-server) 项目配置的是http://127.0.0.1:8000/

其他url均映射至[primary-node-server](https://github.com/wlongdu/primary-node-server)项目配置的是http://127.0.0.1:3000/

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


# primary-node-server

[primary-node-server](https://github.com/wlongdu/primary-node-server) 是主要工程，负责登录、登出、权限校验等等，其中部分功能需使用[trip-node-server](https://github.com/wlongdu/trip-node-server)的页面，可使用iframe进行页面嵌入


```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>JD首页</title>
    <link href="css/index.css" type="text/css" rel="stylesheet"/>
</head>
<body>
<div class="home-container">
    <header class="header">
        <div class="rightOption">
            <a href="/logout" class="button">退出</a>
        </div>
    </header>
    <div id="body" class="content">
        <iframe id="contentFrame" src="http://www.airchinacc.com/trade/" frameborder="0" width="100%"></iframe>
    </div>
</div>
<script type="text/javascript">
    function changeFrameHeight() {
        let ifm = document.getElementById("contentFrame");
        ifm.height = document.getElementById('body').offsetHeight;
    }

    window.onresize = function () {
        changeFrameHeight();
    }
    window.onload = function () {
        changeFrameHeight();
    }
</script>
</body>
</html>
```

# trip-node-server

[trip-node-server](https://github.com/wlongdu/trip-node-server) 验证用户未登录，同域名cookie不存在 则页面跳转至[primary-node-server](https://github.com/wlongdu/primary-node-server)登录界面

```
const LOGIN_PATH = 'http://www.airchinacc.com/login';

app.use(express.static(path.join(__dirname, 'public')));
app.use(cookieParser());
app.use(bodyParser.urlencoded({extended: false}));
app.set('views', path.join(__dirname, 'views'));
app.engine('.html', require('ejs').__express);
app.set('view engine', 'html');


// 请求拦截器，验证是否登录
app.use((req, res, next) => {
    const {cookies} = req;
    // 其他请求验证cookie，没有cookie强制跳转到登录界面
    if (!cookies[USER_IND]) {
        res.redirect(LOGIN_PATH);
        return;
    }
    next();
})
```


# 效果展示

Login页面

http://www.airchinacc.com/login

![image](https://github.com/wlongdu/nginx-demo/blob/master/home.png?raw=true)

主页 嵌入了trip页面

http://www.airchinacc.com/

![image](https://github.com/wlongdu/nginx-demo/blob/master/login.png?raw=true)

