# Métrica de 0 a 10 — Índice IUX

**Autora:** Fatma Erguibi · **Fase 01 → Fase 03** · **Fecha:** diciembre de 2026

Esta métrica convierte los estándares de la Fase 01 ([`criterio-de-seleccion.md`](criterio-de-seleccion.md))
en **una nota de 0 a 10** para cada web auditada. Es la nota que el UX-Auditor publica en su informe.

**Referentes en los que se basa** (ver fichas en [`fichas/`](fichas/)):
ISO 9241-11 (definición de usabilidad: efectividad, eficiencia y satisfacción — ficha 03),
10 heurísticas de Nielsen (ficha 01), severidad de Nielsen 0–4 (ficha 02) e
instrumentos de percepción como SUS (ficha 16).

---

## 1. Estructura: 8 dimensiones con peso

| Dimensión | Peso | Qué evalúa (referente de la Fase 01) |
|---|---:|---|
| D1 Accesibilidad | 25 % | Contraste, texto alternativo, teclado, foco (WCAG 2.2 — ficha 18, *frontera: se cita*) |
| D2 Usabilidad e interacción | 15 % | Heurísticas de Nielsen H1–H10 (ficha 01), ISO 9241-110 (ficha 04) |
| D3 Rendimiento | 15 % | ISO/IEC 25010 eficiencia de desempeño (ficha 06) |
| D4 Diseño visual y contenido | 10 % | Legibilidad, Plain Language (ficha 14) |
| D5 Formularios | 10 % | Prevención de errores H5/H9 (ficha 01), Baymard (ficha 12) |
| D6 Navegación | 10 % | Arquitectura de la información (ficha 13) |
| D7 Satisfacción | 5 % | SUS u otros instrumentos validados (ficha 16) |
| D8 Ética, privacidad y sostenibilidad | 10 % | Patrones oscuros, DSA/OECD (ficha 17) |
| **Total** | **100 %** | |

## 2. Reglas de puntuación

1. **Cada regla tiene una gravedad** que fija su peso: **Crítica = 4, Alta = 3, Media = 2, Baja = 1**
   (escala de severidad de Nielsen, ficha 02).
2. **Cada regla se valora:** Cumple = **1** · Parcial = **0,5** · No cumple = **0**
   (las métricas continuas, como la velocidad, usan una escala 0–1).
3. **Nota de cada dimensión:**

   ```
   Nota_dimensión = 10 × Σ(peso_regla × resultado_regla) / Σ peso_regla
   ```

4. **Índice IUX (0–10):** media ponderada de las dimensiones con sus pesos (25 %, 15 %…).
   Si una dimensión no tiene datos (p. ej. D7 sin prueba con usuarios), **su peso se reparte
   proporcionalmente** entre las que sí tienen datos.
5. **Techos (modo estricto):**

   | Situación | Nota máxima |
   |---|---:|
   | Alguna regla **crítica** incumplida | **4,9** |
   | Alguna regla **alta** de accesibilidad incumplida | **6,9** |
   | Falta el cuestionario experto o la cobertura es < 90 % | **8,9** |

6. **Niveles:** 9–10 Excelente · 7–8,9 Buena · 5–6,9 Aceptable · 3–4,9 Deficiente · 0–2,9 Crítica.

## 3. Ejemplo de cálculo completo (web ficticia «TiendaEjemplo»)

### Paso A — Reglas de una dimensión (D1 Accesibilidad)

| Regla | Gravedad (peso) | Resultado | peso × resultado |
|---|---|---|---:|
| Contraste de texto | Crítica (4) | No cumple (0) | 4 × 0 = **0** |
| Texto alternativo en imágenes | Alta (3) | Cumple (1) | 3 × 1 = **3** |
| Navegación y foco por teclado | Media (2) | Parcial (0,5) | 2 × 0,5 = **1** |
| Ayuda contextual | Baja (1) | Cumple (1) | 1 × 1 = **1** |
| **Σ** | **10** | | **5** |

```
Nota D1 = 10 × 5 / 10 = 5,0
```

### Paso B — Notas de las demás dimensiones (ya calculadas)

| Dimensión | Nota | Peso |
|---|---:|---:|
| D1 Accesibilidad | 5,0 | 25 |
| D2 Usabilidad | 8,0 | 15 |
| D3 Rendimiento | 7,5 | 15 |
| D4 Diseño y contenido | 8,5 | 10 |
| D5 Formularios | 7,0 | 10 |
| D6 Navegación | 9,0 | 10 |
| D7 Satisfacción | *sin datos* (no se hizo prueba con usuarios) | 5 → se reparte |
| D8 Ética y privacidad | 6,0 | 10 |

### Paso C — Media ponderada (sin D7: 95 de peso efectivo)

```
IUX = (5,0×25 + 8,0×15 + 7,5×15 + 8,5×10 + 7,0×10 + 9,0×10 + 6,0×10) / 95
    = (125 + 120 + 112,5 + 85 + 70 + 90 + 60) / 95
    = 662,5 / 95
    = 6,97
```

### Paso D — Aplicar techos y nivel

Como **hay una regla crítica incumplida** (contraste de texto, Paso A), el modo estricto limita
la nota a **4,9**:

```
IUX final = min(6,97 ; 4,9) = 4,9  →  nivel DEFICIENTE (3–4,9)
```

**Interpretación:** la web tiene buenos resultados en navegación y diseño, pero el techo crítico
de accesibilidad (contraste) la deja en «Deficiente» hasta corregir esa regla. Prioridad: arreglar
el contraste (P1), no mejorar la navegación (ya está en 9,0).

## 4. Trazabilidad (cada número sale de un referente)

| Elemento de la métrica | Referente (Fase 01) |
|---|---|
| Efectividad, eficiencia y satisfacción como objeto de medida | ISO 9241-11 (ficha 03) |
| Pesos Crítica/Alta/Media/Baja = 4/3/2/1 | Severidad de Nielsen (ficha 02) |
| Reglas que se traducen en «cumple / parcial / no cumple» | 10 heurísticas de Nielsen (ficha 01) |
| Umbrales de rendimiento y calidad | ISO/IEC 25010 (ficha 06) |
| Dimensión D7 y nivel de la nota | SUS, media ≈ 68 (ficha 16) |
| Dimensión D8 | DSA / patrones oscuros (ficha 17) |
| Dimensión D1 | WCAG 2.2 (ficha 18 — *frontera: se cita como contexto*) |

Sin esta cita a un referente, el número no entra en la métrica (principio de trazabilidad de
[`criterio-de-seleccion.md`](criterio-de-seleccion.md)).

---
*Fuente de la fórmula y de los techos: `GUIA_DE_USO.md`, sección 10 «Cómo se calcula la nota»
del UX-Auditor. Ejemplo ilustrativo: los valores de los pasos B–D son datos de ejemplo para
demostrar el cálculo, no una auditoría real.*
