# Restausync Oficial

Sistema completo de gestión para restaurantes con control de asistencia, inventario, pedidos y más.

## 🚀 Características Principales

- **Control de Asistencia**: Registro de entrada/salida de empleados mediante QR
- **Escaneo QR**: Integración con Capacitor ML Kit para escaneo nativo
- **Cámara**: Captura de fotos para diferentes funcionalidades
- **Gestión de Inventario**: Control de productos y existencias con movimientos detallados
- **Sistema de Pedidos**: Gestión completa de pedidos del restaurante con estados
- **Gestión de Mesas**: Control de disponibilidad y reservas de mesas
- **Sistema de Reservas**: Gestión de reservas de clientes
- **Catálogo de Platillos**: Menú digital con categorías y alérgenos
- **Gestión de Clientes**: Base de datos de clientes con favoritos
- **Roles de Usuario**: Admin, Chef, Mesero, Inventario
- **Interfaz Moderna**: Angular con Tailwind CSS y DaisyUI
- **API Documentada**: Documentación completa con Swagger/OpenAPI 3.0

## 🛠️ Tecnologías Utilizadas

### Frontend
- **Angular 19**: Framework principal
- **Capacitor**: Desarrollo de aplicaciones móviles híbridas
- **Tailwind CSS**: Framework de estilos
- **Capacitor ML Kit Barcode Scanning**: Escaneo QR nativo
- **Capacitor Camera**: Captura de fotos
- **QRCode.js**: Generación de códigos QR

### Backend
- **Node.js**: Runtime de JavaScript
- **Express.js**: Framework web
- **TypeScript**: Tipado estático
- **TypeORM**: ORM para bases de datos
- **MySQL**: Base de datos relacional
- **JWT**: Autenticación basada en tokens
- **Bcrypt**: Encriptación de contraseñas
- **Swagger/OpenAPI 3.0**: Documentación de API
- **Class Validator**: Validación de datos
- **Multer**: Manejo de archivos
- **CORS**: Configuración de origen cruzado
- **Helmet**: Seguridad de headers HTTP
- **Morgan**: Logging de requests

## 📦 Instalación Detallada

### Requisitos Previos

Antes de comenzar, asegúrate de tener instalados los siguientes componentes:

#### 🔧 **Node.js y npm**
- **Versión requerida**: Node.js 18.0.0 o superior
- **Descarga**: [nodejs.org](https://nodejs.org/)
- **Verificación**:
  ```bash
  node --version  # Debe mostrar v18.0.0 o superior
  npm --version   # Debe mostrar 9.0.0 o superior
  ```

#### 🗄️ **MySQL Server**
- **Versión recomendada**: MySQL 8.0 o superior
- **Descargas**:
  - Windows: [MySQL Installer](https://dev.mysql.com/downloads/installer/)
  - Linux: `sudo apt install mysql-server`
  - macOS: `brew install mysql`
- **Verificación**:
  ```bash
  mysql --version  # Debe mostrar versión 8.0+
  ```

#### 📱 **Desarrollo Móvil (Opcional)**
- **Android Studio**: Para desarrollo Android
- **Xcode**: Para desarrollo iOS (solo macOS)

### 🚀 Instalación Paso a Paso

#### Paso 1: Crear Repositorio en GitHub

1. **Ve a GitHub.com** y crea una cuenta si no tienes una
2. **Haz clic en "New repository"**
3. **Configura el repositorio**:
   - **Nombre**: `restausync-oficial`
   - **Descripción**: `Sistema completo de gestión para restaurantes con control de asistencia, inventario, pedidos y más.`
   - **Visibilidad**: Público o privado según prefieras
   - **NO marques** "Add a README file" ni ".gitignore"
4. **Haz clic en "Create repository"**

#### Paso 2: Preparar y Subir el Código

```bash
# Clona el repositorio vacío (reemplaza TU_USUARIO)
git clone https://github.com/TU_USUARIO/restausync-oficial.git
cd restausync-oficial

# Copia todos los archivos del proyecto aquí
# (desde el directorio donde tienes el código actual)
cp -r /ruta/a/tu/proyecto/* .

# Agregar archivos al Git
git add .

# Hacer commit inicial
git commit -m "Initial commit: Restausync - Sistema completo de gestión para restaurantes"

# Subir al repositorio
git push -u origin main
```

#### Paso 3: Verificar en GitHub
1. Ve a tu repositorio en GitHub
2. Verifica que todos los archivos se hayan subido correctamente
3. El README.md debería mostrarse automáticamente

#### Paso 2: Instalar Dependencias

##### Opción A: Instalación Automática (Recomendado)
```bash
# En Windows
setup.bat

# En Linux/Mac
chmod +x setup.sh
./setup.sh
```

##### Opción B: Instalación Manual
```bash
# Instalar dependencias del proyecto raíz
npm install

# Instalar dependencias del backend
cd backend
npm install
cd ..

# Instalar dependencias del frontend
cd frontend
npm install
cd ..
```

#### Paso 3: Configurar la Base de Datos

##### Crear Base de Datos MySQL
```sql
-- Conecta a MySQL como root
mysql -u root -p

-- Crear base de datos
CREATE DATABASE restausync CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Crear usuario (opcional, puedes usar root)
CREATE USER 'restausync_user'@'localhost' IDENTIFIED BY 'tu_password_seguro';
GRANT ALL PRIVILEGES ON restausync.* TO 'restausync_user'@'localhost';
FLUSH PRIVILEGES;

-- Salir
EXIT;
```

##### Verificar Conexión
```bash
# Probar conexión
mysql -u restausync_user -p -e "SHOW DATABASES;"
```

#### Paso 4: Configurar Variables de Entorno

##### Copiar Archivo de Ejemplo
```bash
# Desde la raíz del proyecto
cp .env.example backend/.env
```

##### Editar Variables de Entorno
Abre `backend/.env` y configura:

```env
# Base de Datos
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=restausync_user
DB_PASSWORD=tu_password_seguro
DB_DATABASE=restausync

# JWT Secret (genera uno seguro)
JWT_SECRET=tu_jwt_secret_muy_seguro_aqui_min_32_caracteres

# Puerto del Servidor
PORT=4003

# Entorno
NODE_ENV=development
```

**Importante**: Nunca uses contraseñas débiles en producción.

#### Paso 5: Construir el Proyecto
```bash
# Construir backend
cd backend
npm run build
cd ..

# Construir frontend
cd frontend
npm run build
cd ..
```

#### Paso 6: Verificar Instalación
```bash
# Verificar que todo esté correcto
npm run install:all --dry-run
```

### 🔧 Configuración Avanzada

#### Configuración de Desarrollo
Para desarrollo local con hot-reload:

```bash
# Archivo backend/.env para desarrollo
NODE_ENV=development
LOG_LEVEL=debug
CORS_ORIGIN=http://localhost:4200
```

#### Configuración de Producción
```bash
# Archivo backend/.env para producción
NODE_ENV=production
LOG_LEVEL=warn
CORS_ORIGIN=https://tu-dominio.com
```

#### Configuración de Base de Datos Avanzada
```env
# Pool de conexiones
DB_POOL_SIZE=10
DB_POOL_MAX_IDLE_TIME=30000
DB_POOL_MAX_LIFETIME=600000

# SSL (para producción)
DB_SSL=true
DB_SSL_CA=path/to/ca.pem
DB_SSL_CERT=path/to/client-cert.pem
DB_SSL_KEY=path/to/client-key.pem
```

### 🐛 Solución de Problemas de Instalación

#### Error: "Node.js version not supported"
```bash
# Actualizar Node.js usando nvm
nvm install 18
nvm use 18
```

#### Error: "Cannot connect to MySQL"
```bash
# Verificar que MySQL esté corriendo
# Windows
net start mysql

# Linux
sudo systemctl start mysql

# Verificar puerto
netstat -an | find "3306"
```

#### Error: "Port already in use"
```bash
# Cambiar puerto en backend/.env
PORT=4004

# O matar proceso usando el puerto
# Windows
netstat -ano | findstr :4003
taskkill /PID <PID> /F

# Linux/Mac
lsof -ti:4003 | xargs kill -9
```

#### Error: "npm install fails"
```bash
# Limpiar cache de npm
npm cache clean --force

# Reinstalar node_modules
rm -rf node_modules package-lock.json
npm install
```

#### Error: "Build fails"
```bash
# Limpiar builds anteriores
cd backend && rm -rf dist && cd ..
cd frontend && rm -rf dist && cd ..

# Reconstruir
npm run build
```

## 🚀 Ejecución del Proyecto

### Inicio Rápido (Recomendado)

#### Opción A: Scripts Automáticos
```bash
# En Windows
start.bat

# En Linux/Mac
chmod +x start.sh
./start.sh
```

#### Opción B: Inicio Manual Paso a Paso

##### Paso 1: Iniciar Backend
```bash
# Terminal 1 - Backend
cd backend
npm run dev
```
El backend estará disponible en: `http://localhost:4003`

##### Paso 2: Iniciar Frontend
```bash
# Terminal 2 - Frontend
cd frontend
npm start
```
El frontend estará disponible en: `http://localhost:4200`

##### Paso 3: Verificar Funcionamiento
1. Abre tu navegador en `http://localhost:4200`
2. La aplicación debería cargar correctamente
3. Verifica la API en `http://localhost:4003/api-docs`

### 🎯 Primer Uso del Sistema

#### Configurar Datos Iniciales
```bash
# Ejecutar seeders para datos de prueba
curl -X POST http://localhost:4003/api/v1/seed/rolesusers
```

#### Credenciales de Prueba
- **Admin**: admin@restausync.com / admin123
- **Mesero**: waiter@restausync.com / waiter123
- **Usuario**: user@restausync.com / user123

### 🏭 Despliegue en Producción

#### Preparación
```bash
# Construir para producción
npm run build

# Configurar variables de entorno de producción
cp backend/.env.example backend/.env.production
# Editar backend/.env.production con valores de producción
```

#### Inicio en Producción
```bash
# Iniciar backend en producción
cd backend
npm run start

# El frontend se sirve desde backend/dist/public
```

#### Usando PM2 (Recomendado para Producción)
```bash
# Instalar PM2 globalmente
npm install -g pm2

# Iniciar con PM2
cd backend
pm2 start dist/server.js --name "restausync-backend"

# Ver logs
pm2 logs restausync-backend

# Reiniciar automáticamente
pm2 startup
pm2 save
```

### 📱 Desarrollo Móvil

#### Configuración Inicial
```bash
cd frontend

# Instalar Capacitor CLI si no lo tienes
npm install -g @capacitor/cli

# Agregar plataformas
npx cap add android
npx cap add ios
```

#### Desarrollo Android
```bash
# Sincronizar cambios
npx cap sync android

# Abrir en Android Studio
npx cap open android

# Ejecutar en dispositivo/emulador
npx cap run android
```

#### Desarrollo iOS (solo macOS)
```bash
# Sincronizar cambios
npx cap sync ios

# Abrir en Xcode
npx cap open ios

# Ejecutar en simulador
npx cap run ios
```

### 🌐 Despliegue Web

#### Configuración del Servidor
```bash
# Configurar nginx (ejemplo)
server {
    listen 80;
    server_name tu-dominio.com;

    location / {
        proxy_pass http://localhost:4003;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api {
        proxy_pass http://localhost:4003/api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

#### Variables de Entorno para Producción
```env
NODE_ENV=production
CORS_ORIGIN=https://tu-dominio.com
DB_HOST=tu-servidor-db
DB_USERNAME=usuario_produccion
DB_PASSWORD=password_seguro
JWT_SECRET=secret_muy_seguro_para_produccion
```

## 📱 Desarrollo Móvil

### Android

1. **Agregar plataforma Android**
   ```bash
   cd frontend
   npx cap add android
   ```

2. **Sincronizar cambios**
   ```bash
   npx cap sync android
   ```

3. **Abrir en Android Studio**
   ```bash
   npx cap open android
   ```

### iOS

1. **Agregar plataforma iOS**
   ```bash
   cd frontend
   npx cap add ios
   ```

2. **Sincronizar cambios**
   ```bash
   npx cap sync ios
   ```

3. **Abrir en Xcode**
   ```bash
   npx cap open ios
   ```

## 🏗️ Arquitectura del Proyecto

### Estructura General
```
restausync/
├── backend/                 # API REST (Node.js + TypeScript)
│   ├── src/
│   │   ├── modules/         # Módulos por funcionalidad
│   │   │   ├── auth/        # Autenticación y usuarios
│   │   │   ├── categorias/  # Categorías de menú
│   │   │   ├── ingredientes/# Gestión de ingredientes
│   │   │   ├── menu/        # Platillos y recetas
│   │   │   ├── mesas/       # Gestión de mesas
│   │   │   ├── clientes/    # Gestión de clientes
│   │   │   ├── pedidos/     # Sistema de pedidos
│   │   │   ├── inventario/  # Control de inventario
│   │   │   ├── asistencia/  # Control de asistencia
│   │   │   └── seeder/      # Datos de prueba
│   │   ├── core/            # Configuración central
│   │   ├── utils/           # Utilidades comunes
│   │   └── docs/            # Documentación Swagger
│   └── uploads/             # Archivos subidos
├── frontend/                # Aplicación web (Angular)
│   ├── src/
│   │   ├── app/
│   │   │   ├── auth/        # Módulos de autenticación
│   │   │   ├── admin/       # Panel administrativo
│   │   │   ├── private/     # Área privada de usuario
│   │   │   ├── front/       # Área pública
│   │   │   └── shared/      # Componentes compartidos
│   └── android/ios/         # Proyectos móviles (Capacitor)
└── docs/                    # Documentación adicional
```

### Patrón Arquitectónico
- **Backend**: Arquitectura modular con separación de responsabilidades
  - Controllers: Manejo de requests/responses
  - Services: Lógica de negocio
  - Repositories: Acceso a datos
  - Entities: Modelos de datos
  - DTOs: Validación de datos
  - Middlewares: Autenticación y autorización

- **Frontend**: Arquitectura basada en componentes
  - Feature modules por funcionalidad
  - Guards para protección de rutas
  - Interceptors para manejo de requests
  - Servicios para comunicación con API

## 🔧 Configuración

Crea un archivo `.env` en la carpeta `backend` con:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=tu_usuario
DB_PASSWORD=tu_contraseña
DB_DATABASE=restausync

JWT_SECRET=tu_jwt_secret

PORT=3000
```

### Base de Datos

1. **Crear la base de datos**
   ```sql
   CREATE DATABASE restausync;
   ```

2. **Ejecutar seeders** (desde el backend)
   ```bash
   # Los seeders se ejecutan automáticamente al iniciar la aplicación
   # O puedes crear un endpoint para ejecutarlos manualmente
   ```

## 📋 Scripts Disponibles

### Raíz del proyecto
- `npm run install:all` - Instala dependencias de frontend y backend
- `npm run dev` - Inicia el frontend en modo desarrollo
- `npm run build` - Construye frontend y backend
- `npm run start` - Inicia el backend en producción

### Frontend
- `npm run dev` - Inicia servidor de desarrollo
- `npm run build` - Construye la aplicación
- `npm run test` - Ejecuta tests
- `npm run lint` - Ejecuta linter
- `npm run format` - Formatea el código

### Backend
- `npm run dev` - Inicia servidor en modo desarrollo con recarga automática
- `npm run build` - Compila TypeScript
- `npm run start` - Inicia servidor en producción

## 🔐 Funcionalidades de Seguridad

- Autenticación JWT
- Encriptación de contraseñas con bcrypt
- Validación de datos con class-validator
- Sanitización de entradas
- CORS configurado
- Helmet para headers de seguridad

## 📋 Documentación de API

La API está completamente documentada usando **Swagger/OpenAPI 3.0**.

### Acceder a la Documentación
- **URL**: `http://localhost:4003/api-docs`
- **Formato**: Interfaz interactiva de Swagger UI
- **Especificación**: Archivo `backend/docs/openapi.yaml`

### Endpoints Principales

#### 🔐 Autenticación
- `POST /api/v1/auth/login` - Iniciar sesión
- `POST /api/v1/auth/logout` - Cerrar sesión
- `GET /api/v1/auth/me` - Perfil de usuario

#### 👥 Usuarios
- `GET /api/v1/usuarios` - Listar usuarios
- `POST /api/v1/usuarios` - Crear usuario
- `GET /api/v1/usuarios/{id}` - Obtener usuario
- `PUT /api/v1/usuarios/{id}` - Actualizar usuario
- `DELETE /api/v1/usuarios/{id}` - Eliminar usuario

#### 📂 Categorías
- `GET /api/v1/categorias` - Listar categorías
- `POST /api/v1/categorias` - Crear categoría
- `PUT /api/v1/categorias/{id}` - Actualizar categoría
- `DELETE /api/v1/categorias/{id}` - Eliminar categoría

#### 🥕 Ingredientes
- `GET /api/v1/ingredientes` - Listar ingredientes
- `POST /api/v1/ingredientes` - Crear ingrediente
- `GET /api/v1/ingredientes/{id}` - Obtener ingrediente
- `PUT /api/v1/ingredientes/{id}` - Actualizar ingrediente
- `DELETE /api/v1/ingredientes/{id}` - Eliminar ingrediente

#### 🍽️ Platillos
- `GET /api/v1/platillos` - Listar platillos
- `POST /api/v1/platillos` - Crear platillo
- `GET /api/v1/platillos/{id}` - Obtener platillo
- `PUT /api/v1/platillos/{id}` - Actualizar platillo
- `DELETE /api/v1/platillos/{id}` - Eliminar platillo

#### 🪑 Mesas
- `GET /api/v1/mesas` - Listar mesas
- `POST /api/v1/mesas` - Crear mesa
- `PUT /api/v1/mesas/{id}` - Actualizar mesa
- `PATCH /api/v1/mesas/{id}/estado` - Cambiar estado

#### 👥 Clientes
- `GET /api/v1/clientes` - Listar clientes
- `POST /api/v1/clientes` - Crear cliente
- `GET /api/v1/clientes/{id}` - Obtener cliente
- `PUT /api/v1/clientes/{id}` - Actualizar cliente
- `DELETE /api/v1/clientes/{id}` - Eliminar cliente

#### 🧾 Pedidos
- `GET /api/v1/pedidos` - Listar pedidos
- `POST /api/v1/pedidos` - Crear pedido
- `GET /api/v1/pedidos/{id}` - Obtener pedido
- `PATCH /api/v1/pedidos/{id}/estado` - Cambiar estado
- `DELETE /api/v1/pedidos/{id}` - Cancelar pedido

#### 📦 Inventario
- `GET /api/v1/inventario` - Ver movimientos
- `POST /api/v1/inventario/entrada` - Registrar entrada
- `POST /api/v1/inventario/salida` - Registrar salida
- `POST /api/v1/inventario/ajuste` - Registrar ajuste

#### 📊 Asistencia
- `GET /api/v1/asistencia` - Ver registros
- `POST /api/v1/asistencia` - Crear registro
- `PUT /api/v1/asistencia/{id}` - Actualizar registro
- `DELETE /api/v1/asistencia/{id}` - Eliminar registro

## 🐛 Solución de Problemas

### Problemas Comunes

1. **Error de dependencias**: Ejecuta `npm run install:all` para reinstalar todas las dependencias

2. **Error de base de datos**: Verifica que MySQL esté corriendo y las credenciales sean correctas

3. **Error de permisos de cámara**: En aplicaciones móviles, asegúrate de que los permisos estén configurados en el manifiesto

4. **Error de QR**: Verifica que el formato del QR sea `user-id:{numero}`

## 📄 Licencia

Este proyecto está bajo la Licencia ISC.

## 👥 Contribuidores

- JEBC-DeV - Desarrollador principal

## 📞 Soporte

Para soporte técnico, por favor contacta al equipo de desarrollo.