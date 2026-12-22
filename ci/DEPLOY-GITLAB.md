# Deploy MyProjek2.0 ke docker-webstack igate (10.20.68.150) dengan GitLab CI/CD

Server Kubernetes (dev, staging, training, prod) kekal dengan job sedia ada.
Panduan ini hanya untuk **satu server, igate (10.20.68.150)**, yang menjalankan docker-webstack
secara terus. Projek di-deploy ke `/opt/docker-webstack/projects/myprojek2.0`.

## Aliran

```
Developer ─push─▶ Gitea (ICU/MyProjek2.0)
                    │  pull mirror (semua branch)
                    ▼
            GitLab myprogit.icu.gov.my/pd/myprojek2.0
                    │  pipeline schedule "myprojek2prod" (*/5 min, branch prod)
                    ▼
            Runner tag myprojek2igate  ── di 10.20.68.150, executor docker
                    │  docker.sock + /opt/docker-webstack/projects
                    ▼
   build_assets_igate (npm build) ─▶ deploy_igate (rsync, composer, artisan, reload)
```

Kenapa runner di server itu sendiri: job boleh terus guna `docker exec` dan menyalin ke
folder `projects`. Tiada SSH key, kubeconfig atau rahsia lain disimpan dalam GitLab.

---

## A. Server igate (10.20.68.150) (sekali sahaja)

### A1. Docker
Pasang Docker Engine dan plugin Compose, kemudian:
```bash
sudo systemctl enable --now docker
docker compose version
```

### A2. docker-webstack
```bash
sudo mkdir -p /opt/docker-webstack && cd /opt/docker-webstack
# salin isi folder docker-webstack ke sini (git clone / rsync)
cp .env.example .env        # HTTP_PORT=80 (tetapan MYSQL_* tidak digunakan di sini)
ip route; docker network ls # pastikan 10.210.0.0/24 tidak bertembung
docker compose up -d --build nginx php84 redis
docker compose ps
```
igate **tidak** menjalankan MySQL: database ialah shared DB di `10.20.69.18`.
Sebutkan nama service supaya `mysql` tidak dimulakan; tiada service lain bergantung kepadanya.

### A3. Folder projek
```bash
cd /opt/docker-webstack
mkdir -p projects/myprojek2.0
cp ci/myprojek2.0.nginx.conf projects/myprojek2.0/nginx.conf
vi projects/myprojek2.0/.env           # .env production (DB_HOST=10.20.69.18, REDIS_HOST=redis)
sudo chown -R 33:33 projects/myprojek2.0
docker compose exec nginx nginx -t && docker compose exec nginx nginx -s reload
```
`33` ialah uid `www-data` dalam container php84. `.env` dan `nginx.conf` dicipta di server
dan tidak disentuh oleh deploy.

### A3b. Storage dari GlusterFS (/mnt/mypro2files)
Storage Laravel **tidak** disimpan dalam folder projek. Ia di-mount dari GlusterFS, sama
seperti pod Kubernetes:

| Laluan dalam container | Sumber di host (GlusterFS) | Kegunaan |
|---|---|---|
| `/var/www/projects/myprojek2.0/storage` | `/mnt/mypro2files/myprojek2files` | framework, logs, `app/`, `app/public` (upload awam) |
| `/var/www/projects/myprojek2.0/storage/app/public/document` | `/mnt/mypro2files/public/document` | Dokumen lama sistem 1.0 |

1. Mount GlusterFS di `/mnt/mypro2files` (fstab, `_netdev`) dan pastikan Docker bermula
   **selepas** mount, supaya container tidak bind folder kosong semasa boot:
   ```bash
   sudo systemctl edit docker
   # [Unit]
   # RequiresMountsFor=/mnt/mypro2files
   ```
2. Salin `ci/docker-compose.override.yml.example` ke
   `/opt/docker-webstack/docker-compose.override.yml`. Compose membacanya secara automatik;
   fail ini hanya wujud di igate.
3. Mulakan semula container yang terlibat dan semak:
   ```bash
   docker compose up -d nginx php84
   docker compose exec php84 ls /var/www/projects/myprojek2.0/storage/app/public/document | head
   docker compose exec -w /var/www/projects/myprojek2.0 php84 php artisan storage:link
   ```

Nota:
- Fail di GlusterFS mesti boleh ditulis oleh uid `33` (www-data), sama seperti dalam pod.
- Storage ini **dikongsi** dengan prod Kubernetes: `logs/laravel.log`, sessions dan cache
  fail ditulis oleh kedua-dua deployment. Compiled views tidak bertembung kerana laluan
  projek berbeza.
- Job deploy tidak menyentuh storage (`--exclude='/storage'`).

### A4. Database (shared DB 10.20.69.18, sedia ada)
Pangkalan data dan user sudah wujud sejak migrasi projek ke Kubernetes: **tiada
`CREATE DATABASE`, `CREATE USER` atau `GRANT`**. Guna user sedia ada `vendor.pd`;
`DB_DATABASE` dan `DB_PASSWORD` disalin daripada prod Kubernetes.

Sambungan dari container php84 keluar melalui NAT Docker, jadi shared DB melihat IP igate
`10.20.68.150`. Jika muncul `Access denied` untuk host itu, user sedia ada dihadkan kepada
host lain: minta pentadbir DB membenarkan `10.20.68.150`.

