---
title: 从零搭建 LNMP 网站：用 Debian 13 做个人首页和动态公告
published: 2026-12-23
description: "从 VMware 打开 Debian 虚拟机开始，配置 APT 和 Nginx，在 8080 端口发布个人首页，再用 PHP-FPM 和 MariaDB 做一个刷新即可看到新内容的公告页，附分步验证、排错和备份方法。"
tags: ["Linux", "Debian", "LNMP", "Nginx", "PHP", "MariaDB"]
category: 教程
draft: false
---

在浏览器里打开 `/news.php`，标题是 **Hello LNMP**。保持这个标签页开着，去数据库里改一行记录，再回来刷新，标题就变成了 **Welcome to Net Club**。整个过程中，网页文件一行都没改。

这篇教程就带你做出这个小网站。我们先让 Windows 浏览器访问虚拟机里的静态首页，再逐个接入 PHP 和数据库。每加一个组件，都用一条命令或一个网址验证它。这样，遇到白屏时就知道该从哪里查起。

| 在 Windows 浏览器中打开 | 预期结果 | 能验证什么 |
| --- | --- | --- |
| `http://192.168.80.132/` | Welcome to nginx! | 虚拟机的 80 端口可达 |
| `http://192.168.80.132:8080/` | Hello, Alex! | 自己的站点目录和首页配置正确 |
| `http://192.168.80.132:8080/test.php` | PHP OK | Nginx 能把请求交给 PHP-FPM |
| `http://192.168.80.132:8080/news.php` | 数据库中的公告 | PHP 能以网页进程的身份读到数据 |

**先别照抄 IP。** 这里的 `192.168.80.132` 是示例地址，第二节会教你找到自己的地址。文中配图来自《LNMP 图解操作手册》，展示操作示例和预期结果。

## 一、在 VMware 中打开 Debian

实验使用一台独立的 Debian 13（trixie）虚拟机，Windows 是宿主机。课程镜像已安装 nano 和 SSH 服务端，提供普通用户 `user` 和管理员 `root`，没有预装 sudo。请提前准备两个账号的密码。以下操作都在本地实验环境完成，不需要把端口映射到公网。

1. 保留原压缩包，用 7-Zip 解压到独立文件夹。打开资源管理器的「查看 → 显示 → 文件扩展名」。
2. 在 VMware Workstation 里选择「文件 → 打开」，选中 **.vmx** 配置文件。把磁盘文件和快照留在原目录，单独挂载基础盘可能看不到快照里的改动。
3. 在虚拟机设置里把网络适配器设为 **NAT**，勾选「启动时连接」。如果刚解压的副本首次启动时询问移动还是复制，选择「我已复制该虚拟机」。

![课程目录里第一行的 vmx 是要打开的配置文件，下面两行是虚拟磁盘](./1.png)

如果原来的 DVD 路径失效，断开虚拟光驱后从硬盘启动。遇到“正在使用”提示，先检查其他 VMware 窗口和进程，别直接删除锁文件。点击虚拟机画面让键盘进入控制台，按 **Ctrl + Alt** 释放键盘和鼠标。

### 第一次登录，先练习读写文件

在 `login:` 后输入 `user`，回车。输入密码时屏幕通常没有任何变化，输完直接回车。出现命令提示符后逐行执行，提示符里的 `$` 不用输入。

```bash
whoami
pwd
cd ~
mkdir -p web-demo
cd web-demo
echo Hello > hello.txt
ls -la
cat hello.txt
cd ..
```

`whoami` 显示当前身份，`pwd` 显示所在目录。这里在主目录下创建了一个练习目录，再把 Hello 写入文件。看到 `cat` 输出 Hello 就成功了。注意 `>` 会覆盖旧内容。可以试试输入 `cat he` 后按 Tab 补全文件名，再按上方向键调出上一条命令。

## 二、从 Windows 连进虚拟机

在 Debian 控制台查看地址、默认路由和域名解析结果。

```bash
ip -br -4 addr
ip route
getent hosts mirrors.tuna.tsinghua.edu.cn
```

