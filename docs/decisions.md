# Gym Tracker — Decisiones

Última actualización: 2026-12-12

## Cómo usar este archivo

- Cada decisión es un punto: **qué se decidió**, y debajo, *por qué*.
- Para agregar una decisión: copiá un punto existente de la sección que corresponda y editalo.
- Si una decisión cambia, no la borres: movela a **Descartadas** con el motivo.
- Actualizá este archivo en el mismo commit que el código que lo implementa.

---

## Stack verificado

- Angular 22.3
- Ionic Framework 9.1
- Capacitor 9.2 (solo core, sin plataformas nativas)
- Node 26
- Detección de cambios: zoneless (sin Zone.js)

---

## Alcance

- **App personal, sin backend, login ni nube.**
  *Por qué:* alcanza para el uso real y no suma infraestructura que mantener.

- **La usamos dos personas, cada una en su iPhone, con datos separados. Sin perfiles.**
  *Por qué:* cada instalación tiene su propio almacenamiento; la app no necesita saber que hay otra persona.

- **Orden del MVP:** ejercicios → rutinas → registrar sesión → historial → progreso mínimo (récords y última carga).
  *Por qué:* cada etapa depende de la anterior; el progreso se calcula a partir de lo registrado.

- **No hay entrenamientos libres:** toda sesión sale de una rutina.
  *Por qué:* no lo usamos, y simplifica el modelo.

- **No se registran series de calentamiento.**
  *Por qué:* no las anotamos en la práctica.

---

## Plataforma

- **Se usa como PWA**, instalada desde Safari con "Agregar a pantalla de inicio".
  *Por qué:* sin pagar el Apple Developer Program, una app nativa deja de abrir a los 7 días; con la PWA no hay que reinstalar nada.

- **Hosting estático gratuito con deploy automático desde GitHub** (proveedor a elegir).
  *Por qué:* hacer push publica la nueva versión para las dos.

- **Funciona offline** con el service worker oficial de Angular.
  *Por qué:* en el gimnasio puede no haber señal.

- **Capacitor queda en el proyecto, sin usarlo por ahora.**
  *Por qué:* quitarlo no aporta nada y deja abierta una app nativa a futuro.

- **Regla de uso:** abrir siempre desde el ícono (nunca desde Safari) y no borrar el ícono sin exportar antes.
  *Por qué:* los datos de la PWA están separados de Safari y se pierden si se borra la app.

---

## Arquitectura

- **Estructura de carpetas:** `core/` + `shared/` + `features/` (`exercises`, `routines`, `workouts`, `progress`).
  *Por qué:* organización por área de negocio. A `shared/` solo va lo que usan dos o más features.

- **Los modelos de dominio van en `core/models/`.**
  *Por qué:* las entidades se usan en varias features; las features dependen de `core`, nunca al revés.

- **Ninguna pantalla accede al almacenamiento: todo pasa por un repositorio.**
  *Por qué:* si cambia la forma de guardar datos, se modifica una sola clase.

- **El estado vive en servicios con signals. Sin NgRx.**
  *Por qué:* es la herramienta estándar en Angular 22 y alcanza para una app personal.

- **App zoneless: todo lo que se muestra en un template sale de un signal** (o, excepcionalmente, de un observable con `async` pipe).
  *Por qué:* sin Zone.js, la pantalla solo se actualiza cuando algo le avisa. Un dato en una propiedad común no se refresca.

- **Los componentes de Ionic se importan desde `@ionic/angular`. Nunca desde `@ionic/angular/standalone`.**
  *Por qué:* en Ionic 9 standalone es la ruta por defecto. La ruta `/standalone` es de versiones anteriores y es la que suelen generar las IA.

- **Navegación:**
  - Tres tabs: Entrenar, Ejercicios y Progreso.
  - La sesión en curso se abre a pantalla completa, fuera de los tabs.
  - La ficha del ejercicio es un modal tipo sheet, reutilizable desde la biblioteca, la rutina y la sesión.

  *Por qué:* no salir de la sesión por error, y consultar la técnica sin perder el lugar.

