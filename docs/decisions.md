# Gym Tracker — Registro de decisiones

Registro de las decisiones técnicas y de producto del proyecto. Cada decisión incluye el **por qué**, para poder revisarla en el futuro con el contexto en que se tomó.

- **Última actualización:** 2026-12-12
- **Estado del proyecto:** diseño de dominio cerrado; próxima etapa: capa de datos.

> Cuando una decisión cambie, no se borra: se mueve a la sección *Descartadas* con el motivo del cambio.

---

## 1. Alcance y uso

| # | Decisión | Por qué |
|---|---|---|
| 1 | App personal, sin backend, autenticación ni sincronización en la nube. | Es el mínimo necesario para el uso real; agregar infraestructura sin necesidad suma mantenimiento. |
| 2 | Usuarias: dos personas, cada una en su propio iPhone, con datos independientes. Sin perfiles. | Cada instalación tiene su propio almacenamiento; el modelo no necesita saber que existe otra persona. |
| 3 | Orden del MVP: ejercicios → rutinas → registro de sesión → historial → progreso mínimo (récords y última carga). | Cada etapa depende de la anterior; el progreso se calcula a partir de lo registrado. |
| 4 | Sin entrenamientos libres: toda sesión parte de una rutina. | No es un caso de uso real; simplifica el modelo (rutina y objetivos obligatorios en la sesión). |
| 5 | Sin series de calentamiento. | No se registran en la práctica; evita lógica para excluirlas de los récords. |

## 2. Plataforma y distribución

| # | Decisión | Por qué |
|---|---|---|
| 6 | Distribución como PWA, instalada desde Safari ("Agregar a pantalla de inicio"). | Sin Apple Developer Program, una app nativa vence a los 7 días y hay que reinstalarla en dos teléfonos para siempre. La PWA no requiere mantenimiento recurrente. |
| 7 | Hosting estático gratuito con deploy automático desde GitHub. Proveedor a elegir en su etapa. | Publicar una versión nueva es hacer push; ambas usuarias la reciben al abrir la app. |
| 8 | Soporte offline con el service worker oficial de Angular. | La señal en el gimnasio puede ser mala; solución oficial, sin librerías extra. |
| 9 | Capacitor se mantiene en el proyecto, sin uso por ahora. | Quitarlo sería un cambio de stack sin beneficio; deja abierta una versión nativa a futuro. |
| 10 | Regla de uso: abrir siempre desde el ícono, nunca desde Safari, y no borrar el ícono sin exportar antes. | Los datos de la PWA están aislados de Safari y se pierden si se borra la app. |

## 3. Arquitectura

| # | Decisión | Por qué |
|---|---|---|
| 11 | Componentes standalone. Estructura `core/` + `shared/` + `features/` (`exercises`, `routines`, `workouts`, `progress`). | Organización por áreas de negocio; `shared/` solo recibe lo que usan dos o más features. |
| 12 | Modelos de dominio centralizados en `core/models/`. | Las entidades se cruzan entre features; si vivieran en cada feature, `core` dependería de `features` (dirección invertida). |
| 13 | Acceso a datos mediante un repositorio abstracto; ninguna pantalla toca el almacenamiento. | Cambiar el mecanismo de persistencia afecta una sola clase (ya pasó: de filesystem nativo a IndexedDB). |
| 14 | Estado en servicios con signals, sin NgRx. *(Pendiente: confirmar versión de Angular.)* | Suficiente para una app personal; las pantallas se actualizan solas al volver a un tab. |
| 15 | Tabs: **Entrenar**, **Ejercicios**, **Progreso**. Sesión en curso a pantalla completa fuera de los tabs. Ficha de ejercicio como modal tipo sheet reutilizable (biblioteca, rutina y sesión en curso). | Evita salir de la sesión por error; la ficha se consulta sin perder el contexto del entrenamiento. |
| 16 | La pestaña Entrenar prioriza: sesión en curso → rutina del día → descanso (con opción de elegir otra rutina). | Al abrir la app, lo que hay que hacer está a un toque. |
| 17 | Convenciones: código en inglés y UI en español; arrays nunca opcionales; fechas en ISO; UUID para IDs generados en la app; `inject()`; control flow nuevo (`@if`, `@for`); Conventional Commits. | Consistencia; menos chequeos de `undefined`; fechas serializables y comparables. |

## 4. Persistencia y backup

| # | Decisión | Por qué |
|---|---|---|
| 18 | Un único documento `AppData` con `schemaVersion`: rutinas, sesiones y plan semanal. Los ejercicios no se guardan ahí. | El volumen es chico (cientos de KB en años); el backup es un solo archivo; `schemaVersion` permite migrar datos cuando cambie el modelo. |
| 19 | Almacenamiento en IndexedDB, solicitando persistencia (`navigator.storage.persist()`), cargado en memoria al iniciar. | Es el almacenamiento estructurado de la web; las PWA de pantalla de inicio en iOS están exentas del borrado a 7 días. |
| 20 | Una sola sesión en curso a la vez, retomable. Se guarda cada vez que se completa una serie. | Si iOS cierra la app durante el descanso, no se pierde nada. |
| 21 | Export de backup en JSON (con fecha en el nombre) como red de seguridad principal, import validado y aviso de "último backup hace X días". Todo en el MVP. | No está confirmado que el backup de iCloud cubra los datos de una PWA; el historial es lo único irrecuperable. |

## 5. Ejercicios

