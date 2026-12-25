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

### DEC-011 — No seleccionar todavía un motor ASR

- **Estado:** Open
- **Contexto:** los proyectos anteriores contienen VAD, Whisper local, WebGPU/WASM y procesamiento por fragmentos. El concepto original también menciona Web Speech API y Vosk. Ninguna de estas opciones ha demostrado todavía el feedback fiable palabra a palabra en tiempo real para los dispositivos objetivo.
- **Decisión:** aplazar la elección hasta comparar alternativas con un prototipo y pruebas en dispositivos reales.
- **Consecuencia:** la arquitectura debe permitir sustituir el motor ASR sin rediseñar la experiencia ni el dominio.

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

### DEC-015 — TTS es necesario, pero el proveedor está abierto

- **Estado:** Open
- **Evidencia:** `shadowingfr` y `auraread` utilizan Gemini TTS en servidor; `transcription` contiene opciones de TTS local como Kokoro, Piper, Pocket y Supertonic.
- **Decisión:** el nuevo producto necesita audio de referencia consistente, pero no adopta todavía proveedor ni motor.
- **Criterios de elección:** calidad de pronunciación, cobertura de idiomas, consistencia, timestamps, coste, licencia, disponibilidad y facilidad de generar segmentos.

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

### DEC-025 — Persistencia y modo offline pendientes

- **Estado:** Open
- **Evidencia:** `shadowingfr` utiliza Dexie/IndexedDB, PWA y caché de audio; `transcription` y `auraread` también implementan cachés locales.
- **Decisión:** evaluar qué progreso, contenido y audio deben persistir localmente para el MVP.
- **Pendiente:** definir cuenta/sincronización, conflictos, retención, tamaño de caché y recuperación de sesiones.

### DEC-026 — Tratamiento de datos de voz pendiente de especificación

- **Estado:** Open
- **Decisión:** no afirmar que el audio se procesa localmente ni que nunca se almacena hasta haber elegido el motor y definido el flujo real.
- **Pendiente:** documentar captura, transmisión, almacenamiento, uso de transcripciones, proveedores, retención y borrado.

### DEC-027 — No elegir todavía backend, base de datos ni CMS

- **Estado:** Open
- **Decisión:** no trasladar automáticamente la arquitectura de los proyectos previos.
- **Opciones a evaluar cuando existan requisitos suficientes:** PostgreSQL/Supabase u otra base relacional; CMS existente o pipeline editorial simple; almacenamiento de audio con CDN.

## 6. Capacidades heredadas expresamente fuera del MVP

- Traducción simultánea de voz y traducción de fragmentos.
- Transcripción de archivos arbitrarios de audio y vídeo.
- Importación de EPUB/PDF como flujo de aprendizaje del alumno.
- Exportación de audiolibros, MP3, WAV, SRT o VTT.
- Sincronización de biblioteca con Google Drive.
- Generación de ejercicios de System Design.
- Recomendación diaria basada en Wikipedia y scoring de pasajes.

Estas capacidades existen como referencias parciales en los proyectos anteriores, pero no forman parte de la propuesta de valor central del nuevo producto.

## 7. Próximas decisiones pendientes

1. Seleccionar primer idioma, profesión y nivel para el piloto.
2. Definir los dispositivos y navegadores soportados.
3. Establecer el benchmark de latencia y precisión de ASR.
4. Elegir estrategia ASR (local, navegador, servicio remoto o combinación).
5. Calibrar matching y umbral del 70 %.
6. Elegir TTS y flujo de preproducción de audio.
7. Definir quién crea, revisa y publica contenido.
8. Definir autenticación, sincronización, offline y modelo de persistencia.
9. Definir política de privacidad y retención de voz/transcripciones.
10. Elegir backend, almacenamiento y herramienta editorial si el alcance lo exige.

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
