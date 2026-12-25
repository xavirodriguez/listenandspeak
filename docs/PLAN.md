# Implementation Plan — Professional Language Shadowing (MVP)

- **Estado:** Ready for execution (Phase 0 first)
- **Versión:** 0.1
- **Última actualización:** 2026-12-25
- **Documentos de referencia:** `PRODUCT.md`, `REQUIREMENTS.md`, `DECISIONS.md`

---

## 1. Resumen del MVP y restricciones no negociables

### Alcance del piloto
- **Idioma y profesión:** Francés para Tecnología (`DEC-028`), con ejercicios de 40–60 segundos (`DEC-003`).
- **Nivel MCER inicial:** por confirmar entre B1 o bloque B1–B2 al preparar los primeros 10–15 ejercicios.
- **Plataforma objetivo:** Android Chrome (`DEC-029`). Otros navegadores conservan el flujo completo con degradación segura a avance manual (`FR-046`).
- **Stack técnico (`DEC-027`):** SPA/PWA estática con Vite + React + TypeScript, catálogo JSON y audios pregenerados en estático/CDN. Función serverless/Edge ligera *únicamente* si el motor ASR remoto elegido requiere emitir tokens efímeros o actuar de proxy (`NFR-005`).
- **Persistencia y privacidad (`DEC-025`, `DEC-026`):** *local-first* sin login obligatorio (IndexedDB/Dexie detrás de `ProgressRepository`), cero almacenamiento de audio del usuario y botón para borrar datos locales.
- **Operación editorial (`DEC-030`):** *Content-as-Code* en Git (JSON versionados + validación CLI + revisión humana), sin CMS en el MVP.

### Exclusiones estrictas (Out of Scope)
No implementar en ningún caso durante el MVP:
- Puntuación, nota o diagnóstico de pronunciación, fonética o acento (`DEC-002`, `AI-001`).
- Gamificación infantil (confeti, puntos, rachas punitivas, rankings, mascotas) (`DEC-020`).
- Tutor generativo de conversación libre, traducción simultánea o transcripción de archivos arbitrarios (`DEC-023`, sección 6 de `DECISIONS.md`).
- Importación de PDF/EPUB, exportación MP3/WAV/SRT/VTT, Google Drive, Daily Picks de Wikipedia o System Design.
- CMS propio o base de datos/autenticación remota obligatoria.

---

## 2. Arquitectura objetivo

```mermaid
flowchart LR
  UI["UI Mobile-First (React + TS)"] --> Player["Reproductor 3 Fases"]
  UI --> Repo["ProgressRepository (Dexie / IndexedDB)"]
  Player --> Audio["AudioPlayer + Caché Local"]
  Player --> Match["wordMatch (Reglas por idioma: FR)"]
  Player --> ASR["AsrProvider (Interfaz desacoplada)"]
  ASR --> Remote["Streaming WebSocket (vía Serverless Token/Proxy)"]
  ASR --> WebSpeech["Web Speech API (Alternativa Spike)"]
  Catalog["Catálogo JSON + Audios MP3 (Estático / CDN)"] --> UI
  Git["Pipeline Editorial Git + CLI Validador + Gemini TTS"] --> Catalog
```

---

## 3. Fases de ejecución

### Fase 0 — Spike técnico de ASR y Audio en Android Chrome (Go / No-Go)

**Objetivo:** validar el riesgo principal del producto (`OPEN-001`, `OPEN-003`, `AC-015`, `AC-016`) antes de construir la UI completa.

1. Definir la interfaz `AsrProvider` con eventos explícitos: `partial`, `final`, `empty`, `error`, `unavailable` (`AI-004`, `DEC-011`).
2. Implementar la máquina de estados del micrófono para `SCR-011`: `idle` → `requesting_permission` → `initializing` → `listening` → `paused` / `stopped` / `denied` / `unsupported` / `error` (`FR-041`).
3. Construir un prototipo mínimo (una sola pantalla de prueba) para probar en **Android Chrome físico**:
   - Opción A: Streaming remoto por WebSocket (con endpoint mínimo de token/proxy si aplica).
   - Opción B: `Web Speech API` del navegador.
   - *(Whisper local queda descartado como motor en vivo en móvil por `DEC-012`.)*
