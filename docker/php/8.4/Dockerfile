FROM php:8.4-fpm

# Pakej sistem
RUN apt-get update && apt-get install -y \
      --no-install-recommends \
      git unzip libzip-dev libicu-dev \
      libonig-dev libxml2-dev libpng-dev \
      libjpeg62-turbo-dev libfreetype6-dev \
      gnupg libgpgme-dev \
    && rm -rf /var/lib/apt/lists/*

# Extension PHP (ikut keperluan MyProjek2)
RUN docker-php-ext-configure gd \
      --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) \
      pdo_mysql mysqli mbstring bcmath \
      zip intl gd exif pcntl opcache

# Extension PECL: phpredis + gnupg
RUN pecl install redis-6.3.0 gnupg-1.5.4 \
    && docker-php-ext-enable redis gnupg

# Driver SQL Server: ODBC 18 + sqlsrv/pdo_sqlsrv
RUN curl -fsSL -o /tmp/ms.deb \
      https://packages.microsoft.com/config/debian/13/packages-microsoft-prod.deb \
    && dpkg -i /tmp/ms.deb && rm /tmp/ms.deb \
    && apt-get update \
    && ACCEPT_EULA=Y apt-get install -y msodbcsql18 unixodbc-dev \
    && pecl install sqlsrv-5.13.3 pdo_sqlsrv-5.13.3 \
    && docker-php-ext-enable sqlsrv pdo_sqlsrv \
    && rm -rf /var/lib/apt/lists/* /tmp/pear

# Composer
COPY --from=composer:2 /usr/bin/composer \
     /usr/bin/composer
ENV HOME=/tmp

# Tetapan PHP (memori, saiz upload)
COPY php.ini /usr/local/etc/php/conf.d/zz-webstack.ini

WORKDIR /var/www/projects
USER www-data
