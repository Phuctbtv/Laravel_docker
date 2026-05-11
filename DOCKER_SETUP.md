# Laravel 8 Docker Setup

Setup hoàn chỉnh cho Laravel 8 với Docker, gồm:
- **Laravel 8**
- **PHP 7.4** (FPM)
- **MySQL 8.0**
- **Nginx**

## Yêu cầu

- Docker
- Docker Compose

## Cách chạy

### 1. Build và khởi động containers

```bash
docker-compose up --build
```

### 2. Lần đầu chạy (nếu chưa cài dependencies)

```bash
# Truy cập vào container app
docker-compose exec app bash

# Cài composer dependencies
composer install

# Tạo .env file (nếu chưa có)
cp .env.example .env

# Generate APP_KEY
php artisan key:generate

# Chạy migrations
php artisan migrate

# Thoát khỏi container
exit
```

### 3. Truy cập ứng dụng

- **Web**: http://localhost:8000
- **MySQL**: localhost:3307 (user: `user`, password: `root`)

## Lệnh hữu ích

```bash
# Xem logs
docker-compose logs -f app

# Truy cập PHP container
docker-compose exec app bash

# Chạy lệnh artisan
docker-compose exec app php artisan <command>

# Dừng containers
docker-compose down

# Xóa containers và volumes
docker-compose down -v
```

## Cấu hình Database

- **Host**: `db` (hoặc `localhost` từ máy host)
- **Port**: `3307`
- **Database**: `laravel_db`
- **Username**: `user`
- **Password**: `root`

## Troubleshooting

### Permission denied khi chạy artisan
```bash
docker-compose exec app chown -R www-data:www-data /var/www
```

### MySQL không connect
Chắc chắn rằng `.env` file có cấu hình database đúng:
```
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=user
DB_PASSWORD=root
```

### Clear cache
```bash
docker-compose exec app php artisan cache:clear
docker-compose exec app php artisan config:clear
```