![ens33 的地址是 192.168.80.132/24，默认网关是 192.168.80.2](./6.png)

图中有三个地址，选错一个就可能连不上。

- `127.0.0.1` 指当前机器自己。在 Windows 打开它，访问的是 Windows 本机。
- `ens33` 那行的 **192.168.80.132** 才是虚拟机地址。浏览器里去掉后面的 `/24`。
- `default via` 后的 `192.168.80.2` 是网关。只有 lo 时先检查网卡是否连接，已有地址和默认路由但域名查不到时，再检查宿主机网络和虚拟机 DNS。

想在 Windows 终端中复制粘贴命令，可以先在 **Debian** 查看 SSH 服务和主机公钥指纹。

```bash
systemctl is-active ssh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

服务显示 `active` 后，打开 **Windows PowerShell**，替换 IP 再执行。

```powershell
Test-NetConnection 192.168.80.132 -Port 22
ssh user@192.168.80.132
```

第一条的 `TcpTestSucceeded` 应为 True。首次连接时，核对终端展示的 ED25519 指纹与控制台一致，再输入 `yes` 和普通用户密码。遇到主机密钥变化警告，先重新核实 IP 和指纹。SSH 不可用也可以全程用 VMware 控制台。

### 接下来在哪个窗口输入命令？

| 位置 | 怎么辨认 | 在这里做什么 |
| --- | --- | --- |
| Windows PowerShell | 提示符常以 PS 开头 | 测端口、发起 SSH |
| Debian 终端 | 登录后通过 whoami 确认身份 | 运行 apt、systemctl、curl |
| nano 编辑器 | 顶部是文件名，底部有 ^O 和 ^X | 输入配置或代码，Ctrl + O、回车保存，Ctrl + X 退出 |
| MariaDB 控制台 | 提示符类似 MariaDB [club]> | 输入 SQL，末尾加分号，exit 返回 Debian |

在 Debian 里确认版本，再切换管理员。执行 `su -` 时要输入 **root 的密码**。

```bash
cat /etc/os-release
su -
whoami
```

确认系统是 Debian 13、代号 trixie，最后一行输出 root。下文的 Bash 命令都在 Debian 管理员终端执行。重新登录后需要再次切换身份。

## 三、让 APT 能从网络安装软件

课程镜像最初只配置了 DVD 光盘源。如果你的机器已经有可用的 trixie 网络源，可以直接跳到本节的验证步骤。

```bash
cat /etc/apt/sources.list
ls -la /etc/apt/sources.list.d/
```

如果额外目录里有 `.list` 或 `.sources` 文件，先查看里面启用了哪些仓库，避免重复添加。下面按主文件只有一条 `deb cdrom:`、额外目录为空的情况操作。

### 备份并编辑源文件

```bash
cp -a -n /etc/apt /root/apt-before-$(date +%Y%m%d-%H%M%S)
ls -ld /root/apt-before-*
nano /etc/apt/sources.list
```

记下刚生成的备份目录名。在光盘源那一行开头加英文 `#`，另起三行写入以下内容。

```text
deb https://mirrors.tuna.tsinghua.edu.cn/debian trixie main
deb https://mirrors.tuna.tsinghua.edu.cn/debian trixie-updates main
deb https://security.debian.org/debian-security trixie-security main
```

前两行分别提供基础软件和稳定版更新，第三行保留 Debian 官方安全更新源。按 **Ctrl + O**，确认下方文件名，按回车写入，再按 **Ctrl + X** 退出。如果误改且尚未保存，按 Ctrl + X 后选 N 放弃。

![nano 保存时确认文件路径为 /etc/apt/sources.list](./12.png)

### 验证软件源

```bash
cat /etc/apt/sources.list
apt update
apt-cache policy nginx
```

`apt update` 只更新软件索引。检查是否有仓库下载失败，再看 nginx 的 `Candidate` 是否有版本号。遇到域名解析失败，回到第二节检查网络。遇到证书错误，先用 `date` 核对时间并检查系统是否安装了 ca-certificates。

