FROM php:8.3-apache

# Extension PDO MySQL nécessaire à connect.php
RUN docker-php-ext-install pdo_mysql

# Code de l'application
COPY www/ /var/www/html/

# Le dossier uploads doit être accessible en écriture par Apache
RUN chown -R www-data:www-data /var/www/html/uploads \
 && chmod -R 775 /var/www/html/uploads

# Données persistantes : photos envoyées par les utilisateurs
VOLUME ["/var/www/html/uploads"]

EXPOSE 80
