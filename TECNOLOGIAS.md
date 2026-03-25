# Stack Tecnológico — App de Conquista Geolocalizada

## 🎯 Objetivo

Definir las tecnologías, frameworks y herramientas necesarias para construir una aplicación mobile basada en geolocalización, con procesamiento geoespacial y escalabilidad.

---

## 📱 Mobile

### Framework principal

* Flutter

  * Lenguaje: Dart
  * Compilación nativa (Android / iOS)

### Librerías clave

* geolocator → tracking GPS
* background_locator / similar → tracking en background
* google_maps_flutter / mapbox → mapas
* flutter_map → alternativa open source

---

## 🗺️ Geolocalización y Mapas

### Opciones

* Google Maps SDK
* Mapbox

### Funcionalidades necesarias

* Render de polylines
* Render de polígonos
* Interacción con mapa

---

## 🧠 Backend

### Runtime

* Node.js

### Framework

* NestJS

### Características

* Arquitectura modular
* Inyección de dependencias
* Soporte para testing

---

## 🗄️ Base de Datos

### Principal

* MariaDB

### Extensión geoespacial

* PostGIS

### Funciones clave

* ST_Area
* ST_Intersects
* ST_Contains
* ST_Distance

---

## 🌍 Modelado Geoespacial

* GeoJSON como formato estándar
* Coordenadas en WGS84

---

## 🔌 APIs

### Tipo

* REST (inicial)

### Posible evolución

* WebSockets (para tiempo real)

---

## 📊 Rankings y Métricas

### Procesamiento

* Queries SQL optimizadas
* Agregaciones por usuario, zona y tiempo

### Optimización

* Índices
* Materialized views

---

## ⚡ Performance

### Backend

* Cache (Redis)
* Procesamiento asíncrono (queues)

### Mobile

* Reducción de frecuencia de GPS
* Batch de datos

---

## 🧪 Testing

### Backend

* Jest

### Mobile

* Flutter test

---

## 🔐 Seguridad

* JWT para autenticación
* Rate limiting
* Validación server-side

---

## ☁️ Infraestructura

### Hosting

* AWS / GCP / Azure

### Servicios sugeridos

* RDS (MariaDB)
* S3 (almacenamiento)
* Cloud Run / ECS

---

## 🔄 DevOps

* CI/CD (GitHub Actions)
* Docker
* Versionado de API

---

## 📈 Escalabilidad

* Horizontal scaling
* Separación de servicios (microservicios futuro)

---

## 🧩 Herramientas adicionales

* Turf.js (cálculos geoespaciales en backend o testing)
* pgAdmin (gestión de base de datos)

---

## 🚀 Evolución futura

* Microservicios
* Streaming de datos
* Procesamiento en tiempo real
* Integración con wearables

---

## 🎯 Conclusión

El stack está diseñado para:

* Maximizar precisión geoespacial
* Soportar crecimiento
* Mantener performance y bajo consumo en mobile

Se prioriza simplicidad en el MVP con capacidad de escalar a una arquitectura más compleja.
