# 千夜管理系统

参考项目：芋道源码（https://gitee.com/zhijiantianya/ruoyi-vue-pro）

**简化参考项目功能与数据，只保留核心功能。**

按下面的步骤在本地启动后台和前端，完成首次登录。

## 1. 准备环境

- JDK 17、IntelliJ IDEA
- MySQL 8.0、Redis 7
- Node.js 22.22.1 或更高的 22.x 版本，也可以用 24.11.0 及以上版本
- pnpm 10.28.0

下载前后端项目，放在同一个目录下。下面的命令以 Bash（Linux、macOS 或 Windows WSL）为例。

```text
项目目录/
├── qianye-backend-basic/  后端项目-boot
└── qianye-ui/    前端项目-vue3
```

## 2. 准备 MySQL 和 Redis

下面两种方式任选一种。

### 方式一：用 Docker 搭建

启动 Docker。先把命令中的三个 `replace-...` 换成你自己的密码。示例将 MySQL 数据存到宿主机的 `~/qianye-data/mysql`，可以换成自己的绝对路径。创建目录和挂载时使用同一路径。

```bash
mkdir -p "$HOME/qianye-data/mysql"

docker run -d --name qianye-mysql \
  -p 127.0.0.1:3306:3306 \
  -e MYSQL_ROOT_PASSWORD='replace-mysql-root-password' \
  -e MYSQL_DATABASE=qybasic \
  -e MYSQL_USER=qianye \
  -e MYSQL_PASSWORD='replace-mysql-app-password' \
  -v "$HOME/qianye-data/mysql:/var/lib/mysql" \
  mysql:8.0

docker run -d --name qianye-redis \
  -p 127.0.0.1:6379:6379 \
  redis:7 redis-server --requirepass 'replace-redis-password'
```

宿主机数据目录为空时，MySQL 首次启动会创建 `qybasic`。后端使用 MySQL 用户 `qianye`、应用密码以及上面设置的 Redis 密码。[MySQL 镜像文档](https://hub.docker.com/_/mysql) · [Redis 镜像文档](https://hub.docker.com/_/redis)

### 方式二：使用本地已有的 MySQL 和 Redis

确认 MySQL 和 Redis 已启动，用数据库客户端创建空库 `qybasic`，字符集选 `utf8mb4`。

### 导入初始化脚本

用数据库客户端选中 `qybasic`，按需执行后端项目中的脚本。脚本会重建同名表，请在新库初始化时执行。

- [sql/mysql/qianye-basic.sql](sql/mysql/qianye-basic.sql) 初始化基础表和数据，首次搭建时执行。
- [sql/mysql/quartz.sql](sql/mysql/quartz.sql) 初始化定时任务表。本地默认关闭 Quartz，启用 Quartz 的 JDBC 存储时，在基础脚本之后执行。

## 3. 启动后端

在 IDEA 打开 `qianye-backend-basic`，按 Maven 项目导入，项目 JDK 选 17。依赖加载完成后，打开 [application-local.yaml](qianye-server/src/main/resources/application-local.yaml)，修改两处连接配置。

- `spring.datasource.dynamic.datasource` 下的 `master` 和 `slave` 都指向 `qybasic`，填上实际的 MySQL 地址、端口、用户名和密码。Docker 方式使用 `127.0.0.1:3306`。
- `spring.data.redis` 填实际的地址、端口和密码。Docker 方式使用 `127.0.0.1:6379`。已有 Redis 没有密码时，将 `password` 设为空字符串。

在 IDEA 中运行 `QianyeServerApplication`。默认使用 `local` 配置，后端端口为 `49080`。

## 4. 启动前端

另开一个终端，进入 `qianye-ui`。确认 `.env.local` 中的 `VITE_BASE_URL` 为 `http://localhost:49080`，`VITE_API_URL` 为 `/admin-api`。

```bash
pnpm install --frozen-lockfile
pnpm dev
```

## 5. 首次登录

打开 `pnpm dev` 在终端打印的 `Local` 地址。用初始账号 `admin` 和密码 `admin123` 登录，按页面提示完成滑块验证。登录后能看到首页和侧栏菜单，就搭建完成了。首次登录后可以在个人中心修改初始密码。
