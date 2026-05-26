# Guía rápida de ubicaciones — NextBlue

Documento de apoyo para defensa o revisión: dónde está cada botón en la interfaz y dónde vive cada estructura de datos en el código.

---

## 1. Carpetas del proyecto

| Carpeta | Contenido |
|---------|-----------|
| `NextBlue_api/` | Backend Spring Boot (API REST, estructuras, MongoDB) |
| `NextBlue_web/` | Frontend React + Vite |
| `NextBlue_api/ARCHITECTURE.md` | Diseño por capas y flujos |
| `NextBlue_api/DATA_STRUCTURES.md` | Justificación de listas, pilas, colas, árbol, hash, grafo |
| `README.md` | Arranque, puertos y credenciales demo |

---

## 2. Navegación y botones (frontend)

La barra inferior es **`NextBlue_web/src/components/BarraNavegacion.jsx`**.  
El enrutado de vistas está en **`NextBlue_web/src/App.jsx`** (estado `activeView`).

| Botón en la UI | Clave interna | Pantalla (archivo) |
|----------------|---------------|---------------------|
| Dashboard (centro) | `dashboard` | `pages/PanelResumen.jsx` |
| Usuarios | `miembros` | `pages/GestionMiembros.jsx` |
| Billeteras | `carteras` | `pages/CarterasDigitales.jsx` |
| Transacciones | `movimientos` | `pages/MovimientosFinancieros.jsx` |
| Programadas | `agenda` | `pages/AgendaAutomatica.jsx` |
| Analítica | `indicadores` | `pages/IndicadoresUso.jsx` |
| Recompensas | `lealtad` | `pages/ProgramaLealtad.jsx` |
| Alertas | `avisos` | `pages/CentroAvisos.jsx` |

### Botones importantes por pantalla

| Acción | Pantalla | Archivo / componente |
|--------|----------|----------------------|
| Iniciar sesión / Registrarse | Login | `pages/Login.jsx` |
| Cerrar sesión | Cabecera (icono salir) | `App.jsx` |
| Ejecutar recarga / retiro / transferencia | Movimientos | `components/FormularioMovimiento.jsx` + botón en `MovimientosFinancieros.jsx` |
| Revertir transacción | Historial | `components/FilaMovimiento.jsx` (botón revertir) |
| Crear / editar billetera | Carteras | `pages/CarterasDigitales.jsx` |
| Programar operación | Agenda | `pages/AgendaAutomatica.jsx` → botón **Programar** |
| Procesar pendientes | Agenda | `pages/AgendaAutomatica.jsx` → **Procesar hasta ahora** |
| Canjear beneficio | Lealtad | `pages/ProgramaLealtad.jsx` |
| Ver grafos | Indicadores | `pages/IndicadoresUso.jsx` |
| CRUD usuarios | Miembros | `pages/GestionMiembros.jsx` |

### Llamadas al API (frontend)

- Cliente HTTP: `NextBlue_web/src/api/httpCliente.js`
- Funciones REST: `NextBlue_web/src/services/clienteApi.js`
- Sesión: `NextBlue_web/src/sesion/` (`ContextoSesion.jsx`, `servicioSesion.js`)

---

## 3. Estructuras de datos (backend)

Todas se instancian en **`NucleoMemoria.java`**  
`NextBlue_api/src/main/java/co/uqvirtual/nextblue/application/service/NucleoMemoria.java`

