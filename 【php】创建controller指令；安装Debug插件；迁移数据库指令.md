迁移数据库指令
```bash
php artisan migrate
```

生成一个app_key，在.env中的APP_KEY
```bash
php artisan key:generate
```



创建一个controller
```bash
php artisan make:controller SearchController
```

安装插件

- 参考地址 https://blog.csdn.net/weixin_44827418/article/details/117443687

```bash
composer require barryvdh/laravel-debugbar
```

next
```bash
php artisan vendor:publish --provider="Barryvdh\Debugbar\ServiceProvider"
```
