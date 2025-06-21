FROM php:8.2-fpm-alpine
LABEL maintainer="cesar@razektheone.com"
ENV TZ=America/Mexico_City
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone
ENV APP_PATH="/var/www/app"
ENV PATH="${PATH}:${APP_PATH}/src/lib/php/vendor/bin"
# Install gd, iconv, mbstring, mysql, soap, sockets, zip, and zlib extensions
# see example at https://hub.docker.com/_/php/
RUN apk add --no-cache --update \
		$PHPIZE_DEPS \
		linux-headers \
		nano \
		freetype-dev \
		libjpeg-turbo-dev \
		libpng-dev \
		libxml2-dev \
		libzip-dev \
		openssh-client \
		imagemagick \
		imagemagick-libs \
		imagemagick-dev \
	&& docker-php-ext-install calendar soap sockets exif bcmath pdo_mysql pcntl \
	&& docker-php-ext-configure gd --with-jpeg --with-freetype \
	&& docker-php-ext-install gd \
	&& docker-php-ext-install zip

RUN printf "\n" | pecl install \
		imagick && \
		docker-php-ext-enable --ini-name 20-imagick.ini imagick

RUN printf "\n" | pecl install \
		pcov && \
		docker-php-ext-enable pcov

#RUN printf "\n" | pecl install xdebug-3.2.2 \
#    && docker-php-ext-enable xdebug

RUN php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" \
	&& php composer-setup.php \
	&& php -r "unlink('composer-setup.php');" \
	&& mv composer.phar /usr/bin/composer

COPY .docker/php/php.ini /usr/local/etc/php/php.ini
#COPY .docker/php/xdebug.ini /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini
#COPY .docker/php/error_reporting.ini /usr/local/etc/php/conf.d/error_reporting.ini
RUN mkdir -p ${APP_PATH}
RUN export PATH
WORKDIR ${APP_PATH}
CMD ["/bin/sh", "-c", "crond && php-fpm"]