# Decision Log — Professional Language Shadowing

- **Estado:** registro consolidado; varias decisiones requieren validación.
- **Versión:** 0.2
- **Última actualización:** 2026-12-25
- **Objetivo:** mantener una única referencia de decisiones de producto y tecnología para el nuevo repositorio.

## 1. Convención de estados

- **Accepted:** decisión aprobada.
- **Provisional:** dirección acordada, pendiente de pruebas o calibración.
- **Proposed:** propuesta que todavía requiere aprobación.
- **Open:** decisión pendiente.
- **Rejected:** alternativa descartada para el alcance indicado.

Una implementación anterior demuestra que una solución se utilizó, pero no que sea la opción correcta para el nuevo producto.

## 2. Decisiones de producto

### DEC-001 — Priorizar el hábito de práctica oral

- **Estado:** Accepted
- **Decisión:** el objetivo principal es ayudar al alumno a crear el hábito de hablar en voz alta de forma frecuente.
- **Consecuencia:** priorizar activación, sesiones breves y continuidad frente a evaluación.

### DEC-002 — No evaluar pronunciación

- **Estado:** Accepted
- **Decisión:** el reconocimiento de voz sirve para confirmar progreso y apoyar la interacción; no debe puntuar pronunciación, acento ni fonética.
- **Consecuencia:** no mostrar notas fonéticas ni feedback visual punitivo.

### DEC-003 — Ejercicios cortos de 40–60 segundos

- **Estado:** Provisional
- **Decisión:** utilizar 40–60 segundos como duración objetivo de cada ejercicio del MVP.
- **Consecuencia:** los contenidos deben diseñarse como microejercicios y no copiar la longitud de los pasajes largos de `shadowingfr`.
- **Pendiente:** probar si esta duración ofrece suficiente contexto para situaciones profesionales.

### DEC-004 — Flujo de tres fases

- **Estado:** Accepted
- **Decisión:** Listening → Read & Understand → Speak / Shadowing.
- **Consecuencia:** cada ejercicio necesita audio, transcripción, segmentos ordenados, sincronización y glosario opcional.

### DEC-005 — Feedback positivo y honesto

- **Estado:** Accepted
- **Decisión:** las palabras reconocidas pueden resaltarse de forma positiva; las no reconocidas o inciertas permanecen neutrales. No se debe fabricar reconocimiento para evitar frustración.
- **Consecuencia:** el matching debe equilibrar tolerancia y precisión; un falso positivo puede dañar la confianza del usuario.

### DEC-006 — Umbral inicial del 70 %

- **Estado:** Provisional
- **Decisión:** utilizar aproximadamente un 70 % de palabras reconocidas como hipótesis inicial para completar un segmento.
- **Pendiente:** calibrar por idioma, longitud, tipo de ejercicio y comportamiento real del reconocimiento. Definir si se contabilizan todas las palabras o solo tokens elegibles.

### DEC-007 — Mantener «Continuar» siempre disponible

- **Estado:** Accepted
- **Decisión:** el usuario puede avanzar aunque no alcance el umbral, aunque haya silencio o no haya ASR.
- **Consecuencia:** reconocimiento no puede ser una condición para continuar.

### DEC-008 — Crear un repositorio nuevo

- **Estado:** Accepted
- **Decisión:** desarrollar la nueva aplicación en un repositorio independiente. Los repositorios `shadowingfr`, `transcription` y `auraread` son referencias de producto y tecnología, no bases que se fusionarán completas.
- **Consecuencia:** definir contratos y arquitectura propios; reutilizar código solo tras revisar licencias, dependencias, pruebas, compatibilidad, generalización lingüística y coste de mantenimiento.

### DEC-009 — `shadowingfr` como principal referencia de dominio

- **Estado:** Accepted
- **Decisión:** utilizar `shadowingfr` como principal fuente de conocimiento sobre sesiones, práctica por segmentos, matching, historial y persistencia.
- **Consecuencia:** no copiar directamente su flujo actual; su experiencia y modelo están centrados en francés, texto libre y ejercicios más largos.

### DEC-010 — Separar el producto del pipeline editorial

- **Estado:** Proposed
- **Decisión propuesta:** mantener la experiencia del alumno separada de las herramientas internas que importan, editan, segmentan, sintetizan y publican contenido.
- **Consecuencia:** el MVP puede utilizar contenido preparado previamente; no requiere un CMS propio ni un generador de contenido dentro de la app.
- **Pendiente:** confirmar el flujo editorial manual mínimo y quién será responsable de publicar.

