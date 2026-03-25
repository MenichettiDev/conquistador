# Especificación Técnica — Juego de Conquista Geolocalizada

## 1. Overview

Aplicación mobile basada en geolocalización donde los usuarios generan trayectorias reales y conquistan territorio mediante la creación de polígonos cerrados sobre el mapa.

El sistema combina tracking GPS, procesamiento geoespacial y lógica de gamificación.

---

## 2. Entidades Principales

### Usuario

* id
* email
* username
* fecha_registro
* nivel
* experiencia

### Sesión de Tracking

* id
* user_id
* tipo_transporte
* fecha_inicio
* fecha_fin
* distancia_total
* estado (activa / finalizada)

### Punto GPS

* id
* session_id
* latitud
* longitud
* timestamp
* precision

### Trayectoria (Polyline)

* derivada de puntos GPS

### Territorio (Polígono)

* id
* user_id
* geometría (GeoJSON / PostGIS)
* area_m2
* fecha_creacion

---

## 3. Flujo Principal

1. Usuario inicia sesión
2. Inicia tracking
3. Se registran puntos GPS periódicamente
4. Se construye polyline
5. Se detecta intersección o cierre
6. Se genera polígono
7. Se calcula área
8. Se persiste territorio

---

## 4. Detección de Cierre

### Estrategias:

* Distancia al punto inicial < umbral (ej: 10m)
* Intersección de segmentos del recorrido

### Algoritmos:

* Line intersection detection
* Point proximity threshold

---

## 5. Cálculo de Área

* Uso de librerías geoespaciales
* Ej: Turf.js o PostGIS
* Resultado en m²

---

## 6. Validaciones

### Velocidad

* Caminata: 3–8 km/h
* Running: 8–20 km/h
* Bicicleta: 10–40 km/h
* Auto: >40 km/h

### Reglas

* Filtrar saltos de GPS
* Ignorar puntos con baja precisión
* Detectar spoofing básico

---

## 7. Rankings

### Tipos de ranking

#### Global

* Total área conquistada
* Km acumulados

#### Por zona

* Filtrado por ciudad / región

#### Por transporte

* Ranking por tipo de actividad

#### Temporal

* Diario
* Semanal
* Mensual

---

## 8. Sistema de Zonas

* División geográfica:

  * país
  * provincia
  * ciudad

* Indexación geoespacial

* Query por bounding box o radio

---

## 9. Métricas del Usuario

* Km totales
* Km por tipo de transporte
* Área total conquistada
* Cantidad de territorios
* Tiempo activo

---

## 10. Visualización

* Mapa interactivo
* Capas:

  * trayectorias
  * territorios propios
  * territorios de otros

---

## 11. Backend

### Recomendado:

* Node.js + NestJS

### Base de datos:

* MariaDB

### Funciones clave:

* ST_Area
* ST_Intersects
* ST_Contains

---

## 12. APIs

### Tracking

* POST /session/start
* POST /session/point
* POST /session/end

### Territorio

* GET /territories
* GET /territories/by-area

### Ranking

* GET /ranking/global
* GET /ranking/zona
* GET /ranking/transporte

---

## 13. Performance

* Batch de puntos GPS
* Compresión de trayectoria
* Simplificación de polígonos (Douglas-Peucker)

---

## 14. Seguridad

* Validación backend obligatoria
* Detección de patrones anómalos

---

## 15. Posibles Mejoras

* Multiplayer en tiempo real
* Conquista de territorio de otros usuarios
* Eventos geolocalizados
* Misiones
* Logros
* Sistema de clanes

---

## 16. Futuro

* Integración con wearables
* AR (realidad aumentada)
* IA para detección de comportamiento