需要撤销时，只恢复刚改过的文件。把下面的时间戳换成实际备份名，先确认能看到原来的光盘源。

```bash
cat /root/apt-before-20261223-143000/sources.list
cp -i /root/apt-before-20261223-143000/sources.list /etc/apt/sources.list
```

恢复后会回到原先的光盘源状态。要继续安装，仍需配置可用的网络源。

## 四、先跑通 Nginx 默认页

```bash
apt install nginx curl nano
systemctl enable --now nginx
systemctl is-active nginx
curl -I http://127.0.0.1/
```

`enable --now` 同时设置开机启动并立即启动服务。`curl -I` 只取响应头，预期第一行带有 `200 OK`。接着在 Windows 浏览器打开 `http://192.168.80.132/`。

![Windows 浏览器中预期看到的 Welcome to nginx 欢迎页](./15.png)

如果虚拟机里返回 200，Windows 却超时，先在 PowerShell 运行 `Test-NetConnection 192.168.80.132 -Port 80`。检查当前 IP、VMware NAT 网卡和防火墙规则。此时还没用到 PHP，先把主机到虚拟机的访问问题解决。

## 五、在 8080 端口发布个人首页

保留 80 端口的欢迎页，方便随时对照。给自己的站点单独建目录。

```bash
mkdir -p /var/www/student-site
cd /var/www/student-site
pwd
nano index.html
```

把下面的 HTML 写进编辑器，把 Alex 换成你的昵称。

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>Net Club</title>
</head>
<body>
  <h1>Hello, Alex!</h1>
  <p>My first Linux website.</p>
</body>
</html>
```

保存后运行 `nano /etc/nginx/sites-available/student-site`，写入完整的站点配置。

```nginx
server {
    listen 8080;
    server_name _;
    root /var/www/student-site;
    index index.html;
}
```

访问 `http://虚拟机IP:8080/` 时，`listen` 决定由哪个端口接收请求，`root` 给出文件目录，`index` 指定访问目录时要找的首页。三者合起来，最终读到的就是 `/var/www/student-site/index.html`。

### 启用站点，让配置生效

```bash
cd /etc/nginx/sites-enabled
ln -s ../sites-available/student-site student-site
ls -l student-site
nginx -t
```

软链接让 Nginx 加载刚写的配置。只需创建一次，提示 `File exists` 时用 `ls -l` 核对目标。等检查出现 `syntax is ok` 和 `test is successful` 后，再重载服务。

```bash
systemctl reload nginx
curl http://127.0.0.1:8080/
```

![curl 返回带有 Hello, Alex! 的首页 HTML](./19.png)

Windows 打开 `http://192.168.80.132:8080/`，应该能看到自己的昵称。去掉 `:8080` 试试，浏览器会按 HTTP 默认端口 80 访问，于是又回到欢迎页。

### 主动制造一次 404

```bash
curl -I http://127.0.0.1:8080/missing.html
tail -n 3 /var/log/nginx/access.log
tail -n 5 /var/log/nginx/error.log
```

这次预期就是 404。在访问日志中找 `HEAD /missing.html`，再到错误日志里看 Nginx 尝试打开的路径。如果路径指向其他目录，就有线索去检查端口和站点配置了。

趁静态页已经跑通，保存一份可以对照的配置和网页。以下备份使用固定文件名，重复练习时请先给旧备份改名。

```bash
tar -czf /root/static.tgz -C /var/www student-site
cp /etc/nginx/sites-available/student-site /root/static.conf
tar -tzf /root/static.tgz
```

## 六、让 Nginx 执行 PHP 页面

静态首页只需要读取文件。公告页多了两步，先运行 PHP 代码，再由代码查询数据库。LNMP 中的 L 是 Linux，N 是 Nginx，M 在这里用兼容 MySQL 的 MariaDB，P 是 PHP。

一次公告请求会经过下面这条路径。

```text
浏览器请求 /news.php
  → Nginx 在 8080 端口接收请求
  → PHP-FPM 运行 news.php
  → PHP 通过 PDO 向 MariaDB 查询公告
  ← MariaDB 返回一行文字
  ← PHP 将文字放进 HTML，Nginx 把结果发给浏览器
```