- **Al abrir la pestaña Entrenar:** sesión en curso → rutina del día → descanso (con opción de elegir otra rutina).
  *Por qué:* lo que hay que hacer queda a un toque.

- **Convenciones de código:**
  - código en inglés, textos de la app en español;
  - los arrays nunca son opcionales (vacío = `[]`);
  - fechas en formato ISO;
  - IDs generados con UUID;
  - `inject()` y control flow nuevo (`@if`, `@for`);
  - commits con Conventional Commits (`feat:`, `fix:`, `docs:`...).

---

## Datos y backup

- **Todo se guarda en un único documento (`AppData`) con número de versión:** rutinas, sesiones y plan semanal. Los ejercicios no van ahí.
  *Por qué:* son pocos datos; el backup es un solo archivo; el número de versión permite migrar si cambia el modelo.

- **Se guarda en IndexedDB, pidiendo almacenamiento persistente, y se carga en memoria al abrir la app.**
  *Por qué:* es el almacenamiento de datos de la web. Las PWA de pantalla de inicio en iOS no tienen el borrado a 7 días.

- **Solo puede haber una sesión en curso. Se guarda cada vez que completás una serie y se puede retomar.**
  *Por qué:* si el iPhone cierra la app durante el descanso, no se pierde nada.

- **El backup es manual y está en el MVP:**
  - exportar a un archivo JSON con la fecha en el nombre;
  - importar con validación;
  - aviso de "último backup hace X días".

  *Por qué:* es la única protección confirmada del historial, que no se puede recuperar de otra forma.

---

## Ejercicios

- **Los ejercicios viven en un archivo del código (el seed). En la app son de solo lectura.**
  *Por qué:* evita construir el formulario más complejo de la app antes de tener lo importante.

- **El seed es un archivo TypeScript tipado, con solo los ejercicios que hacemos hoy.**
  *Por qué:* si me equivoco al escribirlo, el proyecto no compila y me entero antes de que llegue al teléfono.

- **Cada ejercicio tiene un ID legible (ej. `press-banca-barra`) que nunca se cambia ni se borra.**
  *Por qué:* las rutinas apuntan a ese ID. Si falta, la app muestra "ejercicio no disponible", y el historial no se rompe.

- **Datos de cada ejercicio:**
  - nombre;
  - músculo principal y músculos secundarios (de una lista fija);
  - equipamiento;
  - tipo de registro;
  - si es unilateral;
  - descripción;
  - indicaciones técnicas;
  - errores frecuentes;
  - link al video.

  *Por qué:* la lista fija de músculos evita escribir lo mismo de dos formas. La técnica va en listas cortas para leerla rápido entre series.

- **El video es un link a un Short de YouTube que se abre fuera de la app.**
  *Por qué:* alcanza, y el reproductor embebido de YouTube falla en iOS.

- **Tipos de registro:** peso + reps, y peso corporal + reps (con lastre opcional).
  *Por qué:* cubre los ejercicios reales. "Duración" se agrega solo si la lista lo necesita.

- **Ejercicios unilaterales: las reps se anotan por lado, en un solo número.**
  *Por qué:* anotar cada lado por separado complica la pantalla y aporta poco.

- **El peso siempre en kg. En mancuernas, el peso de una mancuerna** (la app lo aclara sola según el equipamiento).
  *Por qué:* una sola unidad y una convención fija para que los récords sean comparables.

---

## Rutinas y semana

- **Las rutinas se crean y editan en la app, eligiendo solo ejercicios del seed.** Cada ejercicio de la rutina tiene:
  - su posición (se reordena arrastrando);
  - series objetivo;
  - rango de reps (ej. 8–12).

  *Por qué:* el rango es la forma habitual de planificar y sirve para saber cuándo subir peso.

- **El plan semanal es aparte de las rutinas:** cada día tiene una rutina o es descanso.
  *Por qué:* así es imposible asignar dos rutinas al mismo día, y cambiar el plan no toca las rutinas.