4. Medir sobre un corpus corto de frases en francés (con pausas y ritmo natural) frente al benchmark `DEC-031`:
   - Latencia de resaltado: `p50 ≤ 500–800 ms`, `p95 ≤ 1.5 s` (`NFR-001`).
   - Falsos positivos: `< 5–8 %`; falsos negativos: `< 20–25 %` (`NFR-002`).
   - Estabilidad de parciales: regla de confirmación tras 2 parciales consecutivos o `final` (`OPEN-003`).
   - Aislamiento audio/micrófono: verificar que el audio de referencia se detiene antes de abrir el micrófono (`FR-049`, `AC-016`).
5. **Criterio de salida:** elegir motor ASR ganador, documentar su política de no retención de audio (`OPEN-006`) y actualizar `DEC-011` y `OPEN-001` en `DECISIONS.md` y `REQUIREMENTS.md`.

---

### Fase 1 — Contrato de datos, Pipeline Editorial y Motor de Matching

**Objetivo:** establecer los contratos de contenido y la lógica lingüística con tests antes de construir las pantallas.

1. **Esquema de dominio (TypeScript + JSON Schema):**
   - Modelar `Language`, `Profession`, `CefrLevel`, `Theme`, `ContentItem`, `Segment`, `Word`, `GlossaryEntry`, `UserProgress` y `UserSegmentProgress` (sección 6.1 de `REQUIREMENTS.md`).
   - Cerrar `CNT-005` y `OPEN-011`: audio y marcas temporales referenciados **por segmento** (y pista completa opcional para Listening/Reading) con identificador/versión de audio estable.
2. **Pipeline editorial *Content-as-Code* (`DEC-030`):**
   - Crear estructura de directorio para contenido en Git (p. ej. `content/fr/tech/...`).
   - Implementar script CLI de validación (`CNT-008`, `NFR-015`) que falle si faltan campos obligatorios, archivos de audio, timestamps coherentes, duración fuera de rango o enlaces de glosario inválidos.
3. **Audio y contenido semilla (`DEC-015`, `OPEN-009`):**
   - Probar muestras de francés tecnológico con Gemini TTS (frente a alternativa si procede) y definir generación por segmento + cálculo de timestamps en *build time*.
   - Preparar y revisar manualmente **2–3 ejercicios semilla** (40–60 s, segmentos de **6–14 palabras**) para desarrollar la UI sobre datos reales; ampliar después a 10–15 ejercicios.
4. **Motor de matching por idioma (`DEC-017`, `AC-014`, `NFR-014`):**
   - Adaptar y aislar las reglas de `wordMatch.ts` (de `shadowingfr`) para francés tecnológico (elisiones `l'`, `d'`, `qu'`, acentos diacríticos, anglicismos tech, puntuación).
   - Implementar alineación local monótona y estado *sticky* (una palabra confirmada no vuelve a neutral en el mismo intento).
   - Parametrizar el umbral inicial del `70 %` (`BR-010`, `DEC-006`).
   - Cubrir con tests unitarios de regresión (`AC-014`, `NFR-014`).

---

### Fase 2 — Núcleo del Reproductor Inmersivo (`SCR-005` a `SCR-011`)

**Objetivo:** implementar la experiencia central **Listening → Read & Understand → Speak → Cierre**.

1. **`SCR-005` — Marco del reproductor:**
   - Modo inmersivo sin navegación global (`DEC-018`), indicador de fase (`1/3`, `2/3`, `3/3`), cabecera consistente y acción de volver/cerrar que detiene audio y captura de forma segura (`FR-026`, `AC-012`).
   - Respetar *safe areas* móviles y mantener controles fuera de zonas desplazables (`UX-011`).
2. **`SCR-006` — Listening (`1/3`):**
   - Reproducción explícita tras acción del usuario, play/pause, progreso y transcripción secundaria legible (`FR-022`).
3. **`SCR-007` — Read & Understand (`2/3`) + `SCR-010` — Glosario contextual:**
   - Transcripción sincronizada con el audio y control de velocidad (`FR-023`, `FR-024`, `AC-005`).
   - Palabras con glosario distinguidas sutilmente; palabras sin glosario no interactivas (`FR-030`, `FR-033`).
   - *Bottom sheet* de glosario que preserva la posición de lectura y devuelve el foco al cerrarse (`FR-028`, `AC-006`).
4. **`SCR-008` — Speak / Shadowing (`3/3`) + `SCR-011` — Permisos y estados de micrófono:**
   - Una única representación de la frase dividida en `WordToken` (`SCR-008`), sin duplicar el texto.
   - Aviso de privacidad claro antes de pedir permiso (`SCR-011`, `DEC-026`) y estados reales de captura (`FR-041`).
   - Resaltado positivo en vivo (`AC-007`), palabras no reconocidas en neutral sin rojo ni mensajes punitivos (`FR-045`, `AC-008`, `UX-006`).
   - Botón **Continuar** siempre disponible (`FR-046`, `DEC-007`, `AC-009`), sin autoavance por defecto (`DEC-019`).
   - Detener audio de referencia antes de abrir el micrófono (`FR-049`, `AC-016`).
