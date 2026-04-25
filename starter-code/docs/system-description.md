# Sistema a Analizar: Banca en Línea

## Descripción general

Sistema de banca en línea simplificado que permite a los clientes consultar saldos, realizar transferencias entre cuentas y recibir notificaciones. El sistema utiliza una arquitectura de microservicios con zonas de red diferenciadas.

## Arquitectura del sistema

```
╔══════════════════════════════════════════════════════════════════════╗
║  ZONA EXTERNA                                                        ║
║                                                                      ║
║   [Browser]          [SendGrid]          [Twilio]                    ║
║      │                   ▲                  ▲                        ║
╚══════│═══════════════════│══════════════════│═══════════════════════╝
       │ HTTPS             │ SMTP/API         │ SMS API
╔══════│═══════════════════│══════════════════│═══════════════════════╗
║  ZONA DMZ             │                  │                          ║
║                       │                  │                          ║
║          [Web Application]               │                          ║
║               │                          │                          ║
╚══════════════│═══════════════════════════│═══════════════════════════╝
               │ HTTP interno
╔══════════════│═══════════════════════════════════════════════════════╗
║  ZONA INTERNA         │                                              ║
║                       ▼                                              ║
║              [API Gateway]                                           ║
║              /    │    \                                             ║
║             /     │     \                                            ║
║   [Auth Svc] [Txn Svc] [Notif Svc]──────────────────────────────┐   ║
║       │          │                                               │   ║
║   [Users DB] [Txn DB]                                       [SendGrid]║
║                                                               [Twilio]║
╚══════════════════════════════════════════════════════════════════════╝
```

## Componentes

### 1. Browser del Cliente (Zona externa)
- Interfaz web del usuario final
- Se comunica con la Web Application exclusivamente por HTTPS (TLS 1.2+)
- No tiene acceso directo a ningún servicio interno
- Maneja cookies de sesión y tokens JWT en localStorage

### 2. Web Application (Zona DMZ)
- Aplicación web Node.js/Express expuesta al internet
- Responsabilidades: autenticación de usuarios, gestión de sesiones, renderizado de UI
- Recibe peticiones HTTPS del browser, las valida y las retransmite al API Gateway
- Termina TLS; la comunicación interna es HTTP

### 3. API Gateway (Zona interna)
- Enruta requests autenticados a los microservicios correctos
- Valida el JWT en cada petición antes de retransmitirla
- No ejecuta lógica de negocio; solo enruta y autentica
- Comunicación interna con servicios vía HTTP

### 4. Auth Service (Zona interna)
- Gestiona el ciclo de vida de la autenticación
- Login: valida credenciales contra Users DB, emite JWT (access 15 min) + refresh token (7 días)
- Soporte para 2FA vía SMS (Twilio)
- Almacena refresh tokens en Users DB para revocación

### 5. Transactions Service (Zona interna)
- Procesa transferencias entre cuentas y consultas de saldo
- Escribe en Transactions DB con transacciones ACID
- Emite eventos de notificación al Notification Service tras cada operación

### 6. Notification Service (Zona interna)
- Envía notificaciones de operaciones a usuarios
- Email: vía API de SendGrid (servicio externo)
- SMS: vía API de Twilio (servicio externo)
- Recibe eventos internos; nunca recibe requests del browser directamente

### 7. Base de datos de usuarios (PostgreSQL, Zona interna)
- Almacena: perfil de usuario, credenciales (hash bcrypt), refresh tokens, historial de intentos de login
- Accesible únicamente por Auth Service

### 8. Base de datos de transacciones (PostgreSQL, Zona interna)
- Almacena: cuentas bancarias, historial de transacciones, saldos
- Accesible únicamente por Transactions Service

### 9. SendGrid (Zona externa — servicio de terceros)
- API externa para envío de emails transaccionales
- Notification Service se autentica con API key
- Fuera del control del equipo de desarrollo

### 10. Twilio (Zona externa — servicio de terceros)
- API externa para envío de SMS
- Usada por Auth Service (2FA) y Notification Service
- Fuera del control del equipo de desarrollo

## Flujos de datos principales

| Flujo | Protocolo | Descripción |
|-------|-----------|-------------|
| Browser → Web App | HTTPS | Todas las interacciones del usuario |
| Web App → API Gateway | HTTP | Requests autenticados con JWT |
| API Gateway → Auth Service | HTTP | Login, refresh, logout |
| API Gateway → Transactions Service | HTTP | Transferencias, consultas |
| Auth Service → Users DB | PostgreSQL | CRUD de usuarios y tokens |
| Transactions Service → Transactions DB | PostgreSQL | CRUD de transacciones |
| Notification Service → SendGrid | HTTPS/API | Envío de emails |
| Auth Service → Twilio | HTTPS/API | Envío de SMS 2FA |

## Trust Boundaries

| Zona | Componentes | Nivel de confianza |
|------|------------|-------------------|
| Externa | Browser, SendGrid, Twilio | Sin confianza — toda entrada debe validarse |
| DMZ | Web Application | Confianza parcial — expuesta a internet, valida inputs |
| Interna | API Gateway, Auth Service, Transactions Service, Notification Service, Users DB, Transactions DB | Confianza alta — comunicación interna |

## Supuestos tecnológicos

- TLS 1.2+ obligatorio en todas las comunicaciones externas
- JWT firmado con RS256 (clave asimétrica)
- Comunicación interna en HTTP simple (no mTLS en este scope)
- Bcrypt con cost factor ≥ 10 para contraseñas
- Logs centralizados con ELK Stack (no en scope de este análisis)
