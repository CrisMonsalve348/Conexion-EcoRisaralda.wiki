# Requisitos previos
- PHP 8.2+ (con extensiones: `mbstring`, `xml`, `curl`, `pdo`, `openssl`, `tokenizer`, `json`, `fileinfo`)
- Composer
- MySQL 8.0
- Git


# Clonación del repositorio

| Paso | Comando / Acción | Notas |
|------|------------------|-------|
| 1. Clonar repositorio | ```git clone https://github.com/CrisMonsalve348/Conexion-EcoRisaralda.git && cd Conexion-EcoRisaralda``` | Reemplaza `tu-usuario` |
| 2. Instalar dependencias | ```composer install``` | Descarga librerías necesarias |
| 3. Configurar entorno | ```cp .env.example .env && php artisan key:generate``` | Genera clave única |
| 4. Editar `.env` | ```DB_CONNECTION=mysql<br>DB_HOST=127.0.0.1<br>DB_PORT=3306<br>DB_DATABASE=ecorisaralda<br>DB_USERNAME=root<br>DB_PASSWORD=``` | Ajusta según tu base de datos |
| 5. Crear base de datos y migrar | ```php artisan migrate --seed``` | El seeder crea roles iniciales (`admin`, `turista`, `operador`,) |
| 6. Iniciar servidor | ```php artisan serve``` | Accede a: `http://localhost:8000` |
