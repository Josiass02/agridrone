# AgriDrone Panama — Sistema de IA para Deteccion de Plagas

Sistema de inteligencia artificial apoyado en drones para la deteccion temprana y control de plagas en campos de cultivos de Panama (2026).

## Estructura del Proyecto

```
agridrone/
├── frontend/           <- Interfaz web (HTML + CSS + JS)
│   ├── index.html      <- Login
│   ├── dashboard.html
│   ├── drones.html
│   ├── campos.html
│   ├── vuelos.html
│   ├── detecciones.html
│   ├── tratamientos.html
│   ├── alertas.html
│   ├── reportes.html
│   ├── seguridad.html
│   ├── agribot.html
│   ├── config.js       <- URL del backend (EDITAR aqui)
│   ├── css/styles.css
│   └── js/
│       ├── api.js      <- Cliente HTTP con JWT + retry
│       └── app.js      <- Utilidades compartidas
│
├── backend/            <- API REST Node.js/Express + Sequelize
│   ├── server.js       <- Punto de entrada
│   ├── app.js          <- Configuracion Express
│   ├── .env            <- Variables de entorno (EDITAR)
│   ├── .env.example    <- Plantilla
│   └── src/
│       ├── config/     <- BD, Cloudinary, Socket.io, Swagger
│       ├── controllers/
│       ├── middlewares/
│       ├── models/     <- Modelos Sequelize (MySQL)
│       ├── routes/
│       ├── seeders/
│       ├── services/
│       └── utils/
│
└── database/
    ├── init.sql        <- Esquema de BD
    └── database.sql    <- Datos de ejemplo
```

## Configuracion Rapida

### 1. Base de Datos (MySQL)

```sql
CREATE DATABASE agridrone_panama CHARACTER SET utf8mb4;
-- Importar esquema:
SOURCE database/init.sql;
```

### 2. Backend

```bash
cd backend
npm install

# Configurar variables de entorno
cp .env.example .env
# Editar .env con tu password de MySQL y API keys

# Desarrollo (recarga automatica)
npm run dev

# Produccion
npm start
```

Backend disponible en http://localhost:5000
- API: http://localhost:5000/api
- Docs: http://localhost:5000/api/docs
- Health: http://localhost:5000/health

### 3. Frontend

Abrir frontend/index.html directamente en el navegador, o servir con un servidor HTTP simple:

```bash
# Con Python
cd frontend && python3 -m http.server 3000

# Con Node.js
cd frontend && npx serve .
```

La URL del backend se configura en frontend/config.js (por defecto: http://localhost:5000/api).

## Variables de Entorno (backend/.env)

Requeridas para arrancar:
- DB_HOST, DB_USER, DB_PASSWORD, DB_NAME — conexion MySQL
- JWT_SECRET — clave secreta minimo 32 caracteres

Opcionales (servicios de IA y cloud):
- GEMINI_API_KEY — Google Gemini para analisis de imagenes
- GROQ_API_KEY — chatbot AgriBot fallback
- CLOUDINARY_* — almacenamiento de imagenes en la nube
- EMAIL_* — notificaciones por correo
- OPENWEATHER_API_KEY — datos climaticos

## Solucion de Problemas

La BD no conecta: Verificar que MySQL esta corriendo y que las credenciales en backend/.env son correctas. Con XAMPP la contrasena por defecto suele estar vacia (DB_PASSWORD=).

El frontend no carga datos: Verificar que el backend esta corriendo en http://localhost:5000/health y que frontend/config.js apunta a la URL correcta.

Error de CORS: En backend/.env ajustar FRONTEND_URL a la URL del frontend, o usar * para desarrollo.

## Docker

```bash
docker-compose up -d
```
