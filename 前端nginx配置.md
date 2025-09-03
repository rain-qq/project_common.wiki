## 步骤
1. 下载nginx安装包，并解压到对应目录
> ⚠解压的目录不能有中文，否则可能运行会报错

## 运行
1. 在解压目录cmd运行 nginx start

## 基础配置
```yaml
server {
    listen       80;
    server_name  localhost;

    location / {
        root   D:/nginx/webroot; # root 相对路径时相对于nginx.exe目录路径
        index  index.html;
        try_files $uri /index.html;  # SPA 支持
    }

    location /api/ {
        proxy_pass http://127.0.0.1:3000/; # 后端服务地址
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        add_header Access-Control-Allow-Origin *;  # 跨域
    }
}
```

## 保存配置重新启动
1. 检查配置是否正常
```bash
nginx -t 
```

2. 重启服务
```bash
nginx -s reload
```

## 多配置文件
1. 在 conf目录下新建confs文件夹，自定义.conf的文件放在这个文件夹下边
2. 修改conf/nginx.conf文件 增加
```yaml
http {
    include       mime.types;
    default_type  application/octet-stream;

    # 统一包含其他配置文件
    include confs/*.conf;
}
```