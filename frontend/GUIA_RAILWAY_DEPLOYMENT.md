# 🚀 Guía Completa: Deploy en Railway.app

## 📋 Requisitos Previos
- ✅ Cuenta de GitHub (para conectar repositorios)
- ✅ Backend en: `/Downloads/GESTION-PROYECTOS-CMMI-BACKEND`
- ✅ Frontend en: `/Downloads/gestion-proyectos-cmmi-Frontend-main`

---

## 🎯 ESTRATEGIA DE DEPLOYMENT

Railway permite 2 enfoques:

### **Opción A: Monorepo (1 repositorio)** ⭐ RECOMENDADO
- Frontend + Backend en el mismo repositorio
- 1 solo deploy con 2 servicios
- Más fácil de mantener

### **Opción B: Repositorios Separados**
- Backend en un repositorio
- Frontend en otro repositorio
- 2 deploys independientes

---

## 🏗️ OPCIÓN A: MONOREPO (Recomendado)

### **PASO 1: Crear un nuevo repositorio combinado**

```bash
# 1. Crear carpeta del monorepo
cd /Users/jorgeynoelcurioso/Downloads
mkdir gestion-proyectos-cmmi-fullstack
cd gestion-proyectos-cmmi-fullstack

# 2. Inicializar Git
git init

# 3. Copiar Backend
cp -r ../GESTION-PROYECTOS-CMMI-BACKEND/. ./backend/

# 4. Copiar Frontend
cp -r ../gestion-proyectos-cmmi-Frontend-main/. ./frontend/

# 5. Crear estructura
# Tu estructura final será:
# gestion-proyectos-cmmi-fullstack/
# ├── backend/          (Spring Boot)
# │   ├── src/
# │   ├── pom.xml
# │   └── ...
# └── frontend/         (Angular)
#     ├── src/
#     ├── package.json
#     └── ...
```

### **PASO 2: Crear archivo de configuración Railway**

Crea `railway.json` en la raíz:

```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "NIXPACKS"
  },
  "deploy": {
    "numReplicas": 1,
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 10
  }
}
```

### **PASO 3: Configurar el Backend para Railway**

Crea `backend/railway.toml`:

```toml
[build]
builder = "nixpacks"
buildCommand = "mvn clean package -DskipTests"

[deploy]
startCommand = "java -Dserver.port=$PORT -jar target/*.jar"
healthcheckPath = "/actuator/health"
healthcheckTimeout = 300
```

Edita `backend/src/main/resources/application.properties`:

```properties
# Puerto dinámico para Railway
server.port=${PORT:8080}

# Base de datos H2 (desarrollo)
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

# JPA
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true

# H2 Console
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

# CORS - Permitir el frontend de Railway
spring.web.cors.allowed-origins=${FRONTEND_URL:http://localhost:4200}
spring.web.cors.allowed-methods=GET,POST,PUT,DELETE,OPTIONS
spring.web.cors.allowed-headers=*
spring.web.cors.allow-credentials=true
```

### **PASO 4: Configurar el Frontend para Railway**

Crea `frontend/railway.toml`:

```toml
[build]
builder = "nixpacks"
buildCommand = "npm install && npm run build"

[deploy]
startCommand = "npm install -g http-server && http-server dist/sakai-ng -p $PORT"
```

Actualiza `frontend/src/environments/environment.prod.ts`:

```typescript
export const environment = {
  production: true,
  apiUrl: 'https://tu-backend.railway.app/api'  // Lo actualizarás después
};
```

Actualiza `frontend/package.json` - añade este script:

```json
{
  "scripts": {
    "start": "ng serve --proxy-config proxy.conf.json",
    "build": "ng build --configuration production",
    "build:railway": "ng build --configuration production --base-href=/",
    "serve:prod": "http-server dist/sakai-ng -p 8080"
  }
}
```

### **PASO 5: Crear .gitignore en la raíz**

```gitignore
# Backend
backend/target/
backend/.mvn/
backend/mvnw
backend/mvnw.cmd

# Frontend
frontend/node_modules/
frontend/dist/
frontend/.angular/
frontend/npm-debug.log

# General
.DS_Store
*.log
```

### **PASO 6: Subir a GitHub**

```bash
cd /Users/jorgeynoelcurioso/Downloads/gestion-proyectos-cmmi-fullstack

# Commit inicial
git add .
git commit -m "Initial commit: Full-stack CMMI Project"

# Crear repositorio en GitHub (ve a github.com)
# Luego conecta:
git remote add origin https://github.com/TU_USUARIO/gestion-proyectos-cmmi-fullstack.git
git branch -M main
git push -u origin main
```

---

## 🚂 PASO 7: Deployar en Railway

