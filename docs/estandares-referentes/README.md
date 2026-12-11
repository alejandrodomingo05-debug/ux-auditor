# Estándares y referentes (Fase 01)

**Autora:** Fatma Erguibi (GitHub: [fatmaerm](https://github.com/fatmaerm)) · **Fecha:** diciembre de 2026

Carpeta con la parte de **estándares y referentes** del UX-Auditor: qué referentes usamos, por qué
se eligen, con qué fuente y cómo se convierten en una nota de 0 a 10.

## Índice

| Archivo | Qué contiene |
|---|---|
| [`criterio-de-seleccion.md`](criterio-de-seleccion.md) | Frontera de alcance (UX / UI / WCAG), criterios de inclusión y exclusión, tabla de decisión (USAR / FRONTERA / DESCARTAR) y trazabilidad hacia la métrica |
| [`metrica-iux-0-10.md`](metrica-iux-0-10.md) | **Métrica de 0 a 10 (Índice IUX)**: fórmula, pesos, techos, niveles y **ejemplo de cálculo completo paso a paso** |
| [`fichas/`](fichas/) | **18 fichas de referentes**, una por referente, con organismo, versión, **fuente primaria (URL)**, fecha de consulta, decisión y qué aporta al auditor |

## Las 18 fichas (fichas/)

| # | Ficha | Decisión |
|---|---|---|
| 01 | [10 heurísticas de Nielsen](fichas/01-nielsen-10-heuristicas.md) | USAR |
| 02 | [Severidad de Nielsen (0–4)](fichas/02-nielsen-severidad.md) | USAR |
| 03 | [ISO 9241-11 (usabilidad)](fichas/03-iso-9241-11.md) | USAR |
| 04 | [ISO 9241-110 (principios de interacción)](fichas/04-iso-9241-110.md) | USAR |
| 05 | [ISO 9241-210 (diseño centrado en el humano)](fichas/05-iso-9241-210.md) | USAR |
| 06 | [ISO/IEC 25010 (calidad de producto)](fichas/06-iso-iec-25010.md) | USAR |
| 07 | [ISO/IEC 25040 (proceso de evaluación)](fichas/07-iso-iec-25040.md) | USAR |
| 08 | [Tognazzini — First Principles](fichas/08-tognazzini-first-principles.md) | USAR |
| 09 | [Cognitive Walkthrough](fichas/09-cognitive-walkthrough.md) | USAR |
| 10 | [GOMS / KLM](fichas/10-goms-klm.md) | USAR |
| 11 | [Laws of UX](fichas/11-laws-of-ux.md) | USAR |
| 12 | [Baymard Institute](fichas/12-baymard.md) | USAR |
| 13 | [Arquitectura de la información](fichas/13-arquitectura-de-informacion.md) | USAR |
| 14 | [Plain Language / UX Writing](fichas/14-plain-language-ux-writing.md) | USAR |
| 15 | [Test de usabilidad (N = 5)](fichas/15-test-de-usabilidad.md) | USAR |
| 16 | [Instrumentos de percepción (SUS, SUPR-Q…)](fichas/16-instrumentos-de-percepcion.md) | USAR |
| 17 | [Ética y patrones oscuros (DSA, OECD)](fichas/17-etica-patrones-oscuros.md) | USAR |
| 18 | [Referentes de frontera (WCAG, Gestalt)](fichas/18-referentes-de-frontera.md) | FRONTERA (se citan, no puntúan) |

## Quién ha hecho qué

- **Fatma Erguibi (esta parte):** estándares y referentes (Fase 01) — las 18 fichas con su fuente
  oficial, el criterio de selección y la métrica de 0 a 10 con su ejemplo de cálculo.
- **El resto del equipo:** el código del auditor (`ux-auditor (2).zip`), la guía de uso
  (`GUIA_DE_USO.md`), el README principal y la memoria del trabajo (`Trabajo_Equipo_UX.docx`).

## Cómo se comprueba que esto está bien hecho

1. Cada ficha enlaza a su **fuente primaria** (URL del organismo emisor) con fecha de consulta.
2. El criterio de selección explica **por qué** cada referente entra o no en la métrica.
3. La métrica es **reproducible**: con la fórmula y un ejemplo de cálculo cualquiera puede
   recalcular la nota a mano (ver `metrica-iux-0-10.md`, «Ejemplo de cálculo»).

> Nota: las mismas fichas están también en [`recursos/`](../../recursos/) (carpeta del repo). Esta
> carpeta `docs/estandares-referentes/` reúne la entrega completa de la Fase 01 en un solo lugar.
