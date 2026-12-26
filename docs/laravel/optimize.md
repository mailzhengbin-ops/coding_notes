# 性能优化
以下项目只是对Laravel的性能优化，不是必须项，过度追求只会导致项目更加复杂，根据项目需要合理配置
## 消息队列
Job、Queue、Worker
| 概念 | 职责 |
|---|---|
| Job（任务） | 定义具体要执行的工作，会被分发到指定Queue中 |
| Queue（队列） | 存放待执行的Job的“通道”（可以使用Redis作为这个通道），不同Queue用不同队列名区分 |
| Worker（工作进程） | 从Queue中获取Job并执行 |

### 1. 创建Job
```php
<?php

namespace App\Jobs;

use App\Services\DeckImportService;
use Illuminate\Contracts\Queue\ShouldQueue;

class ImportDeckJob implements ShouldQueue
{
    public function handle(DeckImportService $service): void
    {
        // 执行卡组导入逻辑
        解析并校验文件，创建卡组、子卡组及卡         片，完成数据导入。
    }
}
```
### 2. 分发Job
```php
use App\Jobs\ImportDeckJob;

// 分发到默认队列
ImportDeckJob::dispatch();

// 分发到 imports 队列
ImportDeckJob::dispatch()->onQueue('imports');
```

### 1. 启动worker处理队列任务
```php
# 处理默认队列
php artisan queue:work

# 处理 imports 队列
php artisan queue:work redis --queue=imports

# 同时监听多个队列
php artisan queue:work redis --queue=high,imports,default
```
### jobs处理失败
异步任务（job）的尝试次数超过此限制后，将被插入到`failed_jobs`数据库表（该表随应用创建）中。
> 同步分派的失败任务不会被存储到此表中，它们的异常将由应用程序立即处理。

## 改用FrankenPHP
PHP-FPM不将Laravel应用常驻内存，每次请求都要重启应用，这会导致执行效率低下，因此在必要时更换更高性能的应用服务器是一个更好的选择

### 安装Octane
```bash
composer require laravel/octane
```
### 下载并启用[FrankenPHP](https://frankenphp.dev/zh/)
```bash
# 选择FrankenPHP并安装，加载配置到项目
php artisan octane:install

# 启用FrankenPHP（默认选中）
php artisan octane:start
```
> 此外，Octane还提供了Swoole、RoadRunner

### 通过Nginx反向代理到FrankenPHP：参见项目部署

## Redis缓存
Redis是介于应用和数据库之间的中间件，避免了从数据库直接读写数据时效率低下的问题
> Laravel支持多种缓存驱动器，比如redis、文件系统磁盘、数据库cache表（默认采用）

### 选择缓存驱动器
```php
CACHE_STORE=redis
```
> 如使用redis来缓存，必须安装PhpRedis扩展

### 缓存使用（存入/取出）
需要缓存什么内容（常读取但不常变化）以及何时使用缓存内容是开发者自己决定的

> 案例：利用index方法，通过缓存方式实现热门文章查询
```php
public function index(): array
{
    // 如果缓存存在，直接读取；如果不存在，执行数据库查询并讲查询到的数据写入缓存
    $articles = Cache::remember(
        'hot_articles',
        3600,
        fn () => Article::where('hot', true)->get()
    );
    // 以数组形式返回热门文章
    return $articles->toArray();
}
```
## 文件存储
合理安排文件的存储位置，数量众多、体积较大的文件优先考虑存储在远程，避免本机磁盘占用过大
```php
// 向storage/app/public/test.txt写入Hello Laravel
Storage::disk('public')->put('test.txt', 'Hello Laravel');
```
| Disk | 存储位置 | 访问方式 |
| :--- | :--- | :--- |
| `local` | 服务器本地 `storage/app/private/` | 默认不能直接通过浏览器访问 |
| `public` | 服务器本地 `storage/app/public/` | 通过 `public/storage` 访问 |
| `oss` | 阿里云 OSS | 通过网络访问 |
