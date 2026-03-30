# 📋 Plan de Desarrollo — Conquistador (Equipo)

## 👥 Integrantes y Roles

- **EDU** - Backend + Datos (Lead)
- **FABRI** - Mobile + Frontend (Lead)
- **FRAN** - Integración + DevOps + Testing

---

## 🎯 Fases de Desarrollo

### FASE 1: Fundaciones (2-3 semanas)

#### 1.1 BASE DE DATOS [EDU]
- [ ] Schema MariaDB con PostGIS
  - Tabla users (id, email, username, nivel, experiencia)
  - Tabla tracking_sessions (id, user_id, tipo_transporte, fecha_inicio, fecha_fin, distancia_total)
  - Tabla gps_points (id, session_id, latitud, longitud, timestamp, precision)
  - Tabla territories (id, user_id, geometría GeoJSON, area_m2, fecha_creacion)
  - Tabla rankings (user_id, area_total, km_total, fecha)
- [ ] Índices geoespaciales (spatial indexes)
- [ ] Migrations TypeORM
- [ ] Seed data para testing

#### 1.2 AUTENTICACIÓN [EDU]
- [ ] Entity User
- [ ] Auth module (JWT, Passport)
- [ ] Login/Register endpoints
- [ ] Guard para rutas protegidas
- [ ] Tests unitarios

#### 1.3 ESTRUCTURA MOBILE BASE [FABRI]
- [ ] Setup Flutter proyecto
- [ ] Configuración de dependencias (geolocator, maps, provider)
- [ ] Models básicos (User, TrackingSession, GpsPoint)
- [ ] Providers para state management
- [ ] Navegación estructurada
- [ ] Theme y estilo base

---

### FASE 2: Tracking GPS [EDU + FABRI + FRAN]

#### 2.1 BACKEND - Tracking API [EDU]
- [ ] POST /session/start
  - Crear sesión
  - Validar tipo_transporte
  - Validar usuario autenticado
- [ ] POST /session/point
  - Recibir punto GPS
  - Validaciones críticas:
    - Filtro de precisión (accuracy < 50m)
    - Detección de saltos anómalos
    - Validación de velocidad
  - Persistir punto
  - Responder con status
- [ ] POST /session/end
  - Finalizar sesión
  - Calcular distancia total
  - Persistir sesión
- [ ] Tests: 10+ casos (happy path + edge cases)

#### 2.2 MOBILE - Tracking UI [FABRI]
- [ ] Pantalla de tracking
  - Botón iniciar/detener
  - Mapa en tiempo real
  - Polyline de trayectoria
  - Estadísticas en vivo (distancia, tiempo, velocidad)
- [ ] Servicio de GPS
  - Inicializar geolocator
  - Configurar frecuencia de polling (10-20 segundos)
  - Batch de puntos (cada 5-10 puntos enviar)
- [ ] Manejo de permisos GPS
- [ ] Sync con backend
- [ ] Error handling

#### 2.3 TESTING INTEGRACIÓN [FRAN]
- [ ] Test E2E: flujo completo de tracking (5 min ficticio)
- [ ] Test de validaciones GPS
- [ ] Test de batch de puntos
- [ ] Stress test: 100 puntos por sesión

---

### FASE 3: Detección de Cierre y Polígonos [EDU + FRAN]

#### 3.1 ALGORITMOS [EDU]
- [ ] Detección de cierre:
  - Distancia al punto inicial < 10m
  - Lógica de intersección de segmentos
- [ ] Generación de polígono:
  - A partir de array de puntos
  - Validar polígono válido (> 3 puntos, no self-intersecting)
  - Convertir a GeoJSON
- [ ] Cálculo de área:
  - Usar ST_Area de PostGIS
  - Proyectar a coordenadas locales si es necesario
  - Retornar en m²
- [ ] Almacenamiento:
  - Persistir en tabla territories
  - Indexar geometría

#### 3.2 VALIDACIONES [EDU]
- [ ] Validar que polígono sea simple (sin auto-intersecciones)
- [ ] Validar área mínima (ej: 100 m²)
- [ ] Detectar polígonos no plausibles
- [ ] Tests unitarios de algoritmos

#### 3.3 TESTING [FRAN]
- [ ] Unit tests: 15+ casos
  - Cierre simple
  - Cierre con intersección
  - Polígonos complejos
  - Edge cases (triángulo mínimo, área muy grande)
- [ ] Property-based testing
- [ ] Validación de precisión geográfica

---

### FASE 4: Rankings [EDU + FRAN]

#### 4.1 BACKEND - Rankings API [EDU]
- [ ] GET /ranking/global
  - Ordenar por area_total DESC
  - Incluir top 100 usuarios
  - Cache (1 hora)
- [ ] GET /ranking/zona?zona=ciudad
  - Filtrar por zona geográfica
  - Usar bounding box
- [ ] GET /ranking/transporte?tipo=bicicleta
  - Filtrar por tipo de transporte
- [ ] GET /ranking/temporal?periodo=weekly
  - Diario, semanal, mensual
  - Tabla rankings_temporal
- [ ] Queries optimizadas con índices

#### 4.2 FRONTEND - Rankings UI [FABRI]
- [ ] Pantalla Rankings Global
- [ ] Filtros por zona y transporte
- [ ] Selecciones de período temporal
- [ ] Card de usuario con posición y datos
- [ ] Pull-to-refresh