## 3. Decisiones de IA, voz y audio

### DEC-011 — Contrato `AsrProvider` y spike en Android Chrome para elegir motor

- **Estado:** Provisional
- **Contexto:** los proyectos anteriores contienen VAD, Whisper local, WebGPU/WASM y procesamiento por fragmentos. El feedback palabra a palabra en tiempo real no está demostrado todavía en producción.
- **Decisión:** desacoplar el reconocimiento detrás de una interfaz `AsrProvider` (`partial`, `final`, `error`, `unavailable`) y realizar un spike comparativo en **Android Chrome** entre **streaming remoto por WebSocket** y **Web Speech API**. Whisper local queda descartado como motor principal en vivo en móvil, manteniéndose solo como posible referencia/fallback por segmento.
- **Consecuencia:** la arquitectura permite cambiar de motor ASR sin rediseñar la experiencia ni el dominio.
- **Pendiente:** ejecutar el spike en Android Chrome contra el benchmark definido (`DEC-031`).

### DEC-012 — Whisper puede servir para verificación por segmento, no como solución ya demostrada de feedback instantáneo

- **Estado:** Provisional
- **Evidencia:** `shadowingfr` utiliza VAD y luego invoca Whisper local para transcribir la intervención del usuario; el matching se calcula al cerrar la ventana de respuesta. `transcription` procesa voz segmentada mediante workers.
- **Decisión:** mantener Whisper como candidato para verificación posterior a cada frase, pero no afirmar que resuelve el resaltado en tiempo real mientras el usuario habla.
- **Pendiente:** medir latencia, estabilidad y consumo de recursos.

### DEC-013 — Evaluar reconocimiento local y remoto con criterios equivalentes

- **Estado:** Proposed
- **Decisión propuesta:** comparar opciones locales y servicios de navegador/nube en privacidad, precisión, latencia, coste, consumo, idiomas y compatibilidad.
- **Consecuencia:** no asumir que inferencia local siempre es mejor ni que un servicio remoto siempre ofrece menor latencia.

### DEC-014 — Vosk no está implementado en los repositorios auditados

- **Estado:** Open
- **Decisión:** conservar Vosk únicamente como alternativa de investigación; no considerarlo una dependencia existente ni una elección aprobada.

### DEC-015 — TTS en nube pregenerado por segmento

- **Estado:** Provisional
- **Evidencia:** `shadowingfr` y `auraread` utilizan Gemini TTS en servidor; `transcription` contiene opciones de TTS local como Kokoro, Piper, Pocket y Supertonic.
- **Decisión:** pregenerar el audio fuera de la app (en build/preparación editorial) **por segmento** utilizando un proveedor TTS comercial en nube (candidato principal: Gemini TTS, validado con muestras frente a alternativa), calculando los timestamps en *build time* cuando sea necesario.
- **Consecuencia:** audio consistente y natural desde el día 1, con posibilidad de corregir un segmento sin regenerar ni desincronizar el ejercicio completo.
- **Pendiente:** validar muestras de voz en francés para tecnología y confirmar proveedor definitivo.

### DEC-016 — El audio del ejercicio debe estar preparado antes de la práctica

- **Estado:** Provisional
- **Decisión:** el alumno debe iniciar un ejercicio publicado sin esperar a que se genere su audio.
- **Consecuencia:** TTS se considera principalmente una capacidad de preparación editorial en el MVP; el modo de generación se decidirá por separado.

### DEC-017 — Normalización y matching específicos por idioma

- **Estado:** Accepted
- **Decisión:** separar el algoritmo de matching de la presentación y permitir reglas lingüísticas por idioma.
- **Motivo:** `wordMatch.ts` ofrece una implementación útil para francés, pero no debe convertirse en una regla universal para todos los idiomas.

## 4. Decisiones UX/UI y de contenido

### DEC-018 — Reproductor inmersivo

- **Estado:** Proposed
- **Decisión propuesta:** ocultar navegación global durante Listening, Reading y Speaking, manteniendo volver/cerrar y los controles necesarios.

### DEC-019 — Sin autoavance por defecto

- **Estado:** Proposed
- **Decisión propuesta:** al completar el umbral, mostrar confirmación y permitir que el usuario pulse «Continuar»; no cambiar de frase automáticamente.
- **Motivo:** evitar interrumpir al usuario mientras termina de hablar o lee el feedback.

