# Guía de Scoring DREAD

DREAD es un modelo de evaluación de riesgos que permite priorizar amenazas de seguridad de forma cuantitativa. Cada amenaza se puntúa en 5 factores (1–10), y el score final es el promedio.

**Score final = (D + R + E + A + D) / 5**

| Rango | Prioridad |
|-------|-----------|
| 7–10  | **Alta** — mitigar urgentemente |
| 4–6   | **Media** — planificar mitigación |
| 1–3   | **Baja** — monitorear |

---

## Los 5 factores

### D — Damage (Daño potencial)

¿Qué tan grave sería el impacto si la amenaza se explota exitosamente?

| Score | Descripción |
|-------|-------------|
| 1     | Sin impacto o impacto mínimo |
| 5     | Pérdida de datos de algunos usuarios o interrupción parcial |
| 10    | Pérdida total de datos, daño financiero catastrófico, riesgo de vida |

**En banca:** Acceso a datos de una cuenta = 5; Transferencias fraudulentas masivas = 9–10.

---

### R — Reproducibility (Reproducibilidad)

¿Qué tan fácil es reproducir el ataque de manera consistente?

| Score | Descripción |
|-------|-------------|
| 1     | Muy difícil — requiere condiciones muy específicas o es no determinístico |
| 5     | Reproducible con cierto esfuerzo o conocimiento específico |
| 10    | Completamente reproducible — cualquier momento, sin restricciones |

**En banca:** Vulnerabilidad explotable solo durante mantenimiento = 2; endpoint sin autenticación = 10.

---

### E — Exploitability (Explotabilidad)

¿Qué nivel técnico requiere explotar esta vulnerabilidad?

| Score | Descripción |
|-------|-------------|
| 1     | Requiere conocimiento avanzado, acceso físico, o herramientas especiales |
| 5     | Requiere conocimiento técnico moderado y herramientas disponibles |
| 10    | Explotable por cualquier persona con un navegador o herramienta básica |

**En banca:** Vulnerabilidad que requiere acceso a la red interna = 3; formulario de login sin rate limiting = 8.

---

### A — Affected Users (Usuarios afectados)

¿Qué proporción de usuarios se verían afectados?

| Score | Descripción |
|-------|-------------|
| 1     | Un único usuario o un subconjunto muy pequeño |
| 5     | Un grupo de usuarios (e.g., todos los de una región) |
| 10    | Todos los usuarios del sistema |

**En banca:** Ataque dirigido a una cuenta específica = 1; vulnerabilidad en el login = 10.

---

### D — Discoverability (Descubribilidad)

¿Qué tan fácil es para un atacante descubrir esta vulnerabilidad?

| Score | Descripción |
|-------|-------------|
| 1     | Muy difícil de descubrir — requiere acceso al código fuente o conocimiento interno |
| 5     | Descubrible con herramientas de análisis estándar o fuzzing |
| 10    | Inmediatamente visible — aparece en la documentación pública o es trivial de detectar |

**En banca:** Vulnerabilidad en lógica interna de negocio = 2; endpoint documentado sin autenticación = 9.

---

## Ejemplo completo: Ataque de fuerza bruta en login

**Amenaza:** Un atacante automatiza intentos de login para adivinar contraseñas de usuarios.

| Factor | Score | Justificación |
|--------|-------|--------------|
| Damage | 7 | Acceso completo a la cuenta del usuario comprometido |
| Reproducibility | 9 | Completamente automatizable con herramientas como Hydra o Burp Suite |
| Exploitability | 8 | Solo requiere herramientas básicas de pentesting y conexión a internet |
| Affected users | 6 | Puede afectar múltiples usuarios si se hace a escala |
| Discoverability | 8 | El endpoint de login es público y obvio |

**Score DREAD = (7 + 9 + 8 + 6 + 8) / 5 = 7.6 → Prioridad: Alta**

**Mitigación propuesta:** Rate limiting (máx. 5 intentos/min por IP) + bloqueo temporal de cuenta tras 5 intentos fallidos consecutivos.

---

## Alternativa: CVSS

Si prefieres usar [CVSS (Common Vulnerability Scoring System)](https://www.first.org/cvss/calculator/3.1), también es aceptado. CVSS es el estándar de la industria para CVEs publicados.

Puedes usar la calculadora oficial: [https://www.first.org/cvss/calculator/3.1](https://www.first.org/cvss/calculator/3.1)

Para este taller, DREAD es suficiente y más intuitivo para amenazas de diseño.