#### 4.3 TESTING [FRAN]
- [ ] Test ranking global con 1000+ usuarios
- [ ] Test filtros de zona
- [ ] Test de cache
- [ ] Performance: query < 500ms

---

### FASE 5: Interfaz de Usuario [FABRI + FRAN]

#### 5.1 PANTALLAS PRINCIPALES [FABRI]
- [ ] Login / Register
- [ ] Home / Dashboard
  - Área total conquistada
  - Km recorridos
  - Botón iniciar tracking
  - Últimos territorios
- [ ] Mapa de territorios
  - Ver territorios propios
  - Ver territorios de otros (con opacidad)
  - Zoom en un territorio
- [ ] Perfil de usuario
  - Estadísticas personales
  - Historial de sesiones

#### 5.2 WIDGETS REUTILIZABLES [FABRI]
- [ ] MapWidget
- [ ] StatsCard
- [ ] TerritoryCard
- [ ] RankingListItem
- [ ] BottomNavBar

#### 5.3 UX/DISEÑO [FABRI]
- [ ] Paleta de colores
- [ ] Tipografía
- [ ] Animaciones sutiles
- [ ] Estados de carga/error

---

### FASE 6: Testing Completo [FRAN + EDU + FABRI]

#### 6.1 UNIT TESTS
- [ ] Backend: 50+ tests
  - Auth
  - GPS validation
  - Area calculation
  - Rankings
- [ ] Mobile: 20+ tests
  - Models
  - Providers
  - Utilities

#### 6.2 INTEGRATION TESTS
- [ ] Flujo de tracking completo (5-10 puntos)
- [ ] Cierre de polígono
- [ ] Cálculo de rankings
- [ ] Persistencia en BD

#### 6.3 E2E TESTS
- [ ] Simulación de usuario real (10 min)
- [ ] Múltiples tipos de transporte
- [ ] Edge cases (GPS ruidoso, baja precisión)

#### 6.4 PERFORMANCE
- [ ] Backend: < 200ms por endpoint
- [ ] Mobile: < 100ms en UI
- [ ] Battery: < 10% por hora de tracking

---

### FASE 7: DevOps y Deploy [FRAN + EDU]

#### 7.1 DOCKER [FRAN]
- [ ] Dockerfile backend
- [ ] docker-compose.yml con MariaDB + PostGIS
- [ ] .dockerignore

#### 7.2 CI/CD [FRAN]
- [ ] GitHub Actions
  - Lint (ESLint, prettier)
  - Tests (Jest)
  - Build
  - Push a registry
- [ ] Secrets management

#### 7.3 STAGING [FRAN]
- [ ] Deploy a servidor de staging
- [ ] Testing en staging
- [ ] Rollback strategy

#### 7.4 DOCUMENTACIÓN [FRAN]
- [ ] API docs (Swagger)
- [ ] Setup local instructions
- [ ] Deployment guide

---

## 📊 Timeline Estimado

| Fase | Semanas | Responsable |
|------|---------|-------------|
| 1 - Fundaciones | 2 | EDU + FABRI |
| 2 - Tracking | 2 | EDU + FABRI + FRAN |
| 3 - Polígonos | 2 | EDU + FRAN |
| 4 - Rankings | 1.5 | EDU + FABRI + FRAN |
| 5 - UI | 2 | FABRI + FRAN |
| 6 - Testing | 2 | FRAN + EDU + FABRI |
| 7 - DevOps | 1.5 | FRAN + EDU |

**Total: ~13 semanas**

---

## 🔄 Metodología

### Daily Standup
- **Lunes-Viernes, 10 AM**
- 15 min max
- Qué hiciste, qué vas a hacer, bloqueadores

### Code Review
- 2+ approvals antes de merge
- Focus en:
  - Validaciones críticas
  - Performance
  - Tests
  - Seguridad

### Branches
- `develop` - rama principal
- Feature branches: `feature/[EDU|FABRI|FRAN]-descripcion`
- Naming: kebab-case

### Commits
- Mensajes descriptivos
- Referencias a tickets
- Co-Authored-By para pair programming

---

## ⚠️ Riesgos Críticos

| Riesgo | Impacto | Mitigación |
|--------|---------|-----------|
| Cálculo de área incorrecto | Alto | Tests geoespaciales exhaustivos |
| GPS con ruido | Alto | Filtros y validaciones robustas |
| Performance en BD | Medio | Índices y queries optimizadas |
| Sincronización offline | Bajo | Queue local de puntos |

---

## ✅ Criterios de Aceptación

### MVP Lanzable
- ✅ Auth funcional
- ✅ Tracking GPS estable
- ✅ Detección de cierre y cálculo de área correctos
- ✅ Rankings funcionando
- ✅ UI usable
- ✅ 80%+ cobertura de tests
- ✅ Documentación completa

---

## 📝 Notas

- Priorizar **precisión geoespacial** sobre features extras
- Toda lógica crítica en **backend** (cliente no confiable)
- Testing **obligatorio** en cada fase
- Performance en **mobile** es crítico (batería)
- **Validación server-side** para todo dato del cliente

---

Documento actualizado: 2026-03-30
