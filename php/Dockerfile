FROM php:8.3-apache

RUN docker-php-ext-install pdo_mysql

COPY www/ /var/www/html/

RUN chown -R www-data:www-data /var/www/html/uploads \
 && chmod -R 775 /var/www/html/uploads

# Données persistantes : photos envoyées par les utilisateurs
VOLUME ["/var/www/html/uploads"]

EXPOSE 80