| Requisito | Estructura | Clase Java | Archivo |
|-----------|------------|------------|---------|
| **Listas** | Historial global y por billetera | `HistorialMovimientos` | `domain/structures/HistorialMovimientos.java` |
| **Listas** | Historial en cada billetera | campo `historialTransacciones` en `Billetera.java` | `domain/model/Billetera.java` |
| **Listas** | Beneficios canjeados | `List` en `NucleoMemoria.beneficiosCanjeados()` | `NucleoMemoria.java` |
| **Listas** | Operaciones ya procesadas | `operacionesProcesadas` | `NucleoMemoria.java` |
| **Listas** | Auditoría | `eventosAuditoria` | `NucleoMemoria.java` |
| **Pila** | Reversión / deshacer | `HistorialMovimientos` (pila interna) | `HistorialMovimientos.java` |
| **Cola circular** | Alertas recientes | `BuzonAlertas` | `domain/structures/BuzonAlertas.java` |
| **Cola prioridad** | Operaciones programadas | `AgendaPrioritaria` | `domain/structures/AgendaPrioritaria.java` |
| **Árbol** | Puntos y niveles | `ArbolPuntosLealtad` | `domain/structures/ArbolPuntosLealtad.java` |
| **Hash** | Usuarios por id | `IndiceUsuarios` | `domain/structures/IndiceUsuarios.java` |
| **Hash** | Billeteras por código | `IndiceBilleteras` | `domain/structures/IndiceBilleteras.java` |
| **Grafo** | Transferencias entre usuarios | `RedEnlaceUsuarios` | `domain/structures/RedEnlaceUsuarios.java` |

### Quién usa cada estructura (servicios)

| Servicio | Uso principal |
|----------|----------------|
| `MovimientoCuentaService` | Movimientos, pila de reversión, grafo, riesgo |
| `CarteraDigitalService` | `IndiceBilleteras`, listas por billetera |
| `MiembroService` | `IndiceUsuarios`, `ArbolPuntosLealtad` |
| `AgendaAutomaticaService` | `AgendaPrioritaria` |
| `AvisoService` | `BuzonAlertas` |
| `MotorLealtad` | Puntos, niveles, beneficios |
| `ConsultasIndicadoresService` | Reportes y `RedEnlaceUsuarios` |
| `HidratadorMongo` | Carga Mongo → `NucleoMemoria` al arrancar |
| `CargaDatosDemo` | 8 usuarios demo (`@uqvirtual.edu.co`) |

---

## 4. Endpoints REST (referencia rápida)

Prefijo: `http://localhost:8080/api`

| Función | Método y ruta | Controlador |
|---------|---------------|-------------|
| Login | `POST /usuarios/login` | `MiembrosController` |
| Billeteras | `/billeteras`, `/billeteras/usuario/{id}` | `CarterasController` |
| Movimientos | `/transacciones`, `/transferir`, `/revertir` | `MovimientosController` |
| Agenda | `/operaciones-programadas` | `AgendaController` |
| Lealtad | `/recompensas/{usuarioId}/...` | `LealtadController` |
| Avisos | `/notificaciones/{usuarioId}` | `AvisosController` |
| Indicadores | `/analitica/...` | `IndicadoresController` |

---

## 5. Credenciales de prueba

- Dominio: **`@uqvirtual.edu.co`**
- Formato: `ana@uqvirtual.edu.co`, `juan@uqvirtual.edu.co`, etc.
- Contraseña: `Demo2026!`
- Definición de usuarios demo: `CargaDatosDemo.java` (constante `DOMINIO_CORREO`)

---

## 6. Mapa mental para preguntas frecuentes

**“¿Dónde está la pila?”**  
→ `HistorialMovimientos.java`, usada en `MovimientoCuentaService.revertirUltima()` y endpoint `/transacciones/revertir-ultima`.

**“¿Dónde está la cola de prioridad?”**  
→ `AgendaPrioritaria.java`, procesada por `EjecutorAgendaScheduler.java` y `AgendaAutomaticaService`.

**“¿Dónde está el grafo?”**  
→ `RedEnlaceUsuarios.java`; se actualiza en cada transferencia en `MovimientoCuentaService`; se consulta en `ConsultasIndicadoresService` y se dibuja en `IndicadoresUso.jsx`.

**“¿Dónde transfiero a otro usuario?”**  
→ UI: `MovimientosFinancieros.jsx` + `FormularioMovimiento.jsx` (destino = todas las billeteras). Backend: `MovimientoCuentaService.ejecutarTransferencia()`.

**“¿Dónde se calculan los puntos?”**  
→ `MotorLealtad.calcularPuntos()` — política 1/2/3 puntos por cada 100 unidades según tipo.

---

*Última actualización alineada con paquete `co.uqvirtual.nextblue` y carpetas `NextBlue_api` / `NextBlue_web`.*