### DEC-020 — Ruta formativa, no mapa de videojuego

- **Estado:** Accepted
- **Decisión:** representar progreso como una ruta profesional sobria, con estados completado, recomendado y disponible.
- **Consecuencia:** sin bloqueo artificial, confeti, mascotas ni recompensas infantiles.

### DEC-021 — Catálogo estructurado por idioma, profesión y MCER

- **Estado:** Accepted
- **Decisión:** utilizar idioma, profesión y nivel MCER como dimensiones principales de filtrado; tema como dimensión complementaria.
- **Consecuencia:** el contenido debe tener identificadores estables y un ciclo editorial explícito.

### DEC-022 — Contenido inicial curado

- **Estado:** Proposed
- **Decisión propuesta:** comenzar con un conjunto pequeño de ejercicios revisados por personas, en lugar de depender de una generación automática o una cola dinámica de artículos.
- **Consecuencia:** validar primero calidad y relevancia del catálogo.

### DEC-023 — No adoptar el flujo Daily Picks de Wikipedia para el MVP

- **Estado:** Rejected para el MVP
- **Evidencia:** `shadowingfr` incluye candidatos de Wikipedia tecnológica, scoring de pasajes y cola diaria.
- **Motivo:** el nuevo producto requiere situaciones profesionales alineadas con profesión y MCER, no necesariamente pasajes enciclopédicos largos.
- **Posible revisión:** una herramienta editorial de descubrimiento de fuentes podría evaluarse más adelante.

## 5. Decisiones de datos, privacidad y persistencia

### DEC-024 — Modelo de contenido independiente de la tecnología

- **Estado:** Accepted
- **Decisión:** utilizar un modelo conceptual de `Language`, `Profession`, `CefrLevel`, `Theme`, `ContentItem`, `Segment`, `Word` y `GlossaryEntry`.
- **Consecuencia:** el CMS, base de datos y API se elegirán después; el modelo no obliga a Supabase, PostgreSQL, Payload, Directus ni Strapi.

### DEC-025 — Persistencia local-first sin login obligatorio en el MVP

- **Estado:** Accepted
- **Evidencia:** `shadowingfr` utiliza Dexie/IndexedDB, PWA y caché de audio; `transcription` y `auraread` también implementan cachés locales.
- **Decisión:** el MVP funciona *local-first* sin cuenta de usuario ni sincronización remota obligatoria. El progreso e historial se persisten en IndexedDB (Dexie) detrás de una interfaz `ProgressRepository`, con caché local de audio de los ejercicios abiertos.
- **Consecuencia:** onboarding sin fricción (< 20 s hasta practicar), soporte offline para ejercicios ya cargados y progreso, y migración limpia a sincronización remota en v2. Si el ASR elegido es remoto y no hay conexión, el sistema avisa y permite avance manual.

### DEC-026 — Minimización de datos de voz y transparencia

- **Estado:** Accepted
- **Decisión:** no almacenar grabaciones de voz del usuario ni en servidor ni de forma persistente en disco. Conservar únicamente métricas agregadas locales del intento (fecha, duración, tiempo de voz, palabras detectadas/total) y ofrecer una acción para borrar los datos locales.
- **Consecuencia:** antes de activar el micrófono (`SCR-011`), la app informa de forma literal si el audio se procesa en el navegador o se envía en tiempo real al proveedor ASR elegido, sin almacenamiento persistente. Si se usa ASR remoto, se verificará previamente que el proveedor no retiene ni entrena con el audio.

### DEC-027 — Arquitectura estática/PWA + CDN y serverless mínima opcional

- **Estado:** Accepted
- **Decisión:** construir el MVP como SPA/PWA estática (Vite + React + TypeScript) sirviendo el catálogo JSON y los audios pregenerados como activos estáticos/CDN. No montar base de datos ni CMS propio en el MVP.
- **Consecuencia:** coste e infraestructura mínimos. Solo se añadirá una función serverless/Edge ligera si el motor ASR remoto elegido requiere emitir tokens efímeros o actuar de proxy para proteger claves API (`NFR-005`). La migración a PostgreSQL/Supabase o CMS queda condicionada a necesidades futuras (sync multi-dispositivo o múltiples editores no técnicos).

### DEC-028 — Piloto inicial: Francés para Tecnología

