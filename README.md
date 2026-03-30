# 🗺️ Conquistador - Aplicación de Conquista Geolocalizada

Aplicación mobile basada en geolocalización donde los usuarios generan trayectorias reales y conquistan territorio mediante la creación de polígonos cerrados sobre el mapa.

## 📋 Estructura del Proyecto

```
conquistador/
├── backend/              # API REST (NestJS)
│   ├── src/
│   │   ├── config/      # Configuración
│   │   ├── common/      # Utilidades y helpers
│   │   ├── modules/     # Módulos de negocio
│   │   └── main.ts      # Entrada principal
│   ├── test/            # Tests e2e
│   ├── package.json
│   └── tsconfig.json
│
├── mobile/              # App Mobile (Flutter)
│   ├── lib/
│   │   ├── models/      # Modelos de datos
│   │   ├── screens/     # Pantallas
│   │   ├── widgets/     # Componentes reutilizables
│   │   ├── providers/   # State management
│   │   ├── services/    # Servicios (API, GPS, etc.)
│   │   ├── utils/       # Utilidades
│   │   └── main.dart    # Entrada principal
│   ├── assets/          # Recursos
│   ├── pubspec.yaml
│   └── .env.example
│
├── docker-compose.yml   # Servicios de desarrollo
├── .gitignore
└── README.md
```

## 🚀 Stack Tecnológico

### Backend
- **Runtime**: Node.js 18+
- **Framework**: NestJS 10
- **BD**: MariaDB + PostGIS (funciones geoespaciales)
- **Testing**: Jest
- **Validación**: class-validator, class-transformer
- **Seguridad**: JWT, Passport

### Mobile
- **Framework**: Flutter 3.0+
- **Lenguaje**: Dart
- **Maps**: Google Maps / Flutter Map
- **Geolocalización**: geolocator
- **State Management**: Provider
- **HTTP**: dio

### Infrastructure
- **Containerización**: Docker
- **Base de datos**: MariaDB (con PostGIS)
- **Adminer**: UI para gestionar BD

## 🛠️ Configuración Inicial

### Backend

```bash
cd backend
cp .env.example .env
npm install
npm run start:dev
```

### Mobile

```bash
cd mobile
cp .env.example .env
flutter pub get
flutter run
```

### Base de Datos

```bash
docker-compose up -d
```

Acceder a Adminer en: http://localhost:8080

## 📚 Documentación

- [PLANIFICACION.md](PLANIFICACION.md) - Plan de trabajo por equipo (EDU, FABRI, FRAN)
- [IDEA.md](IDEA.md) - Especificación técnica
- [TECNOLOGIAS.md](TECNOLOGIAS.md) - Stack y herramientas
- [CLAUDE.md](CLAUDE.md) - Instrucciones para el desarrollo

## 📝 Entidades Principales

### Usuario
- id, email, username, nivel, experiencia

### Sesión de Tracking
- id, user_id, tipo_transporte, puntos GPS, distancia_total

### Territorio (Polígono)
- id, user_id, geometría (GeoJSON), area_m2, fecha_creacion

## 🎯 Flujo Principal

1. Usuario inicia sesión
2. Inicia tracking de GPS
3. Se registran puntos periódicamente
4. Se detecta cierre o intersección
5. Se genera polígono
6. Se calcula área
7. Se persiste territorio

## 🔐 Seguridad

- Validación obligatoria en backend
- Detección de patrones anómalos
- Rate limiting
- JWT para autenticación

## 📊 Próximas Fases

- [ ] Multiplayer en tiempo real
- [ ] Conquista de territorio de otros usuarios
- [ ] Eventos geolocalizados
- [ ] Sistema de misiones y logros
- [ ] Clanes

## 📄 Licencia

MIT
