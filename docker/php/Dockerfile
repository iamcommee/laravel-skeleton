FROM php:8.3-fpm-alpine

ARG REDIS_VER=6.2.0
ARG XDEBUG_VER=3.4.4
ARG IMAGICK_VER=3.8.0
ARG COMPOSER_VERSION=2.4.3

# |--------------------------------------------------------------------------
# | Composer
# |--------------------------------------------------------------------------
# |
# | Installs Composer to manage PHP dependencies
# |
RUN curl -O https://getcomposer.org/download/${COMPOSER_VERSION}/composer.phar && \
    chmod 755 composer.phar && \
    mv composer.phar /usr/local/bin/composer

# |--------------------------------------------------------------------------
# | Required dependencies for laravel
# |--------------------------------------------------------------------------
# |
# | Installs pkgs from shopware system-requirements
# | https://laravel.com/docs/9.x/deployment#server-requirements
# |
RUN apk add --no-cache \
		libpq \
        libzip-dev \
        zip \
		imagemagick-libs \
		ffmpeg \
		jpegoptim \
		optipng \
		pngquant \
		gifsicle \
		icu \
        zip

RUN apk add --no-cache --virtual .build-deps \
		${PHPIZE_DEPS} \
		postgresql-dev \
		imagemagick-dev \
		libjpeg-turbo-dev \
		libpng-dev \
		freetype-dev \
        linux-headers  \
        icu-dev && \
	docker-php-ext-configure gd --with-freetype --with-jpeg && \
    docker-php-ext-configure intl && \
	docker-php-ext-install \
		bcmath \
        opcache \
		pdo_pgsql \
		exif \
		gd \
        intl \
        zip && \
	pecl install redis-${REDIS_VER} && \
	pecl install xdebug-${XDEBUG_VER} && \
	pecl install imagick-${IMAGICK_VER} && \
	docker-php-ext-enable redis xdebug imagick && \
	apk del .build-deps

# |--------------------------------------------------------------------------
# | Installing some packages from community repository
# |--------------------------------------------------------------------------
# |
# |
# |
RUN apk add --no-cache php83-pecl-imagick

# |--------------------------------------------------------------------------
# | App config
# |--------------------------------------------------------------------------
# |
# |
# |
COPY xdebug.ini /usr/local/etc/php/conf.d
COPY php.ini /usr/local/etc/php/
COPY opcache.ini /usr/local/etc/php/conf.d
COPY www.conf /usr/local/etc/php-fpm.d/

WORKDIR /src