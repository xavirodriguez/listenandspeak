# Software Requirements — Professional Language Shadowing

- **Estado:** Draft — consolidado a partir del concepto de producto, la propuesta de CMS y la auditoría de los proyectos previos.
- **Versión:** 0.3
- **Última actualización:** 2026-12-25
- **Fuente de verdad:** este documento define los requisitos funcionales y UX/UI. `PRODUCT.md` define la intención y el alcance; `DECISIONS.md` registra decisiones y su estado.
- **Propósito:** describir qué debe hacer el software, cómo debe responder y qué condiciones deben validarse antes de implementar.

## 1. Convenciones y trazabilidad

### 1.1 Tipos de requisito

| Prefijo | Significado |
|---|---|
| `FR` | Requisito funcional. |
| `BR` | Regla de negocio. |
| `AI` | Requisito de comportamiento para capacidades de IA. |
| `CNT` | Requisito de contenido y publicación. |
| `UX` | Requisito global de experiencia e interacción. |
| `SCR` | Especificación de pantalla. |
| `AC` | Criterio de aceptación verificable. |
| `NFR` | Requisito no funcional o de calidad. |
| `OPEN` | Pregunta o condición pendiente. |

Los identificadores son estables. Los cambios de alcance deben modificar el requisito existente o crear uno nuevo; no reutilizar identificadores con otro significado.

### 1.2 Prioridad

- **Must:** imprescindible para el flujo principal del MVP.
- **Should:** importante, pero negociable si bloquea el MVP.
- **Could:** mejora opcional o candidata posterior.
- **Out:** explícitamente fuera del MVP.

### 1.3 Estado

- **Draft:** documentado, pendiente de aprobación.
- **Accepted:** aprobado.
- **Provisional:** dirección elegida, pendiente de prueba o calibración.
- **Proposed:** propuesta aún no aprobada.
- **Open:** falta evidencia o decisión.
- **Out:** fuera del alcance actual.

### 1.4 Etiquetas de procedencia

- **Legacy-observed:** capacidad identificada en código de los repositorios previos. La inspección no significa que se hayan ejecutado sus pruebas ni que el comportamiento esté validado en producción.
- **Product-derived:** requisito derivado del concepto de producto y del prototipo acordado.
- **Proposed:** solución recomendada que requiere aprobación.
- **Open:** necesita investigación o una decisión.

## 2. Auditoría de los proyectos de referencia

Los repositorios siguientes se consideran fuentes de aprendizaje y evidencia, no la base del nuevo repositorio. La auditoría se realizó sobre la estructura y archivos accesibles de la rama `main` el 25-12-2026. No se ha realizado una ejecución completa de build, pruebas, profiling ni pruebas en dispositivos físicos como parte de esta revisión.

### 2.1 Capacidades observadas

