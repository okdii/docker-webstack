# docker-webstack (versi kelas)

Bahan praktikal untuk slide "Docker & Docker Compose". Struktur ikut
[abukamila/docker-webstack](https://github.com/abukamila/docker-webstack),
diringkaskan untuk laptop: nginx + php84 + mysql + redis.

Image PHP mengandungi extension yang MyProjek2 perlukan: pdo_mysql, mysqli, mbstring,
bcmath, zip, intl, gd, exif, pcntl, opcache, PECL redis (phpredis) dan gnupg (+ binary gpg),
serta sqlsrv/pdo_sqlsrv dengan Microsoft ODBC Driver 18 (integrasi DEEP).
`ACCEPT_EULA=Y` dalam Dockerfile bermaksud menerima lesen Microsoft ODBC Driver.

Tetapan PHP (`docker/php/8.4/php.ini`) ikut production: memory_limit 512M,
upload/post 100M, max_execution_time 300. Nginx `client_max_body_size 100M`.
Semua service guna `restart: unless-stopped` supaya hidup semula selepas server reboot.

## Struktur

```
docker-compose.yml          # nginx, php84, mysql, redis dalam rangkaian webstack
.env                        # port + kata laluan MySQL (salin dari .env.example)
art                         # ./art <projek> <arahan artisan>
docker/nginx/nginx.conf     # include /var/www/projects/*/nginx.conf
docker/php/8.4/Dockerfile   # PHP 8.4-FPM + extension MyProjek2 + Composer
docker/php/8.4/php.ini      # tetapan PHP (memori, upload)
data/mysql/ data/redis/     # data MySQL dan Redis (bind mount)
projects/<projek>/nginx.conf  # vhost setiap projek, di-load automatik
```

## Langkah

```bash
cp .env.example .env
docker compose up -d --build
docker compose exec php84 composer create-project laravel/laravel laravel-demo
# tambah projects/laravel-demo/nginx.conf (lihat di bawah)
# ubah projects/laravel-demo/.env:
#   DB_CONNECTION=mysql, DB_HOST=mysql, DB_DATABASE/USERNAME/PASSWORD ikut .env webstack
#   REDIS_CLIENT=phpredis, REDIS_HOST=redis, CACHE_STORE=redis, SESSION_DRIVER=redis
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
./art laravel-demo migrate
```

Buka http://laravel-demo.localhost (port 80 dipakai? tukar `HTTP_PORT` dalam `.env`,
`docker compose up -d`, kemudian buka http://laravel-demo.localhost:PORT).

## Contoh vhost: projects/laravel-demo/nginx.conf

```nginx
server {
    listen 80;
    server_name laravel-demo.localhost;
    root /var/www/projects/laravel-demo/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass php84:9000;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known) {
        deny all;
    }
}
```

## Sambung ke MySQL dari host (BalauDeck)

Rangkaian `webstack` guna subnet tetap `10.210.0.0/24` (gateway `10.210.0.1`).
Sambungan dari host ke `127.0.0.1:${MYSQL_PORT}` dilihat MySQL sebagai datang dari
gateway itu, bukan `localhost`. User `@'localhost'` akan ditolak:

```
Access denied for user 'myprojek2'@'10.210.0.1'
```

Grant dari dalam container (socket = `root@localhost`, kata laluan `MYSQL_ROOT_PASSWORD`):

```bash
docker compose exec mysql mysql -uroot -p
```

```sql
CREATE USER 'myprojek2'@'10.210.0.%' IDENTIFIED BY 'kata-laluan';
GRANT ALL ON myprojek2.* TO 'myprojek2'@'10.210.0.%';
```

Di server sebenar, guna tab SSH dalam BalauDeck dan sambung ke `127.0.0.1:3306`;
port MySQL hanya diikat pada `127.0.0.1`. Sebelum `up`, pastikan subnet
`10.210.0.0/24` tidak bertembung dengan rangkaian server
(`docker network inspect`, `ip route`).

## Masalah biasa

| Simptom | Penyelesaian |
|---|---|
| port is already allocated | Tukar `HTTP_PORT` / `MYSQL_PORT` dalam `.env` |
| 502 Bad Gateway | Selepas php84 dibina semula: `docker compose restart nginx`; semak `fastcgi_pass php84:9000` |
| Halaman default / 404 | `nginx -t`, `nginx -s reload`, semak `server_name` |
| SQLSTATE Connection refused | `DB_HOST=mysql`; tunggu MySQL siap mula |
