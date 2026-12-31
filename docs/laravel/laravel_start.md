# Laravel工具链
| 工具名 | 用途 |
|---|---|
| Inertia.js | 连接 Laravel 后端与 React 前端，实现单体式应用开发 |
| Wayfinder | 让PHP代码成为唯一的数据源，保持前后端契约同步，解决一致性问题 |
| Fortify | 提供登录、注册、密码重置等身份认证功能 |
| Pint | PHP 代码风格检查与自动格式化 |
| Pest | PHP 自动化测试框架 |
| Larastan | 基于PHPStan，Laravel的静态分析工具 |
| Boost | 为 AI 编程助手提供 Laravel 开发上下文、文档和工具支持 |
| shadcn/ui | 基于react的组件库，提供skill和MCP，基于TanStack Table的数据表组件 |


# 前端工具链
| 工具名 | 用途 |
|---|---|
| Inertia.js | 连接 Laravel 后端与 React 前端，实现单体式应用开发 |
| Wayfinder | 让PHP代码成为唯一的数据源，保持前后端契约同步，解决一致性问题 |
| Fortify | 提供登录、注册、密码重置等身份认证功能 |
| Pint | PHP 代码风格检查与自动格式化 |
| Pest | PHP 自动化测试框架 |
| Larastan | 基于PHPStan，Laravel的静态分析工具 |
| Boost | 为 AI 编程助手提供 Laravel 开发上下文、文档和工具支持 |

### 常用命令

| 工具 | 执行命令 |
|---|---|
| Pest / PHPUnit | `php artisan test` |
| PHPStan / Larastan | `vendor/bin/phpstan analyse` |
| Laravel Pint | `vendor/bin/pint` |


# Laravel项目启动

## 开发环境
**JS环境**：[Node.js](https://nodejs.org/zh-cn)和npm（Node.js捆绑）
```bash
# 检查
node -v
npm -v

# 如果npm版本号无法输出，可能是npm.ps1被拦截了，执行如下放开
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

**PHP环境**：PHP、Composer、Laravel installer
```bash
# php.new 提供的一键安装命令
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
# 检查
laravel --version
php -v
composer -v
```
> [php.new提供](https://php.new/)安装的是Herd Lite环境，其提供的PHP仅包含了Laravel 运行所需的基础扩展且无法自行扩展，必要时需要安装完整版的PHP；更新时重新运行安装命令即可。

+ Web服务器：默认采用php内置的开发服务器，通过`php artisan serve`启动
+ 数据库：默认采用Laravel内置的sqlite，并且执行了必要的迁移来创建数据库表

## 创建项目

```bash
# 执行Laravel初始化指令，从而创建项目
laravel new example-app
```
创建项目时，可以选择使用[Starter Kits](https://laravel.com/framework/docs/starter-kits)开发套件，其提供了众多开箱即用的功能

## 项目构建

```bash
# 安装前端npm依赖，打包前端文件
npm install && npm run build

# 启动laravel开发服务器、vite开发服务器、队列监听器
composer run dev
```
在开发环境，无需安装npm依赖和打包前端文件，一般使用`composer run dev`即可
> 注意：项目composer命令只能在`composer.json` 的同级目录运行，全局composer则不需要  