如果中途关过机，先用 `ip -br -4 addr` 重新确认地址，再用 `curl -I http://127.0.0.1:8080/` 确认静态站点还在运行。

### 安装并找到 PHP-FPM 的套接字

```bash
apt update
apt install mariadb-server php-fpm php-mysql php-cli
php -v
ls /etc/php/
```

`php-cli` 提供终端里的 php 命令，`php-fpm` 负责处理网页请求，`php-mysql` 提供访问数据库所需的驱动。仅凭 `php -v` 还不能判断网页能否执行 PHP。

本例使用 PHP 8.4。如果实际版本不同，下面的服务名、配置目录和套接字路径都要一起调整。

```bash
systemctl enable --now mariadb php8.4-fpm
systemctl is-active mariadb php8.4-fpm
ls -l /run/php/
```

![两个服务均为 active，运行目录里有 php8.4-fpm.sock](./24.png)

记下 `php8.4-fpm.sock` 的完整路径。这个文件是本机两个进程通信的入口，Nginx 通过它把 PHP 请求交给 FPM。

### 修改原有的 server 块

再次执行 `nano /etc/nginx/sites-available/student-site`。在原来的最后一个右花括号前插入 location 块。保存后，**整个文件**如下，注意不要把第二份 server 追加到末尾。

```nginx
server {
    listen 8080;
    server_name _;
    root /var/www/student-site;
    index index.html;

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
    }
}
```

`\.php$` 匹配以 .php 结尾的路径。这里引用 Debian 提供的 FastCGI 配置片段，并指定上一步查到的套接字。先检查再重载，成功后再创建测试文件。

```bash
nginx -t && systemctl reload nginx
nano /var/www/student-site/test.php
```

文件中只写两行。

```php
<?php
echo "PHP OK";
```

保存退出后执行 `curl -i http://127.0.0.1:8080/test.php`，再用 Windows 打开 `http://192.168.80.132:8080/test.php`。

![PHP 测试页应只显示 PHP OK](./25.png)

**检查正文是否只有 PHP OK。** 如果浏览器下载文件或显示了原始 PHP 代码，先停止添加业务脚本。用 `nginx -T` 在本机确认生效的 8080 配置里包含 PHP 处理规则。若返回 502，优先检查 FPM 是否运行、套接字是否存在，以及错误日志中的路径是否一致。

## 七、在 MariaDB 中创建第一条公告

在 Debian 终端输入 `mariadb`。看到 `MariaDB [(none)]>` 后，切换到 SQL 语法。每条语句用英文分号结束。如果提示符变成 `->`，通常是语句还没结束，可输入 `\c` 取消本次输入。

### 建库、建表、写入数据

```sql
SHOW DATABASES;
CREATE DATABASE club CHARACTER SET utf8mb4;
USE club;

CREATE TABLE notice (
    id INT PRIMARY KEY,
    msg VARCHAR(100) NOT NULL
);

SHOW TABLES;
INSERT INTO notice (id, msg) VALUES (1, 'Hello LNMP');
SELECT id, msg FROM notice WHERE id = 1;
```

可以把 club 理解成存放社团数据的库，notice 是里面的一张公告表。`id` 是主键，同一个编号只能出现一次。`msg` 存放公告正文，最多 100 个字符且不能为 NULL。后面网页会固定读取编号 1。

![查询结果中 id 为 1，msg 为 Hello LNMP](./29.png)

再次练习时，如果提示数据库或表已存在，先执行 `USE club;` 和 `SHOW TABLES;` 检查原有内容。若编号 1 已存在，直接查询即可，重复插入会遇到主键冲突。

### 只允许网页读取公告表

在同一个 MariaDB 窗口执行以下语句。若第一条提示账号已存在，先停下，用 `SHOW CREATE USER 'www-data'@'localhost';` 和 `SHOW GRANTS FOR 'www-data'@'localhost';` 确认账号用途及权限。

```sql
CREATE USER 'www-data'@'localhost' IDENTIFIED VIA unix_socket;
GRANT SELECT ON club.notice TO 'www-data'@'localhost';
SHOW GRANTS FOR 'www-data'@'localhost';
exit
```

这里有两个同名身份。Linux 的 `www-data` 是运行 PHP 脚本的系统用户，MariaDB 的 `'www-data'@'localhost'` 是刚创建的数据库账号。`unix_socket` 认证让 MariaDB 通过本机套接字核对连接进程的系统身份。这个新账号只获得了查询公告表的权限，后面的修改操作仍由管理员完成。

同一台机器上其他以 www-data 运行的程序也能使用这份权限。因此本例适合独立练习机，多站点共用服务器时应分别隔离进程用户和数据库权限。

### 用网页的身份试读一次

回到 Debian 管理员终端，检查 PHP-FPM 工作进程配置，再临时以 www-data 身份发起查询。

```bash
grep '^user' /etc/php/8.4/fpm/pool.d/www.conf
runuser -u www-data -- mariadb club -e 'SELECT * FROM notice;'
```

![PHP-FPM 的用户为 www-data，以这个身份查询能读到 Hello LNMP](./30.png)

如果这一步出现 `Access denied`，先核对 FPM 的用户、MariaDB 的认证方式和授权范围。管理员可以读表，只能证明管理员拥有权限。这里要证明网页进程也能读。

## 八、用 PHP 把查询结果写到页面上

执行 `nano /var/www/student-site/news.php`，填入以下完整代码。PHP 变量前的美元符号需要保留。

```php
<?php
header('Content-Type: text/html; charset=utf-8');

$dsn = 'mysql:host=localhost;dbname=club;charset=utf8mb4';
$db = new PDO($dsn, 'www-data', '');

$sql = 'SELECT msg FROM notice WHERE id = 1';
$msg = $db->query($sql)->fetchColumn();

if ($msg === false) {
    http_response_code(404);
    echo '<h1>暂无公告</h1>';
    exit;
}

echo '<h1>' . htmlspecialchars($msg, ENT_QUOTES, 'UTF-8') . '</h1>';
```

这几行里有三个容易忽略的细节。

1. **保留 localhost。** 在本例 Debian 环境中，PDO MySQL 用 localhost 走本地 Unix 套接字。改成 127.0.0.1 就会改走 TCP，前面配置的身份认证也就用不上了。密码参数留空是因为数据库核对系统身份。
2. **判断是否读到了记录。** 查询只取 msg 一列，`fetchColumn()` 直接拿到它的值。如果没有编号为 1 的公告，页面会返回 404 并显示“暂无公告”，方便与路径写错区分。
3. **输出前转义。** 假设公告内容是 `<有奖问答> & 分享会`，`htmlspecialchars` 会把特殊字符转换成 HTML 实体，让浏览器按文字显示。

### 分三步验收

```bash
php -l /var/www/student-site/news.php
runuser -u www-data -- php /var/www/student-site/news.php
curl -i http://127.0.0.1:8080/news.php
```

第一条只检查语法，预期出现 `No syntax errors detected`。第二条验证脚本能否以 www-data 身份查库并输出 HTML。第三条才真正经过 Nginx 和 PHP-FPM，响应应包含 `200 OK` 和 `<h1>Hello LNMP</h1>`。

在 Windows 打开 `http://192.168.80.132:8080/news.php`，保留这个标签页。

![更新前，公告页显示 Hello LNMP](./31.png)

### 只改一行数据，看看页面会不会变

在 Debian 输入 `mariadb club`，用管理员身份进入 club 库。先确认目标行，再更新并读回。

```sql
SELECT id, msg FROM notice WHERE id = 1;
UPDATE notice SET msg = 'Welcome to Net Club' WHERE id = 1;
SELECT id, msg FROM notice WHERE id = 1;
exit
```

`WHERE id = 1` 把更新范围限定在这一条公告。省略 WHERE 会修改表里的所有行。现在回到刚才的标签页，按 **Ctrl + F5**。

![同一网址刷新后，公告变成 Welcome to Net Club](./33.png)

