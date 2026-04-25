# Threat Modeling con STRIDE

> **Tipo:** ARCHITECTURE · **Duración estimada:** 180 min · **Nivel:** Intermedio · **Prerequisito:** Ninguno

## Objetivo

Elaborar un modelo de amenazas completo para un sistema de banca en línea, incluyendo un Data Flow Diagram con trust boundaries identificados, al menos 1 amenaza por categoría STRIDE con scoring DREAD, y una mitigación concreta por cada amenaza.

## Contexto

Las vulnerabilidades de seguridad son más baratas de prevenir que de remediar. El Threat Modeling es el proceso de identificar amenazas **antes** de escribir código, y STRIDE es el framework más adoptado en la industria.

**Las 6 categorías STRIDE:**

| Letra | Amenaza | Ejemplo |
|-------|---------|---------|
| **S** | Spoofing | Suplantación de identidad del usuario |
| **T** | Tampering | Manipulación de datos de transacción en tránsito |
| **R** | Repudiation | Usuario niega haber realizado una transferencia |
| **I** | Information Disclosure | Exposición de datos de cuenta en logs |
| **D** | Denial of Service | Ataque de fuerza bruta en login |
| **E** | Elevation of Privilege | Escalada de privilegios vía JWT manipulation |

**DREAD** es el sistema de scoring que permite priorizar las amenazas por su riesgo real (ver `docs/templates/dread-scoring-guide.md`).

## Sistema a analizar

Un **sistema de banca en línea simplificado** con 10 componentes:

1. Browser del Cliente (zona externa)
2. Web Application (zona DMZ) — autenticación, sesiones, UI
3. API Gateway (zona interna) — enruta requests a microservicios
4. Auth Service — login, tokens JWT, 2FA
5. Transactions Service — transferencias, consultas de saldo
6. Notification Service — emails y SMS
7. Base de datos de usuarios (PostgreSQL)
8. Base de datos de transacciones (PostgreSQL)
9. Servicio de email externo (SendGrid)
10. Servicio de SMS externo (Twilio)

Ver descripción completa en `docs/system-description.md`.

## Estructura del proyecto

```
.
├── docs/
│   ├── threat-model.md               # TU ENTREGA — crear
│   ├── system-description.md         # Descripción del sistema — PROVISTO
│   └── templates/
│       ├── threat-model-template.md  # Plantilla con secciones — PROVISTO
│       └── dread-scoring-guide.md    # Guía de scoring DREAD — PROVISTO
└── README.md
```

## Instrucciones

### 1. Crea el Data Flow Diagram (DFD)

Usa una herramienta visual: [Miro](https://miro.com), [Excalidraw](https://excalidraw.com), [Draw.io](https://drawio.com), o [Lucidchart](https://lucid.app).

El DFD debe incluir:
- Los 10 componentes del sistema como nodos
- Los flujos de datos entre componentes como flechas etiquetadas
- Las **trust boundaries** claramente delimitadas (líneas punteadas):
  - Zona externa (Browser, SendGrid, Twilio)
  - Zona DMZ (Web Application)
  - Zona interna (API Gateway, servicios, bases de datos)

Guarda el enlace al diagrama para incluirlo en `docs/threat-model.md`.

### 2. Identifica las amenazas STRIDE

Para cada categoría STRIDE, identifica al menos 1 amenaza en el sistema. Usa la plantilla en `docs/templates/threat-model-template.md`.

Para cada amenaza documenta:
- Nombre y descripción
- Componente afectado
- Categoría STRIDE
- Score DREAD (ver guía)
- Mitigación propuesta

### 3. Aplica scoring DREAD

Puntúa cada amenaza con los 5 factores DREAD (1–10 cada uno):
- **D**amage — ¿qué daño causa si se explota?
- **R**eproducibility — ¿qué tan fácil es reproducirlo?
- **E**xploitability — ¿qué nivel técnico requiere?
- **A**ffected users — ¿cuántos usuarios impacta?
- **D**iscoverability — ¿qué tan fácil es descubrir la vulnerabilidad?

Score final = promedio de los 5 factores.

### 4. Propone mitigaciones

Por cada amenaza, propone una mitigación concreta. Ejemplo:
- Amenaza: suplantación de identidad → Mitigación: implementar MFA obligatorio
- Amenaza: fuerza bruta en login → Mitigación: rate limiting + bloqueo temporal tras 5 intentos

### 5. Completa `docs/threat-model.md`

Copia la plantilla de `docs/templates/threat-model-template.md` a `docs/threat-model.md` y complétala con todas las secciones:
- Alcance
- DFD (enlace al diagrama)
- Trust Boundaries
- Amenazas STRIDE (≥ 1 por categoría)
- Scoring summary
- Mitigaciones

### 6. Abre el Pull Request

```bash
git checkout -b feat/threat-model-stride
git add docs/
git commit -m "docs: add STRIDE threat model for online banking system"
git push origin feat/threat-model-stride
```

Abre un PR hacia `main` con una descripción de ≥ 120 caracteres explicando las decisiones del modelo (qué amenazas priorizaste y por qué).

## Criterios de evaluación

### Evaluación automática (40%)

| Métrica | Peso | Umbral |
|---|---|---|
| Completitud documental | 15% | ≥ 6 de 7 secciones requeridas presentes |
| Amenazas STRIDE | 15% | Las 6 categorías STRIDE documentadas |
| Calidad del PR | 10% | Descripción ≥ 120 caracteres |

### Revisión docente (60%)

| Criterio | Requerido |
|---|---|
| El DFD identifica todos los trust boundaries | Sí |
| Se enumera ≥ 1 amenaza por cada categoría STRIDE | Sí |
| Cada amenaza tiene puntaje DREAD | Sí |
| Cada amenaza se mapea a una mitigación concreta | Sí |
| Las mitigaciones tienen análisis costo/beneficio | No (opcional) |

## Recursos

- [STRIDE Threat Modeling — Microsoft](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats)
- [OWASP Threat Modeling](https://owasp.org/www-community/Threat_Modeling)
- [DREAD Risk Assessment Model](https://en.wikipedia.org/wiki/DREAD_%28risk_assessment_model%29)
- [Draw.io — diagramas gratuitos](https://app.diagrams.net/)
- [Excalidraw — diagramas colaborativos](https://excalidraw.com/)