| # | Decisión | Por qué |
|---|---|---|
| 22 | El contenido de los ejercicios vive en el seed (fuente de verdad); en la app es de solo lectura. | Evita construir el formulario más complejo de la app antes de tener lo central; no hay que sincronizar seed y datos. |
| 23 | Seed como archivo TypeScript tipado (`readonly Exercise[]`), solo con los ejercicios que se hacen hoy. | Se edita a mano: el compilador detecta errores antes de que lleguen al teléfono. |
| 24 | IDs del seed legibles (ej. `press-banca-barra`) y permanentes. Una referencia rota se muestra como "ejercicio no disponible". | Las rutinas referencian ejercicios por ID; el historial no se ve afectado porque guarda snapshots. |
| 25 | Campos de `Exercise`: nombre, músculo principal, músculos secundarios (lista cerrada), equipamiento, tipo de registro, unilateral, descripción, indicaciones, errores frecuentes y `videoUrl`. | Lista cerrada de músculos para filtrar y calcular sin inconsistencias; técnica en listas cortas, legibles entre series. |
| 26 | El video es un link al Short que se abre fuera de la app. | Es lo necesario; el reproductor embebido de YouTube falla en iOS. |
| 27 | Tipos de registro: peso + reps y peso corporal + reps (con lastre opcional). *(Duración: según la lista de ejercicios.)* | Cubre los ejercicios reales sin anticipar casos que no existen. |
| 28 | Ejercicios unilaterales: reps registradas por lado, en un solo valor. | Registrar cada lado por separado duplica la UI con poco beneficio. |
| 29 | Peso siempre en kg. En mancuernas, peso por mancuerna, con la aclaración derivada del equipamiento. | Unidad canónica sin conversiones; una convención fija evita comparar mal los récords. |

## 6. Rutinas y plan semanal

| # | Decisión | Por qué |
|---|---|---|
| 30 | Rutinas creadas y editadas en la app, eligiendo solo ejercicios del seed. Orden por posición en la lista (arrastrable), series objetivo y rango de reps (ej. 8–12). | El rango es la forma habitual de prescribir y sirve para decidir cuándo subir peso. |
| 31 | Plan semanal como estructura separada (`Record<Weekday, routineId \| null>`), días como texto, semana desde el lunes. | Un lugar por día hace imposible asignar dos rutinas al mismo día; el descanso es explícito; evita errores con `getDay()` (domingo = 0). |
| 32 | El día asignado es una sugerencia: cualquier rutina se puede hacer cualquier día. | Permite recuperar un día perdido. |
| 33 | Borrar una rutina asignada deja ese día como descanso. | Mantiene la integridad del plan; lo garantiza el servicio, no la pantalla. |

## 7. Sesiones y series

| # | Decisión | Por qué |
|---|---|---|
| 34 | Al iniciar, la sesión copia la rutina con snapshots (nombre de la rutina; nombre, tipo, equipamiento y unilateral de cada ejercicio; objetivos). | La rutina es una intención, la sesión es un hecho: ninguna edición posterior altera el historial. |
| 35 | Durante la sesión se modifican series, reps y peso, pero no se agregan ejercicios fuera de la rutina. *(Asumido; a confirmar.)* | Mantiene el flujo simple. |
| 36 | Series con estado pendiente / completada, prellenadas con "la última vez". | Repetir lo de la vez anterior cuesta un toque. |
| 37 | Una serie existe en el historial solo cuando se completa. Se puede editar o eliminar, incluso con la sesión cerrada. | Corregir el historial es legítimo. |
| 38 | Al finalizar, las series pendientes se descartan con un aviso. | Evita ruido en el historial. |
| 39 | Solo las series completadas cuentan para historial, récords y progreso. | Las series pregeneradas y no hechas no deben afectar las estadísticas. |
| 40 | "La última vez" se calcula por ejercicio, en cualquier rutina. | La fuerza en un ejercicio es una sola, no depende de la rutina. |

## 8. Experiencia durante el entrenamiento

| # | Decisión | Por qué |
|---|---|---|
| 41 | Series prellenadas, "la última vez" siempre visible, steppers de ±2,5 kg / ±1 rep, teclado numérico y áreas táctiles grandes. | Se usa con las manos cansadas y entre series: cada toque cuenta. |

## 9. Postergado conscientemente

Fuera del MVP, a reevaluar con la app en uso: gráficos, timer de descanso, mantener la pantalla encendida, registro separado izquierda/derecha, libras, actualizar la rutina desde una sesión, formulario de alta y edición de ejercicios en la app.

---

## Descartadas

| Decisión descartada | Reemplazo | Motivo |
|---|---|---|
| Instalación nativa en iPhone con Xcode | PWA (#6) | Con firma gratuita, reinstalar dos teléfonos cada 7 días no es sostenible. |
| Archivo JSON con `@capacitor/filesystem` | IndexedDB (#19) | Consecuencia de pasar a PWA. |
| Backup automático de iCloud como capa confiable | Export manual (#21) | No está confirmado que cubra los datos de una PWA. |
| Ejercicios guardados en `AppData`, campos `archived` y `source`, merge del seed | Seed como fuente de verdad (#22) | Los ejercicios son de solo lectura; no hay nada que sincronizar. |
| Guardar ID del video y segundo de inicio | `videoUrl` (#26) | Con un link externo a un Short, la URL alcanza. |
| Reproductor de YouTube embebido | Link externo (#26) | No es necesario y falla en iOS (error 153 en WebViews). |
| Modelos dentro de cada feature | `core/models/` (#12) | Invertía la dirección de dependencias. |
| Perfiles de usuario | Un teléfono por persona (#2) | Cada una usa su propio iPhone. |

## Pendientes

- [ ] Salida de `ionic info` (confirma la versión de Angular y el uso de signals).
- [ ] Lista de ejercicios de ambas usuarias con links a los Shorts (define si hace falta el tipo "duración").
- [ ] Confirmar la decisión #35.
- [ ] Elegir el hosting (etapa de deploy).