### **7.1 Crear cuenta en Railway**
1. Ve a https://railway.app
2. Click en "Start a New Project"
3. Login con GitHub

### **7.2 Crear Proyecto Nuevo**
1. Click en "New Project"
2. Selecciona "Deploy from GitHub repo"
3. Selecciona tu repositorio `gestion-proyectos-cmmi-fullstack`

### **7.3 Configurar Backend**
1. Railway detectará automáticamente el backend en `/backend`
2. Click en el servicio del backend
3. Ve a "Settings" → "Root Directory" → Establece: `backend`
4. En "Variables":
   ```
   PORT=8080
   FRONTEND_URL=https://tu-frontend.railway.app
   ```
5. Click "Deploy"

### **7.4 Configurar Frontend**
1. Click en "+ New Service"
2. Selecciona el mismo repositorio
3. En "Settings" → "Root Directory" → Establece: `frontend`
4. En "Variables":
   ```
   PORT=3000
   ```
5. En `frontend/src/environments/environment.prod.ts`, actualiza la URL del backend:
   ```typescript
   apiUrl: 'https://TU-BACKEND.railway.app/api'
   ```
6. Commit y push:
   ```bash
   git add .
   git commit -m "Update API URL"
   git push
   ```
7. Railway re-deploiará automáticamente

### **7.5 Obtener URLs**
Railway te dará 2 URLs:
- **Backend:** `https://tu-backend.railway.app`
- **Frontend:** `https://tu-frontend.railway.app`

---

## 🔧 OPCIÓN B: REPOSITORIOS SEPARADOS

Si prefieres mantenerlos separados:

### **Backend Solo:**
1. Sube el backend a GitHub
2. En Railway: "New Project" → "Deploy from GitHub"
3. Selecciona el repo del backend
4. Railway lo detecta automáticamente
5. Variables de entorno:
   ```
   PORT=8080
   FRONTEND_URL=https://tu-frontend.railway.app
   ```

### **Frontend Solo:**
1. Actualiza `src/environments/environment.prod.ts`:
   ```typescript
   apiUrl: 'https://tu-backend.railway.app/api'
   ```
2. Sube a GitHub
3. En Railway: "New Project" → "Deploy from GitHub"
4. Agrega `nixpacks.toml` en la raíz del frontend:
   ```toml
   [phases.setup]
   nixPkgs = ['nodejs-18_x']
   
   [phases.install]
   cmds = ['npm install']
   
   [phases.build]
   cmds = ['npm run build']
   
   [start]
   cmd = 'npx http-server dist/sakai-ng -p $PORT'
   ```

---

## 🎯 VERIFICACIÓN FINAL

### **Checklist:**
- [ ] Backend deployado y corriendo
- [ ] Frontend deployado y corriendo
- [ ] Backend responde en `/actuator/health`
- [ ] Frontend carga en el navegador
- [ ] Frontend se conecta al backend
- [ ] CORS configurado correctamente
- [ ] Variables de entorno configuradas

### **URLs de Prueba:**
```bash
# Backend Health Check
curl https://tu-backend.railway.app/actuator/health

# Backend API
curl https://tu-backend.railway.app/api/proyectos

# Frontend
open https://tu-frontend.railway.app
```

---

## 🐛 SOLUCIÓN DE PROBLEMAS

### **Error: CORS**
Agrega en `backend/src/main/java/com/.../config/WebConfig.java`:

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                .allowedOrigins(
                    "http://localhost:4200",
                    "https://tu-frontend.railway.app"
                )
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                .allowCredentials(true);
    }
}
```

### **Error: Puerto incorrecto**
Asegúrate de usar `${PORT:8080}` en application.properties

### **Error: Build falla**
- Verifica que `pom.xml` tenga Java 17
- Verifica que `package.json` sea válido
- Revisa los logs en Railway

### **Frontend no carga**
- Verifica que el build de Angular sea exitoso
- Confirma que `http-server` esté instalado
- Revisa el `base-href` en el build

---

## 💰 COSTOS

Railway ofrece:
- **$5 USD de crédito gratis/mes**
- Suficiente para proyectos pequeños/medianos
- Aproximadamente 500 horas de servidor

---

## 📚 RECURSOS

- **Railway Docs:** https://docs.railway.app
- **Railway Discord:** https://discord.gg/railway
- **Nixpacks:** https://nixpacks.com

---

## ✅ SIGUIENTE PASO

1. Decide: ¿Monorepo o Repositorios Separados?
2. Sigue los pasos de la opción elegida
3. ¡Despliega tu aplicación! 🚀

**¿Necesitas ayuda?** Avísame en qué paso estás y te guío.
