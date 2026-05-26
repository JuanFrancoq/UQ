# NextBlue — Proyecto final

Aplicación full-stack: backend Spring Boot + MongoDB (IntelliJ) y frontend React/Vite (WebStorm).

## Puertos (evitar conflicto en 8080)

| Componente | IDE | Puerto | URL |
|------------|-----|--------|-----|
| **Backend API** | IntelliJ | **8080** | http://localhost:8080/api |
| **Frontend** | WebStorm | **5173** | http://localhost:5173 |
| **MongoDB** | — | 27017 | Base de datos: `nextblue` |

El puerto **8080** es solo del backend. El frontend debe abrirse en **5173** (`npm run dev`), no en 8080.

## Arranque rápido

### 1. MongoDB

Asegúrese de tener MongoDB en `localhost:27017`. Al iniciar el backend se usa una sola base: `nextblue`.

Opcional: eliminar bases antiguas del proyecto anterior:

```bash
mongosh --eval 'db.getSiblingDB("nextblue_legacy").dropDatabase()'
```

### 2. Backend (IntelliJ o terminal)

```bash
cd NextBlue_api
./mvnw spring-boot:run
```

Al arrancar se cargan **8 usuarios** con billeteras y transacciones para gráficos y analítica.

### 3. Frontend (WebStorm o terminal)

```bash
cd NextBlue_web
npm install
npm run dev
```

Abra http://localhost:5173

## Credenciales de demostración

| Campo | Valor |
|-------|--------|
| Correo | `nombre@uqvirtual.edu.co` (primer nombre en minúsculas) |
| Contraseña | `Demo2026!` |

Ejemplos: `ana@uqvirtual.edu.co`, `juan@uqvirtual.edu.co`, `laura@uqvirtual.edu.co`

## Variables de entorno (frontend)

Archivo `NextBlue_web/.env`:

```
VITE_API_URL=/api
```

Vite redirige `/api` al backend en `http://localhost:8080` mediante proxy.

## Si falla el frontend (`Could not resolve "./lib/axios.js"`)

El paquete `axios` en `node_modules` pudo quedar corrupto. En `NextBlue_web`:

```bash
chmod +x scripts/reparar-dependencias.sh
./scripts/reparar-dependencias.sh
npm run dev
```

## Si IntelliJ marca muchos errores en el backend

El código compila con Maven. En IntelliJ: clic derecho en `pom.xml` → **Maven** → **Reload project**, o **File → Invalidate Caches**. Abra la carpeta **`NextBlue_api`** (no la raíz antigua `Proyecto_final_back`).

```bash
cd NextBlue_api && ./mvnw clean compile
```

## Guía de ubicaciones (defensa / revisión)

Consulte **`GUIA_UBICACIONES.md`** en la raíz del repositorio: mapa de botones en la UI, archivos de cada pantalla y ubicación de listas, pilas, colas, árbol, tablas hash y grafo en el backend.