- **Estado:** Accepted
- **Fecha:** 2026-12-25
- **Contexto:** se necesita acotar el primer catálogo curado para validar producto sin dispersar el esfuerzo editorial.
- **Decisión:** inaugurar el MVP con **Francés** orientado a situaciones profesionales de **Tecnología** (10–15 ejercicios iniciales de 40–60 s).
- **Consecuencia:** permite reutilizar y refinar las reglas lingüísticas francesas de `wordMatch.ts` con tests específicos, manteniendo la arquitectura preparada para añadir otros idiomas más adelante.

### DEC-029 — Plataforma objetivo del piloto: Android Chrome

- **Estado:** Accepted
- **Fecha:** 2026-12-25
- **Contexto:** validar la experiencia completa en un entorno móvil concreto antes de ampliar matriz de compatibilidad.
- **Decisión:** **Android Chrome** es la plataforma objetivo para todo el piloto (flujo completo y feedback ASR). Otros navegadores e iOS Safari quedan fuera del compromiso de soporte ASR en esta fase, manteniendo siempre la degradación segura a avance manual.
- **Consecuencia:** el spike de ASR y las pruebas de aceptación se centrarán en Android Chrome.

### DEC-030 — Operación editorial *Content-as-Code* en Git

- **Estado:** Accepted
- **Fecha:** 2026-12-25
- **Contexto:** el MVP requiere contenido curado y validado sin construir un CMS (`DEC-010`).
- **Decisión:** gestionar los ejercicios como archivos JSON versionados en Git, con asistencia opcional de IA solo para borradores y revisión humana obligatoria, validados automáticamente por un script CLI antes de publicar (`CNT-008`, `NFR-015`).

### DEC-031 — Benchmark ASR y reglas de estabilidad de matching

- **Estado:** Accepted
- **Fecha:** 2026-12-25
- **Contexto:** se necesitan criterios objetivos para elegir el motor ASR en el spike y calibrar el matching (`OPEN-001`, `OPEN-003`, `OPEN-005`).
- **Decisión:** evaluar el ASR en Android Chrome con un corpus corto de prueba exigiendo: latencia de resaltado p50 ≤ 500–800 ms (p95 ≤ 1.5 s), falsos positivos < 5–8 % y falsos negativos < 20–25 %. Aplicar en el matching: alineación local monótona, estado *sticky* (confirmación tras 2 parciales consecutivos o `final` sin revertir a neutral), reglas específicas para francés y segmentos de 6–14 palabras alrededor del umbral provisional del 70 %.

## 6. Capacidades heredadas expresamente fuera del MVP

- Traducción simultánea de voz y traducción de fragmentos.
- Transcripción de archivos arbitrarios de audio y vídeo.
- Importación de EPUB/PDF como flujo de aprendizaje del alumno.
- Exportación de audiolibros, MP3, WAV, SRT o VTT.
- Sincronización de biblioteca con Google Drive.
- Generación de ejercicios de System Design.
- Recomendación diaria basada en Wikipedia y scoring de pasajes.

Estas capacidades existen como referencias parciales en los proyectos anteriores, pero no forman parte de la propuesta de valor central del nuevo producto.

## 7. Próximas decisiones y validaciones pendientes

Las decisiones estructurales de producto, stack, plataforma, privacidad y operación editorial quedan cerradas (`DEC-025` a `DEC-031`). Quedan pendientes únicamente las validaciones empíricas del spike y del piloto:

1. Ejecutar el spike de ASR en **Android Chrome** comparando streaming remoto vs. Web Speech API contra el benchmark `DEC-031` y seleccionar el proveedor definitivo.
2. Confirmar el nivel MCER inicial del primer bloque de ejercicios de Francés · Tecnología (p. ej. B1 o B1–B2).
3. Calibrar el umbral del 70 % con grabaciones reales de los primeros ejercicios en francés.
4. Validar muestras de voz francesa con Gemini TTS (u otra opción en nube) y el flujo de timestamps por segmento en *build time*.

## 8. Plantilla para nuevas decisiones

```md
### DEC-XXX — Título breve

- **Estado:** Proposed | Provisional | Accepted | Rejected | Open
- **Fecha:** YYYY-MM-DD
- **Contexto:** problema o necesidad que exige decidir.
- **Decisión:** qué se acuerda o propone.
- **Alternativas:** opciones consideradas.
- **Evidencia:** datos, pruebas o archivos que sustentan la decisión.
- **Consecuencias:** impacto en producto, experiencia, datos o implementación.
- **Pendiente:** validaciones o condiciones restantes.
```
