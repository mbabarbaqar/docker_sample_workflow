FROM ubuntu:"20.04"

ENV OS_LOCALE="en_US.UTF-8"
ENV DEBIAN_FRONTEND=noninteractive

#update os and install packages
RUN apt-get update; \
    apt-get upgrade; \
    apt-get dist-upgrade; \
    apt-get install -y \
    apt-utils \
    software-properties-common;

RUN add-apt-repository ppa:ondrej/php;

RUN apt-get update; \
    apt-get upgrade; \
    apt-get dist-upgrade; \
    apt-get install -y \
    language-pack-en-base \
    git \
    vim \
    sudo \
    zip \
    unzip \
    python3-openstackclient \
    apache2 \
    php8.1 \
    php8.1-curl \
    php8.1-mbstring \
    php8.1-xml \
    php8.1-zip \
    php8.1-mysql \
    php8.1-intl \
    php8.1-dev \
    php8.1-xdebug \
    dos2unix nodejs npm;

RUN apt-get install -y php8.1-redis;

# Add PHP config file to conf.d
RUN { \
        echo 'short_open_tag = Off'; \
        echo 'expose_php = Off'; \
        echo 'error_reporting = E_ALL & ~E_STRICT'; \
        echo 'display_errors = On'; \
        echo 'fastcgi_buffering = Off'; \
        echo 'error_log = /usr/local/log/php/php_errors.log'; \
        echo 'upload_tmp_dir = /tmp/'; \
        echo 'allow_url_fopen = on'; \
    } > /etc/php/8.1/cli/conf.d/php-config.ini


#changing uid on www-data to allow to write back to macos,
#if this fails uncomment above and run symlinkingscript in
#entrypoint script

RUN usermod -u 1000 www-data

# Enable Apache modules
RUN a2enmod ssl
RUN a2enmod rewrite

# Configure Apache SSL
RUN mkdir /etc/apache2/ssl
# Generate a self-signed SSL certificate and key
RUN openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/selfsigned.key -out /etc/apache2/ssl/selfsigned.crt -subj "/C=US/ST=State/L=City/O=Organization/CN=localhost"

# Expose ports
EXPOSE 80 443

# Copy Apache configuration
RUN a2ensite default-ssl

# Start Apache
COPY ["./scripts/docker-php-entrypoint", "/usr/local/bin/"]
COPY ["./scripts/apache2-foreground", "/usr/local/bin/"]

ENTRYPOINT ["docker-php-entrypoint", "apache2-foreground"]