地址依然是 `/news.php`，标题已经变了。浏览器每发起一次新请求，PHP 就重新执行一次 SELECT，所以不用修改 PHP 文件，也不用重载 Nginx。再打开 `/`，静态首页依然显示你的昵称，因为它始终读取 index.html。

想把两个页面连起来，可以在 index.html 的 `</body>` 前加一行。保存后刷新首页，点击链接就能查看公告。

```html
<p><a href="/news.php">查看社团最新公告</a></p>
```

## 九、遇到报错，先找最后一个成功的步骤

| 现象 | 先检查什么 |
| --- | --- |
| Debian 本机能打开，Windows 超时 | 重新确认 IP，在 PowerShell 测试 8080 端口 |
| 一直看到 Welcome to nginx! | 地址是否带了 :8080，软链接是否正确，是否重载过配置 |
| 首页正常，test.php 返回 502 | PHP-FPM 服务状态、套接字路径和访问权限 |
| test.php 正常，news.php 返回 500 | PHP 语法、PDO 驱动、数据库连接和表名 |
| 页面显示“暂无公告” | 查询 club.notice 中是否存在 id 为 1 的记录 |
| SQL 查询成功，网页提示 Access denied | 用 runuser 重测，核对进程用户及 localhost 连接方式 |

碰到空白页，先看状态码，再对照刚才请求的时间查日志。

```bash
curl -i http://127.0.0.1:8080/news.php
tail -n 15 /var/log/nginx/error.log
systemctl is-active php8.4-fpm mariadb
ls -l /run/php/
journalctl -u php8.4-fpm -n 15 --no-pager
nl -ba /var/www/student-site/news.php
```

提示语法错误时，把报错行和上一行一起看，尤其注意缺少分号、弯引号和写错的 `->`。如果日志写着 `could not find driver`，检查 CLI 和 FPM 各自的模块配置。

```bash
php -m | grep -i pdo_mysql
ls -l /etc/php/8.4/fpm/conf.d/*pdo_mysql*
```

如果缺少驱动，安装 `apt install php-mysql`，执行 `systemctl restart php8.4-fpm`，再用 curl 请求公告页。命令行与 FPM 可以使用不同的配置，最终以网页请求结果为准。

## 十、保存网站、配置和数据库

只复制网页目录会漏掉公告数据，只导出数据库又无法还原站点。下面把三部分存到同一个新目录，最后列出归档内容并检查 SQL 文件中是否包含公告记录。

```bash
backup=$(mktemp -d /root/lnmp-backup.XXXXXXXX)
echo "$backup"
mariadb-dump club > "$backup/club.sql"
tar -czf "$backup/lnmp.tgz" -C /var/www student-site
cp /etc/nginx/sites-available/student-site "$backup/lnmp.conf"
ls -lh "$backup"
tar -tzf "$backup/lnmp.tgz"
grep -F 'Welcome to Net Club' "$backup/club.sql"
```

如果你用了自己的公告文字，最后一行也要换成对应内容。恢复时，网页归档对应 `/var/www/`，配置文件对应 `sites-available/student-site`，SQL 文件需要导入 club 库。单独导出 club 库不会带上数据库账号与授权，换机器后还要按第七节重新配置，并核对 PHP-FPM 版本和站点软链接。

关机或恢复快照前，把备份另存到虚拟机之外。最后再分别打开首页和公告页，试着说出它们的内容存在哪里。能解释为什么改昵称要编辑 HTML、改公告只需要执行 UPDATE，就已经弄清楚这个小网站是怎样运行的了。

## 参考资料

- [清华大学开源软件镜像站的 Debian 配置说明](https://mirrors.tuna.tsinghua.edu.cn/help/debian/)
- [Nginx 入门指南](https://nginx.org/en/docs/beginners_guide.html)
- [Debian 13 的 php-fpm 软件包](https://packages.debian.org/trixie/php-fpm)
- [MariaDB 的 unix_socket 身份认证](https://mariadb.com/docs/server/reference/plugins/authentication-plugins/authentication-plugin-unix-socket)
