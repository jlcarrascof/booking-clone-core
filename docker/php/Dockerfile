# 1. Imagen Base: Usamos la "camioneta" (Debian Bookworm) con PHP 8.3
FROM php:8.3-fpm-bookworm

# 2. Instalar dependencias del sistema (necesarias para compilar extensiones de PHP)
# - git y unzip: para que Composer pueda descargar paquetes
# - libzip-dev, libicu-dev, libpng-dev: librerías base para zip, intl e imágenes
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libzip-dev \
    libicu-dev \
    libpng-dev \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# 3. Instalar extensiones de PHP
# - pdo_mysql: Para conectar a la base de datos (vital para Yii2 y Laravel)
# - intl: Para internacionalización (monedas, fechas, idiomas)
# - zip: Para manejar archivos comprimidos
# - gd: Para manipulación de imágenes
RUN docker-php-ext-install pdo_mysql intl zip gd

# 4. Instalar Composer (El gestor de paquetes)
# Copiamos el ejecutable directamente de la imagen oficial de Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# 5. Configurar el directorio de trabajo
WORKDIR /var/www/html

# Por defecto, el contenedor ejecutará php-fpm
CMD ["php-fpm"]