`.env` projek:
```
DB_CONNECTION=mysql
DB_HOST=10.20.69.18
DB_PORT=3306
DB_DATABASE=<sama seperti prod k8s>
DB_USERNAME=vendor.pd
DB_PASSWORD=<sama seperti prod k8s>
```
Uji sambungan dari dalam php84 (firewall 3306 mesti dibuka dari igate ke 10.20.69.18):
```bash
docker compose exec php84 bash -c 'echo > /dev/tcp/10.20.69.18/3306 && echo "port 3306 OK"'
docker compose exec -w /var/www/projects/myprojek2.0 php84 php artisan migrate:status
```
`migrate --force` dalam job deploy berjalan ke DB yang **sama** dengan prod Kubernetes.
Migration yang sudah dijalankan dilangkau, tetapi migration baharu mengubah skema untuk
kedua-dua deployment: pastikan igate dan prod Kubernetes deploy commit yang sama.

### A5. GitLab Runner
```bash
# RHEL/Rocky
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.rpm.sh | sudo bash
sudo dnf install -y gitlab-runner
# Ubuntu/Debian: script.deb.sh + apt install gitlab-runner

# Sijil: myprogit hanya hantar sijil leaf, runner perlu intermediate
sudo mkdir -p /etc/gitlab-runner/certs
sudo cp gitlab-ca.crt /etc/gitlab-runner/certs/myprogit.icu.gov.my.crt   # dari repo MyProjek2.0_k8s
```

---

## B. GitLab (myprogit.icu.gov.my/pd/myprojek2.0)

### B1. Cipta runner
**Settings → CI/CD → Runners → Create project runner**

| Medan | Nilai |
|---|---|
| Tags | `myprojek2igate` |
| Run untagged jobs | tidak ditanda |
| Runner description | `myprojek2igate 10.20.68.150` |
| Protected | ditanda (branch `prod` memang protected) |
| Lock to current projects | ditanda |
| Maximum job timeout | `3600` |

Klik **Create runner**. GitLab memaparkan arahan dengan token `glrt-…`. Salin sekarang,
token hanya dipaparkan sekali.

### B2. Daftar runner di server
```bash
sudo gitlab-runner register --non-interactive \
  --url https://myprogit.icu.gov.my \
  --token glrt-xxxxxxxx \
  --tls-ca-file /etc/gitlab-runner/certs/myprogit.icu.gov.my.crt \
  --executor docker \
  --docker-image alpine:latest \
  --docker-volumes /var/run/docker.sock:/var/run/docker.sock \
  --docker-volumes /opt/docker-webstack/projects:/opt/docker-webstack/projects
sudo gitlab-runner restart
sudo gitlab-runner verify
```
Semak `/etc/gitlab-runner/config.toml` sama seperti `ci/runner-config.toml.example`.
Kembali ke **Settings → CI/CD → Runners**: runner baharu mesti **Online**.

### B3. CI/CD Variables
Tiada pemboleh ubah baharu diperlukan. Laluan dan nama container ditulis dalam job.

---

## C. Repo aplikasi (Gitea, bukan GitLab)

### C1. Tambah job
GitLab ialah **pull mirror** dari Gitea. Suntingan `.gitlab-ci.yml` di GitLab akan ditindih,
jadi buat perubahan di Gitea:

1. Tampal isi `ci/gitlab-ci-webstack.yml` di hujung `.gitlab-ci.yml` repo MyProjek2.0.
2. Commit ke `dev`, kemudian ikut aliran biasa `dev → staging → prod`.
3. Job baharu hanya berjalan pada branch `prod` (`rules`), di runner `myprojek2igate`.

### C2. Larian pipeline
- Schedule sedia ada **myprojek2prod** (`*/5 * * * *`, branch `prod`) mencetus pipeline setiap 5 minit.
- `deploy_igate` melangkau jika commit sama dengan `.last_deployed_commit`.
- Untuk larian segera: **Build → Pipelines → New pipeline**, pilih `prod`, **Run pipeline**.

### C3. Sahkan
- **Build → Pipelines**: `build_assets_igate` dan `deploy_igate` hijau.
- **Operate → Environments**: `igate` menunjukkan commit terkini.
- `curl -I http://10.20.68.150` → `200`.
- Server: `cat /opt/docker-webstack/projects/myprojek2.0/.last_deployed_commit`.

---

## Masalah biasa

| Simptom | Punca | Penyelesaian |
|---|---|---|
| Job `pending`: no runner | Tag salah, runner offline atau tidak protected | Tag `myprojek2igate`, `gitlab-runner verify` |
| `x509: certificate signed by unknown authority` | Rantaian sijil myprogit tidak lengkap | `tls-ca-file` ke intermediate |
| `Permission denied` storage / cache | Fail bukan milik www-data | `chown -R 33:33 projects/myprojek2.0` |
| Upload / dokumen 404 | Override tiada atau GlusterFS belum di-mount semasa Docker mula | `mount -t fuse.glusterfs`, `docker compose up -d nginx php84` |
| Pipeline hijau tetapi kod lama | `.last_deployed_commit` sama | Padam fail itu, jalankan semula |
| 502 selepas php84 dibina semula | nginx pegang IP lama | `docker compose restart nginx` |
| `Access denied for user 'vendor.pd'@'10.20.68.150'` | vendor.pd dihadkan kepada host lain | Pentadbir DB benarkan `10.20.68.150` |
| `SQLSTATE[HY000] [2002] Connection timed out` | Firewall 3306 ke 10.20.69.18 tertutup | Buka port dari igate |
| `composer install` gagal muat turun | Server tiada akses internet | Buka akses ke packagist / proxy |

Ujian tempatan: job `deploy_igate` dijalankan dengan `docker:cli` terhadap webstack laptop
(commit baharu dikemas kini, commit sama dilangkau, `public/document` kekal, HTTP 200).
