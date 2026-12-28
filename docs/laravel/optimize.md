# 性能优化
以下项目只是对Laravel的性能优化，不是必须项，过度追求只会导致项目更加复杂，根据项目需要合理配置
## 消息队列
Job、Queue、Worker
| 概念 | 职责 |
|---|---|
| Connection（连接） | 定义队列的驱动器，例如 Database、Redis |
| Job（任务） | 定义具体要执行的工作，会被分发到指定 Queue 中 |
| Queue（队列） | 存放待执行 Job 的逻辑通道，不同 Queue 使用不同队列名称区分 |
| Worker（工作进程） | 从指定的 Queue 中获取 Job 并执行 |

### 1.创建Job
```php
// Jobs/ImportDeck.php

class ImportDeck implements ShouldQueue {
    use Queueable;

    public function __construct(
        // 接收Job所需的数据
        public User $user,
        public string $content
    ) {}

    // 当Worker从队列中取出该Job时执行
    public function handle(DeckImportService $service): void {
        // 调用卡组导入服务执行卡组导入
        $deck = $service->importFor($this->user, $this->content);
        // 导入完成后，可以触发“卡组已导入”Even
        DeckImported::dispatch($deck);
    }

    // worker处理此job时执行
    public function failed(?Throwable $exception): void {
        // 向用户发送任务失败通知等...
    }
}
```
> $exception 会根据Job的不同失败原因，接收对应的异常对象，以便后续处理

### 2. 分发Job
```php
// Controllers/DeckController.php

// 分发到默认（default）队列
ImportDeck::dispatch($user, $content);

// 或分发到 imports 队列
ImportDeck::dispatch($user, $content)->onQueue('imports');
```

### 1. 启动worker处理队列任务
```bash
# 使用默认连接，处理 default 队列
php artisan queue:work

# 使用 Redis 连接，处理 imports 队列
php artisan queue:work redis --queue=imports

# 使用 Redis 连接，按优先顺序处理多个队列
php artisan queue:work redis --queue=high,imports,default
```
### Job 处理失败
异步任务（job）的尝试次数超过此限制后，将被插入到`failed_jobs`数据库表（该表随应用创建，用于记录执行失败的队列任务）。
> 注意：同步分派的失败任务不会被存储到此表中，它们的异常将由应用程序立即处理。

### 失败任务记录清理

- `php artisan queue:flush`：删除 `failed_jobs` 表中的所有失败任务记录。
- `php artisan queue:prune-failed`：删除超过默认 24 小时的失败任务记录。
- `php artisan queue:prune-failed --hours=48`：删除超过 48 小时的失败任务记录。

**注意：** 以上命令只删除数据库中的失败任务记录，不会删除 Job 类文件或正常队列任务。

### Supervisor
```bash
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /home/forge/app.com/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=forge
numprocs=8
redirect_stderr=true
stdout_logfile=/home/forge/app.com/worker.log
stopwaitsecs=3600
```

## Event 和 Listener
如果您的监听器将执行耗时较长的任务，例如发送电子邮件或发起 HTTP 请求，那么使用监听器队列会很有帮助
| 对比 | Job | Listener |
|---|---|---|
| 触发方式 | Controller / Service 主动分发 | Event 触发 |
| 执行方式 | Queue Worker（如果使用队列） | 同步执行或 Queue Worker |
| 是否异步 | 实现 `ShouldQueue` 后异步 | 实现 `ShouldQueue` 后异步 |
| 核心用途 | 执行独立任务 | 响应事件并执行后续操作 |

Event需要用dispatch分发（触发），被分发后其关联的全部listener会被自动执行
```php
// Controller 或 Service 中

// 卡组导入逻辑执行完成后
DeckImported::dispatch($deck);
```

### 定义 Event 
Event类中通常不写具体业务逻辑，主要负责描述某件事情已经发生，并携带相关数据。
```php
// app/Events/DeckImported.php

class DeckImported
{
    use Dispatchable, SerializesModels;

    public function __construct(
        public Deck $deck,
    ) {}
}
```

### 绑定 Listener
Listener 的作用是监听指定的 Event，并在事件发生时执行相应的业务逻辑。
> Listener类可以通过实现 ShouldQueue 接口加入队列执行
```php
// app/Listeners/SendImportNotification.php

#[Connection('sqs')]
#[Queue('listeners')]
#[Delay(60)]
class SendImportNotification implements ShouldQueue {
    public function handle(DeckImported $event): void {
        // 获取事件携带的卡组
        $deck = $event->deck;

        // 发送卡组导入成功通知
    }
    public function failed(DeckImported $event, Throwable $exception): void {
    // Listener 失败时执行
    }
}
```
Events 决定发生某个事件后触发哪些监听器（Listener），Queues 决定将哪些任务（Job 或 Listener）放到后台异步执行。

Listener 关联一个 Event，但一个 Event 可以关联多个 Listener。

同一个 Event 关联的多个 Listener 默认按顺序同步执行，只有实现 `ShouldQueue` 的 Listener 才会进入队列异步执行。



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