| Repositorio | Capacidades observadas en el código | Aplicación al nuevo producto |
|---|---|---|
| [shadowingfr](https://github.com/xavirodriguez/shadowingfr) | Composición de sesiones desde texto, muestras y candidatos de Wikipedia; validación y normalización de texto francés; perfiles/voz TTS; segmentación; generación por lotes; biblioteca de sesiones; progreso de generación; práctica por segmentos; calibración de micrófono; VAD; Whisper local opcional; matching lingüístico; intentos e historial; Dexie/IndexedDB; caché de audio y sincronización tolerante a fallos con servidor. | Principal referencia de dominio para sesiones, práctica y seguimiento. Requiere adaptar el modelo de sesión libre a ejercicios profesionales curados, cortos, multilingües y filtrados por MCER. |
| [transcription](https://github.com/xavirodriguez/transcription) | Captura continua con AudioWorklet; resampling; VAD adaptativo; segmentación de voz; procesamiento Whisper ONNX en Web Workers; WebGPU con fallback WASM; diagnósticos; procesamiento por etapas, progreso y cancelación; transcripción editable por segmentos con marcas temporales; exportación SRT/VTT; TTS local con varios motores y caché. | Referencia para captura, procesamiento local, gestión de workers, estados y degradación controlada. La transcripción de archivos y la traducción en directo no forman parte del flujo principal del alumno. |
| [auraread](https://github.com/xavirodriguez/auraread) | Entrada de texto y archivos (TXT/Markdown/PDF/EPUB); selección/detección de idioma; configuración de voz; generación Gemini TTS; división por párrafos y frases; caché por contenido/voz/prompt; persistencia de borradores; reproducción sincronizada por bloques; exportación de audio y conexión con Google Drive. | Referencia para una futura herramienta editorial y para generación/gestión de audio. No trasladar el generador de audiolibros ni la importación universal al MVP del alumno. |

### 2.2 Evidencia técnica relevante y límites

#### `shadowingfr`

- `src/components/SessionComposer.tsx`: permite introducir texto, cargar muestras, asociar atribución de fuente, validar contenido y elegir voz/perfil de locución.
- `src/server/generationService.ts` y `src/server/ttsProvider.ts`: implementan generación TTS segmentada, progreso por unidades, reutilización de unidades almacenadas, cancelación y errores reintentables. El proveedor observado utiliza Gemini TTS en servidor.
- `src/components/PracticeStudio.tsx`: reproduce el audio de un segmento, abre una ventana de captura, calcula actividad vocal y luego puede invocar Whisper local para transcribir y evaluar la frase. Contempla pausa, repetición, avance manual, timeout y reintentos según configuración.
- `src/audio/AdaptiveEnergyVad.ts` y `src/audio/useMicrophoneSession.ts`: proporcionan detección de voz, medición de ruido y captura del micrófono.
- `src/shared/wordMatch.ts`: implementa normalización francesa, tolerancia a variantes y alineamiento de palabras con estados `matched`, `missed` y `substituted`.
- `src/storage/localDb.ts`: persiste sesiones, intentos/runs, blobs de audio y metadatos en Dexie/IndexedDB.
- `src/components/RoundHistory.tsx`: presenta rondas, reanudación, duración de voz e historial de intentos.

**Límite importante:** el flujo observado de `PracticeStudio` comprueba la frase después de cerrar la ventana de respuesta. `wordMatch.ts` permite calcular estados por palabra, pero estos repositorios no demuestran por sí solos el feedback palabra a palabra con latencia suficientemente baja mientras el usuario habla. Ese comportamiento sigue siendo un requisito nuevo que necesita una prueba técnica.

#### `transcription`

- `src/services/liveAudioCapture.ts` y `src/services/liveVad.ts`: capturan audio del micrófono, normalizan la frecuencia de muestreo y generan segmentos de voz.
- `src/services/liveTranslationEngine.ts`: procesa fragmentos mediante un worker Whisper compartido, cola y estados de sesión; el producto de origen está orientado a traducción en directo.
- `src/services/transcriptionEngine.ts`: transcribe archivos mediante extracción de audio y Whisper ONNX, con WebGPU/WASM, progreso, cancelación, diagnósticos y fallback.
- `src/components/TranscriptStudio.tsx`: permite revisar texto por segmentos, navegar al timestamp y exportar SRT/VTT.
- `src/services/ttsController.ts` y `src/components/TTSWorkspace.tsx`: ofrecen motores TTS locales, perfiles, preflight, generación, progreso, cancelación, caché e historial/exportación.

**Límite importante:** segmentar voz y transcribir fragmentos de forma continua no equivale automáticamente a una alineación fiable de cada palabra con el texto objetivo. La cola, la latencia y el feedback en móviles deben validarse para el caso de uso de shadowing.

#### `auraread`

- `src/components/StoryInput.tsx`: admite texto y archivos, incluida la lectura de EPUB y carga de PDF, y permite gestionar idioma y borradores.
- `src/lib/gemini-tts-helpers.ts`: prepara texto, estima fragmentos, convierte PCM a WAV y ayuda a ensamblar audio.
- `src/lib/audio-cache.ts`: mantiene caché de audio en IndexedDB.
- `src/components/AudioPlayerAndExporter.tsx`: reproduce audio, controla velocidad/posición y presenta bloques de contenido sincronizados.
- `server.ts`: realiza llamadas a Gemini TTS en servidor, maneja cuota y reintentos.

**Límite importante:** las capacidades de importación, generación y exportación pertenecen a un flujo de creación de audiolibros. Son candidatas para una herramienta editorial futura, no requisitos automáticos de la experiencia de aprendizaje.

### 2.3 Funcionalidades heredadas y decisión de alcance

| Capacidad heredada | Tratamiento en el nuevo producto |
|---|---|
| Sesiones de práctica y segmentación | Reutilizar el conocimiento del dominio; diseñar un modelo nuevo de `ContentItem`/`Segment`. |
| Matching lingüístico francés | Reutilizar como referencia algorítmica; abstraer por idioma y añadir pruebas lingüísticas específicas. |
| VAD, captura y workers | Evaluar y adaptar selectivamente; validar navegador, memoria y latencia. |
| Whisper local | Candidato para verificación por segmento; no se considera solución demostrada para feedback palabra a palabra instantáneo. |
| Gemini TTS en servidor | Candidato para producir audios de contenido; proveedor y coste siguen abiertos. |
| TTS local (Kokoro/Piper/Pocket/Supertonic) | Candidato posterior o alternativa tras benchmark de calidad, cobertura lingüística y recursos. |
| Biblioteca, historial y persistencia local | Incluir las necesidades del usuario; definir el nuevo modelo de progreso y sincronización. |
| Daily Picks de Wikipedia y scoring de pasajes | Fuera del MVP; posible herramienta editorial futura. |
| Transcripción de archivos y traducción en directo | Fuera del MVP del alumno. |
| Importación PDF/EPUB, exportación MP3 y Google Drive | Fuera del MVP; estudiar para el pipeline editorial si aparece una necesidad. |
| Generación de ejercicios de System Design | Fuera del producto. |

## 3. Requisitos funcionales

### 3.1 Onboarding y preferencias

| ID | Requisito | Prioridad | Estado | Origen |
|---|---|---:|---|---|
| FR-001 | El sistema debe permitir seleccionar un idioma objetivo de los idiomas activos del catálogo. | Must | Draft | Product-derived |
| FR-002 | El sistema debe permitir seleccionar una profesión activa del catálogo. | Must | Draft | Product-derived |
| FR-003 | El sistema debe permitir seleccionar un nivel MCER entre A1, A2, B1, B2, C1 y C2. | Must | Draft | Product-derived |
| FR-004 | El sistema debe conservar las preferencias seleccionadas para utilizarlas como filtros del catálogo. | Must | Draft | Product-derived |
| FR-005 | El usuario debe poder modificar idioma, profesión y nivel sin repetir todo el onboarding. | Should | Draft | Product-derived |

### 3.2 Catálogo y descubrimiento

| ID | Requisito | Prioridad | Estado | Origen |
|---|---|---:|---|---|
| FR-010 | El catálogo debe filtrar ejercicios por idioma, profesión, nivel MCER y estado editorial. | Must | Draft | Product-derived / CMS proposal |
| FR-011 | El catálogo del alumno solo debe mostrar contenido con estado `published`. | Must | Draft | CMS proposal |
| FR-012 | Cada tarjeta de ejercicio debe mostrar título, situación, nivel y duración aproximada. | Must | Draft | Product-derived |
| FR-013 | El inicio debe destacar una práctica recomendada o la última práctica pendiente de continuar. | Should | Draft | Product-derived |
| FR-014 | El usuario debe poder explorar ejercicios publicados disponibles aunque no haya completado todos los ejercicios recomendados anteriores. | Should | Proposed | Product-derived |
| FR-015 | El sistema debe informar cuando no hay contenido para la combinación de filtros y permitir cambiar preferencias. | Must | Draft | Product-derived |
| FR-016 | El sistema debe proporcionar estados de carga, error y ausencia de resultados para el catálogo. | Must | Draft | Product-derived |

### 3.3 Reproductor y fases

| ID | Requisito | Prioridad | Estado | Origen |
|---|---|---:|---|---|
| FR-020 | El reproductor debe presentar un único ejercicio con título, idioma, nivel y progreso de fase. | Must | Draft | Product-derived |
| FR-021 | El ejercicio debe poder reproducir, pausar y reanudar el audio de referencia. | Must | Draft | Product-derived / Legacy-observed |
| FR-022 | El ejercicio debe incluir una fase Listening con audio y transcripción no interactiva o secundaria. | Must | Draft | Product-derived |
| FR-023 | El ejercicio debe incluir una fase Read & Understand con transcripción sincronizada con el audio. | Must | Draft | Product-derived |
| FR-024 | El reproductor de lectura debe permitir ajustar la velocidad entre opciones aprobadas. | Should | Draft | Product-derived / Legacy-observed |
| FR-025 | El ejercicio debe incluir una fase Speak / Shadowing en la que se muestre un segmento cada vez. | Must | Draft | Product-derived |
| FR-026 | El usuario debe poder volver o salir del reproductor; el sistema debe detener audio y captura de forma segura. | Must | Draft | Product-derived |
| FR-027 | El usuario debe poder repetir el audio del segmento actual sin que esa repetición se contabilice como una nueva práctica completada. | Should | Draft | Legacy-observed |
| FR-028 | El reproductor debe conservar la posición de lectura al abrir y cerrar el glosario. | Must | Draft | Product-derived |

### 3.4 Glosario contextual

| ID | Requisito | Prioridad | Estado | Origen |
|---|---|---:|---|---|
| FR-030 | Las palabras con entrada de glosario deben distinguirse sutilmente del texto normal. | Must | Draft | Product-derived |
| FR-031 | Al seleccionar una palabra con glosario, el sistema debe mostrar una definición contextual sin abandonar la fase de lectura. | Must | Draft | Product-derived |
| FR-032 | El panel puede mostrar ejemplo, categoría gramatical y audio de pronunciación si esos datos existen. | Could | Draft | CMS proposal |
| FR-033 | Una palabra sin entrada de glosario no debe presentarse como control interactivo. | Must | Draft | Product-derived |

### 3.5 Captura de voz y feedback

| ID | Requisito | Prioridad | Estado | Origen |
|---|---|---:|---|---|
| FR-040 | El sistema debe solicitar permiso de micrófono mediante una acción explícita y comunicar el motivo. | Must | Draft | Product-derived / Legacy-observed |
| FR-041 | El sistema debe mostrar el estado real de captura: no solicitado, solicitando permiso, inicializando, escuchando, pausado, detenido o no disponible. | Must | Draft | Product-derived / Legacy-observed |
| FR-042 | Durante Speaking, el sistema debe comparar el habla reconocida con el texto del segmento actual. | Must | Draft | Product-derived / Legacy-observed |
| FR-043 | Cuando el motor entregue evidencia suficiente de coincidencia, el sistema debe actualizar el estado visual de la palabra mientras el usuario habla; no basta con mostrar todas las coincidencias únicamente después de cerrar la frase. | Must | Draft | Product-derived |
| FR-044 | El sistema debe actualizar el progreso del segmento a partir del número de palabras reconocidas según la regla de matching aprobada. | Must | Draft | Product-derived |
| FR-045 | Las palabras no reconocidas o de resultado incierto deben conservar un estado neutral; no deben mostrarse como errores de pronunciación. | Must | Draft | Product-derived |
| FR-046 | El sistema debe permitir avanzar manualmente aunque el motor no esté disponible, no detecte voz o no se alcance el umbral. | Must | Draft | Product-derived |
| FR-047 | El sistema debe permitir pausar y detener la captura sin dejar el micrófono activo en segundo plano de forma inesperada. | Must | Draft | Product-derived / Legacy-observed |
| FR-048 | El sistema debe gestionar interrupciones, errores y recuperación de captura sin borrar el progreso ya confirmado. | Must | Draft | Legacy-observed / Product-derived |
| FR-049 | Antes de abrir la captura del micrófono, el sistema debe detener o pausar el audio de referencia para evitar que la voz sintetizada se contabilice como voz del usuario. | Must | Draft | Legacy-observed |

### 3.6 Progreso e historial

| ID | Requisito | Prioridad | Estado | Origen |
|---|---|---:|---|---|
| FR-050 | El sistema debe registrar al menos el estado del ejercicio: `started`, `completed` o `skipped`. | Must | Draft | Product-derived / CMS proposal |
| FR-051 | El sistema debe registrar la fecha de última práctica y la duración medida de la sesión. | Must | Draft | Product-derived / CMS proposal |
| FR-052 | El sistema debe registrar el número de segmentos completados y el total de segmentos. | Must | Draft | Product-derived |
| FR-053 | El sistema debe distinguir el tiempo total de práctica del tiempo de voz detectada. | Must | Draft | Legacy-observed / Product-derived |
| FR-054 | El inicio debe presentar resumen de actividad semanal cuando existan datos suficientes. | Should | Draft | Product-derived |
| FR-055 | La pantalla de cierre debe presentar cifras que procedan de eventos realmente medidos. | Must | Draft | Product-derived |
| FR-056 | El sistema debe conservar el progreso confirmado al navegar entre fases o al cerrar un panel contextual. | Must | Draft | Product-derived |
| FR-057 | La reanudación de una sesión interrumpida debe restaurar el último punto confirmado o declarar claramente que la práctica empezará de nuevo. | Should | Open | Legacy-observed / Product-derived |

## 4. Reglas de negocio

| ID | Regla | Estado |
|---|---|---|
| BR-001 | La unidad principal del catálogo es un ejercicio profesional (`ContentItem`). | Draft |
| BR-002 | La duración objetivo de cada ejercicio del MVP es de 40–60 segundos. Se permiten excepciones editoriales solo mediante decisión explícita. | Provisional |
| BR-003 | Cada ejercicio pertenece a un idioma y se clasifica por profesión y nivel MCER; el tema puede ser opcional. | Draft |
| BR-004 | Cada ejercicio contiene segmentos/frases ordenados, con texto y referencias temporales al audio. | Draft |
| BR-005 | Las palabras pertenecen a un segmento, mantienen su orden y pueden disponer de marcas temporales. | Draft |
| BR-006 | Los ejercicios en `draft`, `review` o `archived` no se muestran al alumno. | Draft |
| BR-007 | El reconocimiento de voz se utiliza para ofrecer feedback de progreso, no para puntuar la pronunciación. | Accepted |
| BR-008 | El estado neutral de una palabra no significa que el usuario la haya pronunciado incorrectamente. | Accepted |
| BR-009 | El usuario puede avanzar manualmente en cualquier frase; el umbral nunca debe bloquear la progresión. | Accepted |
| BR-010 | El umbral inicial de finalización de segmento es aproximadamente el 70 % de palabras reconocidas, sujeto a calibración. | Provisional |
| BR-011 | La aplicación no debe avanzar automáticamente al siguiente segmento al alcanzar el umbral en la primera versión, salvo que se apruebe tras pruebas de usabilidad. | Proposed |
| BR-012 | No se deben presentar palabras como reconocidas cuando el motor no haya aportado evidencia suficiente. | Draft |
| BR-013 | El progreso de ejercicio debe distinguir segmentos reconocidos/completados de segmentos avanzados manualmente o saltados. | Draft |
| BR-014 | La ruta recomienda un orden, pero no bloquea contenido publicado por defecto. | Proposed |
| BR-015 | Una práctica repetida debe registrarse como una nueva sesión de práctica, sin sobrescribir el historial previo. | Draft |

## 5. Contrato de comportamiento de IA

### 5.1 Reconocimiento de voz (ASR)

- El ASR debe producir resultados suficientemente alineables con las palabras del segmento actual.
- Cuando el motor soporte resultados parciales, la aplicación puede utilizarlos para reducir la latencia, siempre que la estabilidad del resultado sea suficiente para no iluminar palabras de forma errática.
- El sistema debe distinguir resultados parciales, resultados finales y ausencia de resultado, si el proveedor los expone.
- La aplicación debe normalizar texto antes de comparar: mayúsculas/minúsculas, puntuación y variantes lingüísticas justificadas. La normalización debe ser específica por idioma; la lógica francesa actual no se debe asumir válida para inglés, español u otros idiomas.
- Las contracciones, elisiones, acentos diacríticos, plurales y variantes de tokenización deben disponer de pruebas por idioma.
- El matching puede tolerar pequeñas variaciones ortográficas o de transcripción, pero no debe asociar arbitrariamente palabras no relacionadas.
- Los falsos positivos son un riesgo de confianza: una palabra solo debe iluminarse cuando el matching alcanza la regla de evidencia aprobada.
- El sistema no debe inferir ni mostrar precisión fonética, acento, fluidez o corrección gramatical a partir del ASR.

### 5.2 Síntesis de voz (TTS)

- Todo ejercicio publicado debe disponer de audio reproducible y metadatos suficientes para sincronizar texto y audio.
- El audio puede generarse de forma previa; el alumno no debe esperar una generación TTS al empezar cada ejercicio.
- Una futura herramienta editorial puede seleccionar voz, variante lingüística, ritmo/perfil y generar el audio por segmentos.
- Si se genera por lotes, el proceso debe exponer progreso, permitir cancelar, conservar segmentos ya generados y reintentar unidades fallidas sin repetir innecesariamente todo el trabajo.
- La calidad de voz, pronunciación, pausas, consistencia y derechos de uso deben revisarse antes de publicar el ejercicio.

### 5.3 IA generativa para contenido

- La generación de textos, ejemplos o glosarios no es necesaria para el flujo principal del MVP.
- Si se incorpora posteriormente, el contenido generado debe quedar en borrador y requerir revisión humana antes de publicarse.
- El sistema debe conservar atribución de fuentes cuando utilice material externo.
- La IA no debe inventar referencias, citas, definiciones profesionales ni hechos y presentarlos como verificados.

### 5.4 Requisitos de IA verificables

| ID | Requisito | Prioridad | Estado |
|---|---|---:|---|
| AI-001 | ASR debe utilizarse para facilitar feedback de práctica, no para calcular ni presentar una puntuación de pronunciación, acento o fonética. | Must | Accepted |
| AI-002 | Una palabra solo puede pasar a estado detectada cuando el resultado de reconocimiento y matching aporta evidencia suficiente. | Must | Draft |
| AI-003 | El sistema debe poder procesar resultados incrementales para conseguir feedback durante la intervención; el objetivo de latencia debe definirse y medirse antes de aprobar el motor. | Must | Open |
| AI-004 | Cuando el proveedor lo permita, el sistema debe distinguir resultados parciales, finales, vacíos y errores. | Should | Draft |
| AI-005 | La normalización y el matching deben aplicar reglas específicas para el idioma del ejercicio y disponer de pruebas de regresión. | Must | Draft |
| AI-006 | Los resultados inciertos o no reconocidos deben permanecer neutrales y no pueden provocar penalizaciones visuales. | Must | Accepted |
| AI-007 | Si ASR falla o no está disponible, el sistema debe informar de la limitación sin bloquear el avance manual. | Must | Draft |
| AI-008 | TTS debe producir audio consistente con el idioma, variante, voz y segmentación aprobados para el contenido. | Must | Draft |
| AI-009 | El contenido generado mediante IA debe permanecer en borrador hasta que un responsable lo revise y publique. | Should | Proposed |
| AI-010 | Las capacidades de IA deben exponer estados y errores recuperables sin presentar estimaciones o resultados no respaldados como hechos. | Must | Draft |

## 6. Requisitos de contenido y publicación

### 6.1 Modelo conceptual

El esquema siguiente expresa necesidades del dominio; no prescribe una base de datos, CMS ni ORM.

| Entidad | Responsabilidad y campos principales |
|---|---|
| `Language` | Código ISO, nombre, nombre nativo, estado activo y orden. |
| `Profession` | Slug, nombre localizable, descripción/icono opcionales, estado activo y orden. |
| `CefrLevel` | Código A1–C2, nombre y orden. |
| `Theme` | Situación o tema; puede pertenecer a una profesión o ser transversal. |
| `ContentItem` | Ejercicio: idioma, profesión, nivel, tema, título, descripción, duración, estado editorial, transcripción completa, audio y configuración. |
| `Segment` | Frase ordenada del ejercicio, texto, tiempos de inicio/fin y referencia de audio. |
| `Word` | Palabra ordenada, forma visible, forma normalizada y marcas temporales opcionales. |
| `GlossaryEntry` | Palabra/expresión contextual, definición, ejemplo, categoría gramatical y audio opcionales. |
| `UserProgress` | Estado del ejercicio, proporción completada, duración de práctica y última actividad. |
| `UserSegmentProgress` | Progreso por segmento; granularidad adicional si se demuestra necesaria. |

### 6.2 Requisitos del contenido

| ID | Requisito | Prioridad | Estado |
|---|---|---:|---|
| CNT-001 | Cada ejercicio debe asociarse a un idioma, profesión y nivel MCER. | Must | Draft |
| CNT-002 | Cada ejercicio debe tener título, descripción corta, duración, transcripción y audio principal. | Must | Draft |
| CNT-003 | Cada ejercicio debe tener uno o más segmentos ordenados con límites temporales de audio. | Must | Draft |
| CNT-004 | El modelo debe admitir palabras individuales por segmento para highlight y matching. | Must | Draft |
| CNT-005 | Las marcas temporales de palabra, si se utilizan, deben referirse explícitamente al audio del segmento o al audio global. | Must | Open |
| CNT-006 | El contenido debe permitir glosario contextual asociado al ejercicio o a un segmento. | Should | Draft |
| CNT-007 | El contenido debe admitir estados editoriales `draft`, `review`, `published` y `archived`. | Must | Draft |
| CNT-008 | El pipeline de publicación debe validar que audio, transcripción, segmentos y tiempos son consistentes. | Must | Draft |
| CNT-009 | El contenido debe admitir metadatos de procedencia, licencia y atribución cuando proceda. | Should | Legacy-observed / CMS proposal |
| CNT-010 | El catálogo debe permitir localización de títulos, descripciones y etiquetas; el contenido oral se asocia a su idioma objetivo. | Should | Draft |
| CNT-011 | El modelo debe permitir versionar contenido publicado y corregir audio/texto sin perder trazabilidad. | Should | Proposed |

### 6.3 Flujo editorial mínimo

Para el MVP, el contenido puede prepararse manualmente o mediante herramientas existentes. No es requisito crear un CMS completo.

Antes de publicar un ejercicio, una persona responsable debe poder comprobar:

- Idioma, profesión, nivel y tema.
- Duración objetivo y adecuación al nivel.
- Calidad y claridad del audio.
- Transcripción completa y división en segmentos.
- Sincronización de segmentos y palabras cuando aplique.
- Definiciones y ejemplos del glosario.
- Derechos y atribución de fuentes.

## 7. Contrato UX/UI

### 7.1 Dirección de experiencia

La interfaz debe transmitir formación profesional moderna, no una plataforma corporativa pesada ni un videojuego infantil.

| Principio | Consecuencia de diseño |
|---|---|
| Professional, not corporate | Jerarquía editorial, espacios amplios, componentes sobrios y contenido realista. |
| Progress without pressure | Feedback positivo, estados neutrales y métricas honestas. |
| Practice over gamification | La acción de empezar a hablar es más importante que puntos, rachas o recompensas. |
| One primary task | Una acción principal clara por pantalla. |
| Readability first | Frases cómodas de leer en móvil, incluso con fuente ampliada. |
| User control | Pausar, repetir, continuar o salir sin quedar bloqueado por ASR. |
| Evidence over illusion | Indicadores solo cuando representan un estado o medida real. |

### 7.2 Dirección visual provisional

La paleta es una referencia inicial, pendiente de contraste y pruebas de diseño. No constituye una identidad de marca aprobada.

| Token | Valor inicial | Uso |
|---|---|---|
| `color.background` | `#F7F8F5` | Fondo principal cálido. |
| `color.surface` | `#FFFFFF` | Superficies. |
| `color.text.primary` | `#202B2A` | Texto principal. |
| `color.text.secondary` | `#66736F` | Metadatos y ayudas. |
| `color.primary` | `#28685C` | CTA y acciones principales. |
| `color.progress.background` | `#E8EEEA` | Fondo de progreso. |
| `color.progress.detected` | `#DCEEE6` | Palabra detectada. |
| `color.progress.text` | `#245B4E` | Texto sobre estado detectado. |
| `color.border` | `#E4E9E5` | Bordes y separadores. |

- Tipografía sans-serif legible y consistente; Inter o Manrope son candidatas, no elecciones aprobadas.
- Referencia inicial móvil: cuerpo 16–18 px; frase activa 24–30 px cuando el ancho lo permita; metadatos no inferiores a 14 px cuando sea viable.
- Espaciado basado en múltiplos de 4 u 8 px.
- Zonas táctiles objetivo de al menos 44 × 44 CSS px.
- Transiciones discretas de aproximadamente 150–250 ms, respetando `prefers-reduced-motion`.
- No utilizar rojo para palabras no detectadas, errores de pronunciación o falta de progreso. Los errores funcionales reales pueden usar una señal de advertencia accesible y explicativa.
- Nunca depender exclusivamente del color para comunicar selección, estado o progreso.

### 7.3 Arquitectura de información

```text
Bienvenida
   │
   ▼
Personalización
(idioma → profesión → nivel MCER)
   │
   ▼
Ruta preparada
   │
   ▼
Inicio / Catálogo
   │
   └── abrir ejercicio ──► Reproductor
                            │
                   ┌────────┼────────┐
                   ▼        ▼        ▼
                Listening  Reading  Speaking
                            │         │
                         Glosario   Captura ASR
                   └────────┬────────┘
                            ▼
                       Cierre
                            │
                            ▼
                         Inicio
```

### 7.4 Reglas de navegación

- El flujo de aprendizaje debe respetar Listening → Read & Understand → Speak.
- La práctica activa debe ser inmersiva; ocultar la navegación global mientras se utiliza el reproductor.
- Mantener cabecera y progreso de fase consistentes.
- El reproductor ofrece acción clara de volver/cerrar.
- El glosario se abre como panel contextual, no como una ruta aparte.
- Al salir, detener audio y micrófono de forma segura.
- La ruta recomienda un orden, pero no debe bloquear contenido publicado por defecto.

## 8. Especificación de pantallas y wireframes

Los wireframes son estructurales y de baja fidelidad. Definen jerarquía, contenido e interacción, no estilos finales ni tamaños exactos.

### SCR-001 — Bienvenida

**Objetivo:** comunicar la propuesta de valor e iniciar onboarding.

**Elementos:** marca, mensaje «Habla en voz alta. Cada día. En tu trabajo.», apoyo «Práctica real, sin corrección punitiva», composición visual ligera de voz/texto y CTA «Empezar».

```text
┌──────────────────────────────────┐
│              LOGO                │
│                                  │
│       Habla en voz alta.         │
│       Cada día.                  │
│       En tu trabajo.             │
│                                  │
│   Práctica real, sin presión     │
│   ni corrección punitiva.        │
│                                  │
│       [ visual de voz ]          │
│                                  │
│          [ Empezar ]             │
└──────────────────────────────────┘
```

**Interacción:** «Empezar» abre personalización. No debe competir con otra acción primaria.

### SCR-002 — Personalización

**Objetivo:** definir las preferencias que filtran el catálogo.

**Elementos:** selector de idioma; selector de profesión; nivel MCER A1–C2; texto de ayuda; progreso del onboarding; CTA «Continuar».

**Interacciones:** una selección por categoría; CTA deshabilitado hasta completar campos; nombres de idioma visibles además de banderas; opciones con estado accesible; listas extensas con búsqueda o desplazamiento; poder revisar la selección.

```text
┌──────────────────────────────────┐
│  Personaliza tu práctica         │
│                                  │
│  IDIOMA                          │
│  [ English ✓ ] [ Español ]       │
│  [ Français  ] [ Deutsch  ]      │
│                                  │
│  PROFESIÓN                       │
│  [ Medicina ] [ Tecnología ]     │
│  [ Derecho  ] [ Ventas      ]    │
│                                  │
│  NIVEL MCER                      │
│  [A1] [A2] [B1✓] [B2] [C1] [C2] │
│                                  │
│         [ Continuar ]            │
└──────────────────────────────────┘
```

### SCR-003 — Ruta preparada

**Objetivo:** confirmar el contexto y dirigir al usuario a la primera práctica.

**Elementos:** idioma, profesión, nivel, mensaje de ruta preparada, CTA principal y opción secundaria para cambiar datos.

```text
┌──────────────────────────────────┐
│       Tu ruta está preparada     │
│                                  │
│       ENGLISH · MEDICINE         │
│              B1                  │
│                                  │
│   Ejercicios para tu contexto    │
│          profesional.            │
│                                  │
│   [ Ver mi primera práctica ]    │
│                                  │
│          Cambiar datos           │
└──────────────────────────────────┘
```

**Pendiente:** decidir mediante prueba si el CTA abre Inicio o directamente el ejercicio inicial.

### SCR-004 — Inicio / catálogo / ruta

**Objetivo:** permitir retomar la práctica o encontrar otra situación.

**Jerarquía:** resumen semanal compacto; tarjeta «Continuar ruta»/práctica recomendada; ruta vertical; acceso a explorar catálogo.

**Elementos:** contexto activo; tiempo y días de actividad cuando existan datos; días de semana; tarjeta con título, nivel y duración; nodos de ruta; estados vacío, carga y error.

```text
┌──────────────────────────────────┐
│  Inicio              EN · MED B1 │
│                                  │
│  ESTA SEMANA                     │
│  18 min             4 días       │
│  L   M   X   J   V   S   D       │
│  ●   ●   ○   ●   ●   ○   ○       │
│                                  │
│  CONTINUAR RUTA                  │
│  ┌────────────────────────────┐  │
│  │ Patient Intake             │  │
│  │ Medicine · B1 · 48 s       │  │
│  │ [ Comenzar práctica → ]    │  │
│  └────────────────────────────┘  │
│                                  │
│  TU RUTA                         │
│     ✓ Patient Introduction      │
│     │                           │
│     ● Patient Intake            │
│     │                           │
│     ○ Explaining Treatment      │
│                                  │
│  Explorar situaciones            │
└──────────────────────────────────┘
```

**Reglas:** la próxima práctica es la acción dominante; la ruta parece itinerario formativo y no mapa de videojuego; no mostrar métricas en cero como si fueran actividad; no simular informes no implementados; permitir explorar contenido publicado salvo prerrequisitos aprobados.

### SCR-005 — Reproductor: estructura común

**Objetivo:** mantener un marco coherente para las tres fases.

**Elementos:** volver/cerrar; título y metadatos del ejercicio; indicador de fase 1/3, 2/3, 3/3; progreso de ejercicio cuando aporte valor; zona central; controles/CTA inferiores.

```text
┌──────────────────────────────────┐
│  ←  Patient Intake          2/3  │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│                                  │
│          ÁREA DE FASE            │
│                                  │
│                                  │
│  ──────────────────────────────  │
│       CONTROLES / ACCIÓN         │
└──────────────────────────────────┘
```

**Reglas:** reproductor inmersivo sin navegación global; controles importantes fuera de zonas desplazables; no iniciar micrófono automáticamente; detener audio/captura al cerrar; definir qué ocurre con progreso parcial al salir.

### SCR-006 — Listening

**Objetivo:** permitir una escucha atenta del audio de referencia.

**Elementos:** etiqueta LISTEN · 1/3; título; reproductor play/pause, tiempo actual y duración; onda sonora opcional; transcripción secundaria y legible; CTA «Continuar».

```text
┌──────────────────────────────────┐
│  ← Patient Intake           1/3  │
│                                  │
│              LISTEN              │
│          Patient Intake          │
│                                  │
│          )))  ))) )))             │
│                                  │
│       [ ▶ ]  00:00 / 00:48       │
│       ━━━━━━━━━░░░░░              │
│                                  │
│  Good morning. Can you tell      │
│  me your full name, please?      │
│                                  │
│        [ Continuar → ]           │
└──────────────────────────────────┘
```

**Reglas:** iniciar audio tras acción explícita del usuario; permitir pausa y avance manual; al terminar se puede destacar el CTA, pero no forzar avance; transcripción secundaria sin volverse ilegible.

### SCR-007 — Read & Understand

**Objetivo:** conectar audio, transcripción y vocabulario.

**Elementos:** etiqueta READ · 2/3; transcripción por segmentos; sincronización visual; palabras con glosario señalizadas; play/pause; progreso de audio; control de velocidad; CTA «Estoy listo para hablar».

```text
┌──────────────────────────────────┐
│  ← Patient Intake           2/3  │
│                                  │
│       READ & UNDERSTAND          │
│                                  │
│  Good morning. Can you tell      │
│  me your full name, please?      │
│                                  │
│  The nurse will ask about your   │
│  medical history and symptoms.  │
│                                  │
│  [ ▶ ] 00:12 / 00:48   [1.0×]   │
│  ━━━━━━━━━━━━━━━━━░░░             │
│                                  │
│    [ Estoy listo para hablar ]   │
└──────────────────────────────────┘
```

**Interacciones:** al reproducir, destacar segmento/palabra según timestamps; pulsar palabra con glosario abre SCR-010; cerrar glosario mantiene posición; palabras sin glosario no parecen controles; pausar/reanudar conserva posición.

### SCR-008 — Speak / Shadowing activo

**Objetivo:** mostrar progreso del habla sin emitir juicios sobre pronunciación.

**Elementos:** etiqueta SPEAK · 3/3; posición de segmento (por ejemplo 3/5); una sola representación de la frase dividida en palabras; contador de palabras reconocidas; barra de progreso; indicador de estado del micrófono; CTA «Continuar» persistente.

```text
┌──────────────────────────────────┐
│  ← Patient Intake           3/3  │
│                           3 / 5  │
│                                  │
│              SPEAK               │
│                                  │
│  [Good] [morning.] [Can] [you]   │
│  [tell] [me] [your] [full]       │
│  [name,] [please?]               │
│                                  │
│  12 / 17 palabras detectadas     │
│  ━━━━━━━━━━━━━━━━━░░░             │
│                                  │
│           ◉ Escuchando           │
│                                  │
│       [ Continuar → ]            │
└──────────────────────────────────┘
```

**Reglas:**

- Pendiente: texto neutral.
- Detectada: verde suave y contraste suficiente; el estado no depende solo del color.
- No reconocida/incierta: permanece neutral.
- Al alcanzar el umbral, mostrar «Frase completada» y un indicador discreto.
- No avanzar automáticamente por defecto. El usuario decide cuándo pasar a la siguiente frase.
- No duplicar la frase como titular y segunda lista de palabras; una única representación reduce ruido visual.
- Si ASR falla, el usuario puede continuar manualmente.
- No mostrar «incorrecto», «fallaste», «pronunciación incorrecta» ni «inténtalo otra vez».

### SCR-009 — Cierre de práctica

**Objetivo:** confirmar fin de práctica y reflejar actividad real.

**Elementos:** mensaje «Práctica completada»; título; frases completadas/total; duración total; tiempo de voz detectada solo si se mide; CTA volver a ruta; acción secundaria repetir.

```text
┌──────────────────────────────────┐
│                                  │
│       ✓ Práctica completada      │
│                                  │
│          Patient Intake          │
│                                  │
│              5 / 5               │
│        Frases completadas        │
│                                  │
│          48 segundos             │
│        Duración de práctica      │
│                                  │
│       [ Volver a la ruta ]       │
│       [ Repetir ejercicio ]      │
└──────────────────────────────────┘
```

**Reglas:** tono profesional y calmado; no utilizar confeti ni puntuación; distinguir duración del ejercicio y duración de voz detectada; mostrar segmentos avanzados manualmente con honestidad.

### SCR-010 — Glosario contextual

**Tipo:** bottom sheet/panel sobre SCR-007.

**Objetivo:** explicar una palabra sin romper lectura.

**Elementos:** palabra; categoría gramatical; definición contextual; ejemplo; audio opcional; cerrar.

```text
┌──────────────────────────────────┐
│        texto de lectura          │
├──────────────────────────────────┤
│             ━━━━━                │
│                                  │
│  FULL NAME                       │
│  Noun                            │
│  A person's complete name,       │
│  including first and last name.  │
│                                  │
│  Example                         │
│  Please write your full name.    │
│                                  │
│  [ ▶ Escuchar ]         [ Cerrar ]│
└──────────────────────────────────┘
```

**Reglas:** preservar punto de lectura; permitir cerrar con botón; gestionar foco y devolverlo al elemento que abrió el panel; no cubrir innecesariamente toda la pantalla.

### SCR-011 — Permisos y estados de micrófono

**Tipo:** estados contextuales de SCR-008.

**Estados:** permiso no solicitado; solicitando permiso; inicializando motor; escuchando; pausado/detenido; permiso denegado; navegador/servicio no compatible; error temporal.

```text
┌──────────────────────────────────┐
│  Para iluminar las palabras,     │
│  necesitamos escuchar tu voz.    │
│                                  │
│  Puedes practicar igualmente    │
│  y avanzar manualmente.          │
│                                  │
│       [ Activar micrófono ]      │
│                                  │
│          Continuar sin él        │
└──────────────────────────────────┘
```

**Reglas:** no activar micrófono sin permiso/acción; nunca mostrar «Escuchando» si no está activo; no bloquear la práctica por falta de ASR; no afirmar procesamiento local ni ausencia de almacenamiento hasta que la arquitectura y política de datos lo demuestren.

### SCR-012 — Estados de catálogo y contenido

**Objetivo:** explicar ausencia o fallo de contenido.

**Estados mínimos:** carga; catálogo vacío; error recuperable; sin conexión; contenido disponible localmente/no disponible localmente.

**Reglas:** no mostrar listas vacías sin explicación; no mostrar borradores; permitir corregir filtros; indicar qué funciones requieren conexión cuando se haya definido el soporte offline.

## 9. Requisitos globales de UX

| ID | Requisito | Prioridad | Estado |
|---|---|---:|---|
| UX-001 | Diseño mobile-first, con soporte de PWA y adaptación a pantallas más anchas. | Must | Draft |
| UX-002 | No debe existir scroll horizontal de pantalla completa en los tamaños soportados. | Must | Draft |
| UX-003 | Las frases largas deben envolver correctamente, sin recortes ni ocultar el CTA. | Must | Draft |
| UX-004 | Controles primarios deben tener zona táctil objetivo ≥44×44 CSS px. | Should | Draft |
| UX-005 | Los componentes interactivos deben definir estados normal, pressed, focus, disabled y loading cuando aplique. | Must | Draft |
| UX-006 | Los estados no pueden comunicarse únicamente mediante color. | Must | Draft |
| UX-007 | La experiencia web debe poder operarse con teclado y ofrecer nombres/estados accesibles. | Must | Draft |
| UX-008 | Respetar aumento de fuente y `prefers-reduced-motion`. | Must | Draft |
| UX-009 | Los anuncios de cambios frecuentes de palabras no deben interrumpir al lector de pantalla; definir una estrategia de anuncios agrupados. | Should | Open |
| UX-010 | Los textos de interfaz deben ser localizables y no asumir longitudes fijas. | Must | Draft |
| UX-011 | El reproductor debe respetar safe areas y no quedar tapado por barras del navegador o gestos del dispositivo. | Must | Draft |
| UX-012 | Los errores deben explicar consecuencia y alternativa en lenguaje neutral y no punitivo. | Must | Draft |
| UX-013 | Evitar cambios bruscos de layout cuando las palabras cambian de estado. | Must | Draft |

## 10. Componentes funcionales y visuales

Los nombres son orientativos; no prescriben framework ni arquitectura de componentes.

| Componente | Responsabilidad |
|---|---|
| `PrimaryButton` / `SecondaryAction` | Acciones primarias y secundarias consistentes. |
| `OnboardingProgress` | Avance de configuración inicial. |
| `LanguageSelector` | Selección de idioma con nombre visible. |
| `ProfessionSelector` | Selección de profesión. |
| `CefrLevelSelector` | Selección A1–C2. |
| `ExerciseCard` | Resumen de ejercicio y acción de inicio. |
| `WeeklyProgress` | Actividad semanal medida. |
| `LearningPath` / `LearningPathNode` | Ruta con estados completado, recomendado y disponible. |
| `PhaseIndicator` | Fase actual del reproductor. |
| `AudioPlayer` | Play/pause, progreso, tiempo y velocidad cuando corresponda. |
| `TranscriptText` | Texto segmentado y sincronizado. |
| `GlossarySheet` | Definición contextual. |
| `WordToken` | Presentación visual de palabra y estado de reconocimiento. |
| `MicrophoneStatus` | Estado real de captura/ASR. |
| `SegmentProgress` | Progreso del segmento actual. |
| `EmptyState` / `ErrorState` | Ausencia de contenido y recuperación. |

Los componentes deben recibir estados explícitos. No deben inferir el progreso a partir de estilos, etiquetas o contenido textual.

## 11. Requisitos no funcionales

| ID | Área | Requisito | Estado |
|---|---|---|---|
| NFR-001 | Latencia ASR | El feedback debe sentirse sincronizado con el habla. Objetivo del piloto: p50 ≤ 500–800 ms y p95 ≤ 1.5 s en Android Chrome (por validar en spike). | Provisional |
| NFR-002 | Precisión | Falsos positivos < 5–8 % y falsos negativos < 20–25 % medidos sobre corpus de prueba en francés con acentos diversos. | Provisional |
| NFR-003 | Compatibilidad | Flujo completo validado en **Android Chrome** como plataforma objetivo del piloto (`DEC-029`). Otros navegadores conservan avance manual si ASR no está disponible. | Accepted |
| NFR-004 | Privacidad | No se almacena audio del usuario en servidor ni en disco persistente (`DEC-026`). Documentar en `SCR-011` si el audio sale en tiempo real hacia el proveedor ASR elegido. | Accepted |
| NFR-005 | Seguridad | Proteger claves de proveedores; nunca incluir secretos de API en el cliente. | Must / Draft |
| NFR-006 | Rendimiento | La captura y las actualizaciones de tokens no deben bloquear reproducción ni interacción. | Must / Draft |
| NFR-007 | Recursos | Medir memoria, CPU/GPU, batería y tamaño de descarga de modelos locales en dispositivos objetivo. | Open |
| NFR-008 | Resiliencia | El fallo de ASR no debe corromper la sesión ni impedir avance manual. | Must / Draft |
| NFR-009 | Audio | Los ejercicios publicados deben cargar, reproducirse y mantener sincronización entre texto, segmentos y audio. | Must / Draft |
| NFR-010 | Accesibilidad | Verificar contraste, teclado, lectores de pantalla, escalado y movimiento reducido. | Must / Draft |
| NFR-011 | Observabilidad | Registrar errores técnicos y métricas agregadas necesarias para diagnosticar fallos, evitando almacenar audio personal innecesariamente. | Should / Open |
| NFR-012 | Coste | Medir coste por minuto/ejercicio de TTS y servicios ASR remotos antes de elegir proveedor. | Open |
| NFR-013 | Offline | Arquitectura *local-first*: progreso en IndexedDB y ejercicios cacheados disponibles sin conexión; ASR sujeto al motor elegido con fallback manual (`DEC-025`). | Accepted |
| NFR-014 | Mantenibilidad lingüística | Las reglas de normalización y matching deben estar separadas por idioma y cubiertas por tests de regresión. | Must / Draft |
| NFR-015 | Integridad de contenido | Publicación debe fallar si faltan audio, transcripción o marcas temporales obligatorias. | Must / Draft |

## 12. Criterios de aceptación

### AC-001 — Preferencias de onboarding

**Given** que el usuario no ha completado idioma, profesión y nivel.

**When** intenta continuar.

**Then** el sistema indica las selecciones pendientes y no avanza hasta que estén completas.

### AC-002 — Catálogo filtrado

**Given** preferencias válidas.

**When** el usuario abre el catálogo.

**Then** se muestran solo ejercicios publicados compatibles con idioma, profesión y nivel.

### AC-003 — Catálogo sin resultados

**Given** que no existe contenido publicado para los filtros seleccionados.

**When** el usuario abre el catálogo.

**Then** ve un estado vacío explicativo y puede modificar sus preferencias.

### AC-004 — Flujo de tres fases

**Given** un ejercicio publicado y disponible.

**When** el usuario inicia la práctica.

**Then** puede completar Listening, Read & Understand y Speak en ese orden, con controles de navegación claros.

### AC-005 — Lectura sincronizada

**Given** un ejercicio con marcas temporales válidas.

**When** el usuario reproduce el audio en Reading.

**Then** el segmento o palabra correspondiente se destaca según la posición de reproducción.

### AC-006 — Glosario contextual

**Given** una palabra con entrada de glosario.

**When** el usuario la selecciona.

**Then** se abre la definición sin perder la posición de lectura y al cerrar vuelve al mismo contexto.

### AC-007 — Feedback palabra a palabra durante la intervención

**Given** que el usuario está hablando durante la fase Speaking y el motor ASR produce resultados parciales o incrementales.

**When** el matching confirma una palabra con evidencia suficiente.

**Then** esa palabra adopta el estado visual detectada durante la intervención, el contador se actualiza y la interfaz no espera necesariamente al cierre completo de la frase. La latencia máxima aceptable debe definirse y medirse antes de aprobar el motor ASR.

### AC-008 — No reconocimiento

**Given** que una palabra no se reconoce o el resultado es incierto.

**When** la interfaz actualiza el segmento.

**Then** la palabra permanece neutral y no se presenta como un error del usuario.

### AC-009 — Continuar manualmente

**Given** que ASR no está disponible o el usuario no alcanza el umbral.

**When** pulsa «Continuar».

**Then** avanza sin bloqueo y el progreso distingue el avance manual del reconocimiento, si esa distinción está habilitada.

### AC-010 — Permiso denegado

**Given** que el usuario deniega el micrófono.

**When** entra en Speaking.

**Then** recibe una explicación y puede continuar manualmente sin activar captura.

### AC-011 — Cierre con métricas honestas

**Given** que el usuario termina el ejercicio.

**When** se muestra SCR-009.

**Then** las cifras corresponden a datos medidos y distinguen duración total de tiempo de voz.

### AC-012 — Recuperación de audio/captura

**Given** que ocurre una interrupción recuperable de reproducción o captura.

**When** el sistema recupera o informa el fallo.

**Then** detiene recursos activos de forma segura y conserva el progreso ya confirmado.

### AC-013 — Adaptación móvil

**Given** una pantalla móvil estrecha y una frase larga.

**When** el usuario visualiza Reading o Speaking.

**Then** el texto se envuelve sin recorte ni scroll horizontal de pantalla completa y el CTA permanece accesible.

### AC-014 — Palabras y normalización lingüística

**Given** texto objetivo y transcripción con variantes contempladas para el idioma.

**When** se ejecuta matching.

**Then** aplica reglas lingüísticas explícitas y tests por idioma, sin asumir que reglas francesas son universales.

### AC-015 — Validación de feedback incremental

**Given** un dispositivo y navegador incluidos en la matriz de soporte.

**When** el usuario pronuncia una frase de prueba con pausas y ritmo natural.

**Then** el sistema actualiza los estados de palabras durante la intervención dentro del objetivo de latencia definido para el MVP, no genera resaltados inestables o falsos positivos por resultados parciales y conserva la opción de avance manual. El valor objetivo se debe fijar en el spike de ASR antes del desarrollo completo.

### AC-016 — Aislamiento entre audio de referencia y captura

**Given** que el usuario termina de escuchar la frase de referencia.

**When** comienza la captura del micrófono para responder.

**Then** el audio de referencia se encuentra detenido o pausado y no puede contaminar el audio que se analiza como respuesta del usuario.

## 13. Riesgos y preguntas abiertas

| ID | Pregunta/riesgo | Por qué importa | Siguiente evidencia necesaria |
|---|---|---|---|
| OPEN-001 | ¿Qué motor ASR gana el spike en Android Chrome? | Es la experiencia diferencial y no está demostrada por los repositorios previos. | Spike comparativo streaming remoto vs. Web Speech API en Android Chrome (`DEC-011`, `DEC-031`). |
| OPEN-002 | ¿Qué soporte real ofrece iOS Safari/PWA tras reproducir audio? | Importante para expansión post-piloto; diferido tras `DEC-029`. | Prueba física en iPhone cuando se amplíe la matriz más allá de Android Chrome. |
| OPEN-003 | ¿La regla de 2 parciales consecutivos + *sticky* evita parpadeos? | Evita falsos positivos y saltos visuales (`DEC-031`). | Validación en el spike de ASR con frases reales en francés. |
| OPEN-004 | ¿Cómo se adapta `wordMatch.ts` al piloto de francés tecnológico? | `wordMatch.ts` ya cubre francés general, pero requiere términos técnicos, anglicismos y segmentos de 6–14 palabras. | Corpus de pruebas unitarias para el catálogo de Tecnología en francés. |
| OPEN-005 | ¿El 70 % es un umbral adecuado? | Afecta sensación de progreso y métricas. | Calibración con usuarios sobre las primeras sesiones en francés. |
| OPEN-006 | Política de privacidad y retención de voz. | **Cerrado (`DEC-026`)**: cero almacenamiento de audio; solo métricas locales; falta verificar términos del proveedor ASR elegido. | Confirmar cláusulas de no retención del proveedor elegido en el spike. |
| OPEN-007 | ¿Hace falta cuenta/sincronización en el MVP? | **Cerrado (`DEC-025`)**: *local-first* sin login obligatorio en el MVP. | Evaluar necesidad de sync en v2 según uso real. |
| OPEN-008 | ¿Qué funciones se mantienen offline? | **Cerrado (`DEC-025`, `NFR-013`)**: progreso y audios cacheados offline; ASR remoto avisa y permite avance manual sin red. | Probar estados sin conexión en Android Chrome. |
| OPEN-009 | ¿Qué proveedor TTS en nube se utilizará? | Calidad, coste, consistencia y timestamps por segmento (`DEC-015`). | Validar muestras de francés tecnológico con Gemini TTS frente a alternativa. |
| OPEN-010 | ¿Quién prepara y publica contenido? | **Cerrado (`DEC-030`)**: pipeline *Content-as-Code* en Git con revisión humana y script validador. | Implementar esquema JSON y script CLI de validación. |
| OPEN-011 | ¿Cómo se versionan audio, texto y timestamps? | **Mitigado (`DEC-015`, `DEC-030`)**: audio generado por segmento y versionado en Git junto al JSON. | Definir esquema exacto de `ContentItem`/`Segment` y hash/versión de audio. |
| OPEN-012 | ¿Qué navegadores/dispositivos se consideran soportados? | **Cerrado (`DEC-029`)**: **Android Chrome** para todo el piloto. | Verificar flujo completo en dispositivo Android físico. |

## 14. Regla de mantenimiento

- Antes de implementar una pantalla, revisar su `SCR`, requisitos asociados y criterios `AC`.
- Cada requisito debe poder vincularse a una necesidad o decisión del producto.
- Las decisiones sobre proveedores, frameworks, bases de datos o hosting no deben aparecer como requisitos funcionales salvo que se aprueben explícitamente.
- Los comportamientos observados en repositorios anteriores no se convierten automáticamente en requisitos del nuevo producto.
- Si una recomendación UX modifica una decisión aprobada, actualizar primero `DECISIONS.md`.
- Mantener este archivo como la fuente de verdad de requisitos funcionales, de contenido y UX/UI.
