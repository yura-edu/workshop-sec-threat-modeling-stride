# Threat Model — Sistema de Banca en Línea

## Alcance

[Describe el sistema analizado, los componentes incluidos en el análisis y los límites. Ejemplo: "Este análisis cubre los 10 componentes del sistema de banca en línea, incluyendo las interacciones entre zonas de red (externa, DMZ, interna) y los servicios de terceros (SendGrid, Twilio)."]

**Componentes incluidos:**
- [ ] Browser del Cliente
- [ ] Web Application
- [ ] API Gateway
- [ ] Auth Service
- [ ] Transactions Service
- [ ] Notification Service
- [ ] Base de datos de usuarios
- [ ] Base de datos de transacciones
- [ ] SendGrid
- [ ] Twilio

**Fuera de scope:**
- [Lista lo que no está en scope, e.g., infraestructura de red, seguridad física]

---

## Data Flow Diagram (DFD)

**Herramienta utilizada:** [Miro / Excalidraw / Draw.io / Lucidchart]

**Enlace al DFD:** [URL del diagrama]

> El DFD debe mostrar todos los componentes del sistema, los flujos de datos entre ellos (flechas etiquetadas con el protocolo), y las trust boundaries (líneas punteadas delimitando cada zona).

---

## Trust Boundaries

| Zona | Componentes | Descripción |
|------|------------|-------------|
| Zona Externa | Browser, SendGrid, Twilio | |
| Zona DMZ | Web Application | |
| Zona Interna | API Gateway, Auth Service, Transactions Service, Notification Service, Users DB, Transactions DB | |

---

## Amenazas STRIDE

### S — Spoofing (Suplantación de Identidad)

| Campo | Descripción |
|-------|-------------|
| **Nombre de la amenaza** | |
| **Componente afectado** | |
| **Descripción** | ¿Cómo podría un atacante suplantar la identidad de un usuario o componente? |
| **Score DREAD** | D: _ / R: _ / E: _ / A: _ / D: _ → Promedio: _ |
| **Mitigación** | |

---

### T — Tampering (Manipulación de Datos)

| Campo | Descripción |
|-------|-------------|
| **Nombre de la amenaza** | |
| **Componente afectado** | |
| **Descripción** | ¿Cómo podría un atacante modificar datos en tránsito o en reposo? |
| **Score DREAD** | D: _ / R: _ / E: _ / A: _ / D: _ → Promedio: _ |
| **Mitigación** | |

---

### R — Repudiation (Repudio)

| Campo | Descripción |
|-------|-------------|
| **Nombre de la amenaza** | |
| **Componente afectado** | |
| **Descripción** | ¿Cómo podría un usuario o sistema negar haber realizado una acción? |
| **Score DREAD** | D: _ / R: _ / E: _ / A: _ / D: _ → Promedio: _ |
| **Mitigación** | |

---

### I — Information Disclosure (Divulgación de Información)

| Campo | Descripción |
|-------|-------------|
| **Nombre de la amenaza** | |
| **Componente afectado** | |
| **Descripción** | ¿Cómo podría información sensible quedar expuesta a actores no autorizados? |
| **Score DREAD** | D: _ / R: _ / E: _ / A: _ / D: _ → Promedio: _ |
| **Mitigación** | |

---

### D — Denial of Service (Denegación de Servicio)

| Campo | Descripción |
|-------|-------------|
| **Nombre de la amenaza** | |
| **Componente afectado** | |
| **Descripción** | ¿Cómo podría un atacante degradar o interrumpir la disponibilidad del sistema? |
| **Score DREAD** | D: _ / R: _ / E: _ / A: _ / D: _ → Promedio: _ |
| **Mitigación** | |

---

### E — Elevation of Privilege (Escalada de Privilegios)

| Campo | Descripción |
|-------|-------------|
| **Nombre de la amenaza** | |
| **Componente afectado** | |
| **Descripción** | ¿Cómo podría un actor obtener permisos o acceso superiores a los autorizados? |
| **Score DREAD** | D: _ / R: _ / E: _ / A: _ / D: _ → Promedio: _ |
| **Mitigación** | |

---

## Scoring Summary

| # | Nombre de la amenaza | Categoría STRIDE | Score DREAD | Prioridad |
|---|---------------------|-----------------|-------------|-----------|
| 1 | | S | | Alta / Media / Baja |
| 2 | | T | | |
| 3 | | R | | |
| 4 | | I | | |
| 5 | | D | | |
| 6 | | E | | |

**Prioridad:** Alta (7–10) · Media (4–6) · Baja (1–3)

---

## Mitigaciones

| # | Amenaza | Mitigación propuesta | Costo estimado | Efectividad esperada |
|---|---------|---------------------|----------------|---------------------|
| 1 | | | Bajo / Medio / Alto | Baja / Media / Alta |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |
