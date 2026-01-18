# 🚀 Sistema de Gestión de Proyectos CMMI - Full Stack

Sistema web empresarial completo para la gestión integral de proyectos bajo el modelo CMMI.

## 📦 Estructura del Proyecto

```
gestion-proyectos-cmmi-fullstack/
├── backend/          # Spring Boot API (Java 17)
│   ├── src/
│   ├── pom.xml
│   └── railway.toml
├── frontend/         # Angular 20 Application
│   ├── src/
│   ├── package.json
│   └── nixpacks.toml
├── railway.json      # Configuración Railway
└── README.md
```

## 🛠 Tecnologías

### Backend
- **Spring Boot 2.7.18**
- **Java 17**
- **H2 Database**
- **Spring Data JPA**
- **Maven**

### Frontend
- **Angular 20**
- **TypeScript 5.6**
- **PrimeNG 18**
- **RxJS 7.8**

## 🚀 Deployment en Railway

Este proyecto está configurado para deployarse en Railway.app con 2 servicios:

1. **Backend Service** - API REST en `/backend`
2. **Frontend Service** - Aplicación Angular en `/frontend`

### Pasos para Deploy:

1. **Crear cuenta en Railway:** https://railway.app
2. **Conectar repositorio de GitHub**
3. **Crear nuevo proyecto:**
   - Click "New Project"
   - Selecciona "Deploy from GitHub repo"
   - Selecciona este repositorio

4. **Configurar Backend Service:**
   - Root Directory: `backend`
   - Variables de entorno:
     ```
     PORT=8080
     FRONTEND_URL=https://tu-frontend.railway.app
     ```

5. **Configurar Frontend Service:**
   - Click "+ New Service" en el mismo proyecto
   - Root Directory: `frontend`
   - Variables de entorno:
     ```
     PORT=3000
     ```

6. **Actualizar URL del Backend en Frontend:**
   - Edita `frontend/src/environments/environment.prod.ts`
   - Actualiza `apiUrl` con la URL de tu backend en Railway
   - Commit y push los cambios

### Variables de Entorno

#### Backend
```
PORT=8080
FRONTEND_URL=https://tu-frontend.railway.app
```

#### Frontend
```
PORT=3000
```

## 💻 Desarrollo Local

### Backend
```bash
cd backend
mvn spring-boot:run
# Corre en: http://localhost:8080
# H2 Console: http://localhost:8080/h2-console
```

### Frontend
```bash
cd frontend
npm install
npm start
# Corre en: http://localhost:4200
```

## ✨ Características

- 🔐 Sistema de autenticación
- 📊 Dashboard con estadísticas
- ⚠️ Matriz de riesgos y oportunidades
- 📋 Gestión de proyectos (CRUD completo)
- 👥 Gestión de usuarios
- 📄 Exportación a PDF y Excel
- 📈 Gráficos y visualizaciones
- 🎨 Interfaz responsiva con PrimeNG

## 📚 Documentación

- [Guía de Deployment Railway](frontend/GUIA_RAILWAY_DEPLOYMENT.md)
- [Documentación Frontend](frontend/README.md)
- [Como Iniciar Frontend](frontend/COMO_INICIAR_FRONTEND.md)

## 🔧 Scripts Útiles

### Backend
```bash
# Compilar
mvn clean package

# Ejecutar tests
mvn test

# Ejecutar
mvn spring-boot:run
```

### Frontend
```bash
# Instalar dependencias
npm install

# Desarrollo
npm start

# Build producción
npm run build

# Servir build local
npm run serve:prod
```

## 🌐 URLs de Producción

Una vez deployado en Railway:
- **Frontend:** `https://tu-frontend.railway.app`
- **Backend:** `https://tu-backend.railway.app`
- **API Docs:** `https://tu-backend.railway.app/swagger-ui.html`
- **H2 Console:** `https://tu-backend.railway.app/h2-console`

## 💰 Costos

Railway ofrece:
- **$5 USD de crédito gratis/mes**
- Suficiente para proyectos pequeños/medianos
- ~500 horas de servidor

## 👥 Autor

Sistema desarrollado para la gestión de proyectos empresariales bajo el modelo CMMI.

## 📄 Licencia

MIT License