5. **`SCR-009` — Cierre de práctica:**
   - Mostrar únicamente métricas medidas: frases completadas/total, duración total y tiempo de voz detectada si se midió (`FR-053`, `FR-055`, `AC-011`), en tono sobrio sin confeti.

---

### Fase 3 — Onboarding, Catálogo, Persistencia Local y PWA (`SCR-001` a `SCR-004`, `SCR-012`)

**Objetivo:** completar el flujo de entrada, descubrimiento y seguimiento *local-first*.

1. **Persistencia local (`DEC-025`):**
   - Implementar `ProgressRepository` sobre IndexedDB/Dexie (`UserProgress`, `UserSegmentProgress`, preferencias y sesiones sin sobrescribir intentos previos `BR-015`).
   - Caché local de audios abiertos y botón para borrar datos locales (`DEC-026`).
2. **Onboarding (`SCR-001` a `SCR-003`):**
   - Bienvenida, selección de idioma/profesión/nivel MCER (validación de campos completos `AC-001`) y pantalla de ruta preparada con posibilidad de cambiar preferencias (`FR-005`).
3. **Inicio, Catálogo y Estados (`SCR-004`, `SCR-012`):**
   - Resumen semanal basado exclusivamente en actividad real medida (`FR-054`), ruta formativa sobria (`DEC-020`) y catálogo filtrado solo por `status: "published"` (`FR-011`, `AC-002`).
   - Estados de carga, vacío explicativo (con acceso a cambiar filtros), error recuperable y sin conexión (`FR-015`, `FR-016`, `AC-003`).
4. **PWA y Offline (`UX-001`, `NFR-013`):**
   - Configurar manifest e iconos PWA y comportamiento offline honesto (ejercicios cacheados + progreso disponibles; si el ASR remoto no tiene red, aviso claro y avance manual).

---

### Fase 4 — Verificación integral, Accesibilidad y Salida a Piloto

1. **Tests automatizados:**
   - Unitarios: `wordMatch` francés (`AC-014`), máquina de estados del micrófono, cálculo de progreso/métricas (`BR-015`), validador CLI de contenido (`NFR-015`).
   - Integración / E2E (Playwright en viewport móvil): flujo `SCR-001` → `SCR-009` cubriendo `AC-001`..`AC-013`.
2. **Accesibilidad y móvil (`UX-001`..`UX-013`, `NFR-010`):**
   - Contraste de tokens, zonas táctiles ≥ 44×44 px, navegación por teclado, `prefers-reduced-motion`, aumento de fuente sin recorte ni scroll horizontal (`AC-013`).
   - Estrategia de anuncios agrupados para lectores de pantalla (`UX-009`) sin interrumpir por cada palabra.
3. **Validación manual en Android Chrome físico:**
   - Probar el flujo completo, permiso denegado (`AC-010`), interrupción/recuperación (`AC-012`), corte de red y calibración del umbral del 70 % con grabaciones reales (`OPEN-005`).

---

## 4. Guía de trabajo con Antigravity en el nuevo repositorio

1. **Trabajar fase a fase:** ejecutar cada fase en una sesión enfocada (usando `/plan` para cambios grandes y `/browser` para verificar el layout móvil de cada pantalla).
2. **Regla recomendada para `.agents/rules/product-contract.md`** al crear el repositorio de código:

```markdown
---
description: Contrato de producto, alcance y criterios de aceptación del MVP
---

Antes de diseñar o implementar cualquier pantalla, módulo o endpoint en este repositorio:
1. Lee `docs/PRODUCT.md`, `docs/REQUIREMENTS.md`, `docs/DECISIONS.md` y `docs/PLAN.md`.
2. Verifica el `SCR-XXX`, los `FR`/`BR` y los `AC-XXX` asociados a la tarea.
3. Respeta las exclusiones del MVP: no añadas evaluación de pronunciación/acento, gamificación infantil, CMS propio ni funciones de repos previos marcadas como Out.
4. No afirmes capacidades de privacidad, latencia o soporte de navegadores no verificadas empíricamente.
5. Mantén `wordMatch` desacoplado por idioma y respaldado por tests de regresión.
```