- **Los días se guardan como texto (`monday`...) y la semana empieza el lunes.**
  *Por qué:* JavaScript cuenta los días desde el domingo (0), y eso causa errores.

- **El día asignado es una sugerencia: cualquier rutina se puede hacer cualquier día.**
  *Por qué:* para poder recuperar un día perdido.

- **Si se borra una rutina asignada, ese día queda como descanso.**
  *Por qué:* el plan nunca apunta a una rutina que no existe.

---

## Sesiones y series

- **Al empezar, la sesión copia la rutina** (nombres, objetivos y datos de cada ejercicio).
  *Por qué:* la rutina es el plan y la sesión es lo que pasó. Cambiar la rutina después nunca altera el historial.

- **En la sesión se cambian series, reps y peso, pero no se agregan ejercicios fuera de la rutina.** *(A confirmar.)*
  *Por qué:* mantiene el flujo simple.

- **Las series están pendientes o completadas, y vienen prellenadas con lo de la última vez.**
  *Por qué:* si repetís lo mismo, registrar una serie es un solo toque.

- **Una serie existe en el historial solo cuando la completás.** Se puede editar o borrar, incluso con la sesión cerrada.
  *Por qué:* corregir un error del historial tiene que ser posible.

- **Al terminar, las series pendientes se descartan, con un aviso.**
  *Por qué:* evita series fantasma en el historial.

- **Solo las series completadas cuentan para historial, récords y progreso.**

- **"La última vez" se calcula por ejercicio, sin importar la rutina.**
  *Por qué:* tu fuerza en un ejercicio es una sola.

---

## Pantalla de entrenamiento

- **Debe tener:**
  - series prellenadas;
  - "la última vez" siempre visible;
  - botones de ±2,5 kg y ±1 rep;
  - teclado numérico;
  - botones grandes.

  *Por qué:* se usa con las manos cansadas y entre series.

---

## Para más adelante (fuera del MVP)

- Gráficos de progreso
- Timer de descanso
- Mantener la pantalla encendida
- Anotar izquierda y derecha por separado
- Libras
- Actualizar la rutina desde una sesión
- Formulario para crear o editar ejercicios en la app
- Quitar los plugins de Capacitor que trajo la plantilla

---

## Descartadas

- **App nativa instalada con Xcode** → reemplazada por la PWA.
  *Motivo:* con firma gratuita habría que reinstalar dos teléfonos cada 7 días.

- **Guardar datos en un archivo con `@capacitor/filesystem`** → reemplazado por IndexedDB.
  *Motivo:* consecuencia de pasar a PWA.

- **Backup automático de iCloud como protección principal** → reemplazado por el export manual.
  *Motivo:* no está confirmado que cubra los datos de una PWA.

- **Ejercicios guardados en los datos de la app (con campos `archived` y `source`)** → reemplazado por el seed.
  *Motivo:* los ejercicios son de solo lectura; no hay nada que sincronizar.

- **Guardar el ID del video y un segundo de inicio** → reemplazado por el link.
  *Motivo:* para abrir un Short afuera alcanza con la URL.

- **Reproductor de YouTube dentro de la app** → reemplazado por el link externo.
  *Motivo:* no hace falta, y falla en iOS (error 153).

- **Modelos dentro de cada feature** → reemplazado por `core/models/`.
  *Motivo:* invertía la dirección de las dependencias.

- **Perfiles de usuario** → reemplazado por un teléfono por persona.
  *Motivo:* cada una usa su propio iPhone.

- **Importar Ionic desde `@ionic/angular/standalone`** → reemplazado por `@ionic/angular`.
  *Motivo:* la ruta cambió en Ionic 9.

---

## Pendientes

- [x] Verificar versiones del stack (`ionic info`)
- [ ] Lista de ejercicios de las dos, con links (define si hace falta "duración")
- [ ] Confirmar: ¿se pueden agregar ejercicios fuera de la rutina durante la sesión?
- [ ] Elegir hosting
