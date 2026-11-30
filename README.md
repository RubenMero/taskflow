# taskflow

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.


## Alcance de TaskFlow

Problema: necesito organizar actividades académicas y saber cuáles faltan.
Usuario objetivo: estudiante que planifica entregas semanales.

### Historias de usuario y criterios de aceptación
1. Como estudiante, quiero listar mis tareas para ver qué debo hacer.
   Criterio: la lista muestra título, prioridad y estado de cada tarea.
2. Como estudiante, quiero abrir una tarea para leer su descripción.
   Criterio: al tocar una tarjeta aparece el detalle de la tarea elegida.
3. Como estudiante, quiero crear una tarea para registrar un pendiente.
   Criterio: el formulario guarda una tarea válida y la lista la muestra.
4. Como estudiante, quiero editar una tarea para corregir sus datos.
   Criterio: los cambios guardados aparecen en lista y detalle.
5. Como estudiante, quiero eliminar una tarea terminada para limpiar la lista.
   Criterio: después de confirmar, la tarea desaparece de la lista.

### Modelo de datos
Task: id (entero único), title (texto), description (texto),
priority (Alta, Media o Baja), isCompleted (verdadero/falso),
userId (entero que identifica al usuario de prueba).

### Pantallas previstas
Lista: tarjetas de tareas y acción para crear.
Detalle: información completa y futuras acciones de editar o eliminar.
Formulario: campos de título, descripción y prioridad.

### Requisitos no funcionales
La navegación debe tener textos comprensibles.
Un id inexistente debe mostrar un mensaje en vez de cerrar la app.

### Contrato de API que necesitaremos
GET /tasks        listar tareas
GET /tasks/:id    consultar detalle
POST /tasks       crear tarea
PATCH /tasks/:id  actualizar tarea
DELETE /tasks/:id eliminar tarea

La API concreta se elegirá después. Estas rutas son requisitos, no
direcciones de un servidor ya conectado.

## Guardar preferencias pequeñas

Se implementó una pantalla de configuración que permite guardar
y recuperar el nombre del usuario mediante SharedPreferencesAsync.

### Preferencias locales

- Clave de almacenamiento: user_name.
- Nombre predeterminado: Estudiante.
- Lectura y escritura asíncrona mediante async/await.
- Acceso a configuración mediante la ruta /settings.
- Recuperación del nombre después de reiniciar la aplicación.

El nombre se guarda como una preferencia local y no como una
sesión autenticada. No se almacenan contraseñas ni tokens.

### Comprobación de persistencia

1. Se abrió la pantalla de configuración.
2. Se ingresó y guardó un nombre personalizado.
3. Se cerró completamente la aplicación.
4. Se volvió a ejecutar TaskFlow.
5. Se comprobó que el nombre permanecía guardado.

### Pruebas en Google Chrome

Durante las pruebas se detectó que el cambio de puerto impedía
recuperar el nombre guardado. Se solucionó utilizando un puerto
fijo con el siguiente comando:

```shell
flutter run -d chrome --web-port=8080
```

### Resultado

TaskFlow recuerda el nombre del usuario después de cerrar
y volver a abrir la aplicación.

## Búsqueda, filtros y accesibilidad

Se implementaron las siguientes funcionalidades:

- Búsqueda de tareas por título sin distinguir mayúsculas y minúsculas.
- Filtro para mostrar únicamente tareas pendientes.
- Combinación de búsqueda y filtro.
- Mensaje cuando no existen coincidencias.
- Botón para limpiar filtros.
- Etiquetas de accesibilidad mediante tooltip.
- Iconos diferentes para tareas pendientes y completadas.

## Documentación y calidad

## TaskFlow

TaskFlow es una aplicación móvil desarrollada con Flutter que permite organizar actividades académicas, registrar tareas y controlar su estado de cumplimiento.

Está dirigida a estudiantes que necesitan organizar sus actividades y entregas semanales.

### Funcionalidades actuales

- Consultar tareas desde una API remota.
- Visualizar la lista y el detalle de las tareas.
- Crear, editar y eliminar tareas.
- Marcar tareas como completadas o pendientes.
- Buscar tareas por título.
- Filtrar tareas pendientes.
- Manejar estados de carga, error y lista vacía.
- Reintentar una consulta fallida.
- Guardar el nombre del usuario localmente.

## Requisitos

Para ejecutar el proyecto se necesita:

- Flutter SDK.
- Dart SDK, incluido con Flutter.
- Android SDK para ejecutar en Android.
- Visual Studio Code o Android Studio.
- Un emulador, teléfono Android o Google Chrome.
- Conexión a Internet para consultar la API.

## Instalación

1. Descargar o clonar el repositorio de TaskFlow desde GitHub.
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Abrir una terminal desde la raíz del proyecto.
4. Ejecutar `flutter pub get` para instalar las dependencias.
5. Ejecutar `flutter run` para iniciar la aplicación.

Para ejecutar la aplicación en Google Chrome y conservar las preferencias locales, utilizar:

`flutter run -d chrome --web-port=8080`

## Arquitectura

TaskFlow utiliza una arquitectura organizada por funcionalidades, aplicando MVVM, Repository, Provider y ChangeNotifier.

El flujo de datos es:

View → ViewModel → Repository → TaskApiService → API.

### Organización del proyecto

- `lib/main.dart`: punto de entrada de la aplicación.
- `lib/app/`: configuración general, tema y navegación.
- `lib/core/`: manejo de errores, configuración y preferencias locales.
- `lib/features/tasks/data/`: acceso a datos, servicio API e implementación del repositorio.
- `lib/features/tasks/domain/`: modelo Task y contrato del repositorio.
- `lib/features/tasks/presentation/`: pantallas, controles de búsqueda y ViewModel.
- `test/`: pruebas automáticas del proyecto.

### Archivos principales

- `task_list_screen.dart`: muestra la lista de tareas.
- `task_detail_screen.dart`: muestra el detalle de una tarea.
- `task_form_screen.dart`: formulario para registrar y editar tareas.
- `task_search_controls.dart`: controles de búsqueda y filtros.
- `tasks_view_model.dart`: administra los datos y estados de la interfaz.
- `task_api_service.dart`: realiza las consultas HTTP mediante Dio.
- `user_preferences.dart`: guarda y recupera las preferencias del usuario.
- `settings_screen.dart`: permite configurar el nombre del usuario.

### Rutas de navegación

- `/`: pantalla principal de tareas.
- `/task/:id`: detalle de una tarea.
- `/new`: formulario de creación.
- `/settings`: configuración del usuario.

## API y limitaciones

Actualmente TaskFlow utiliza la API de prueba JSONPlaceholder.

URL base: https://jsonplaceholder.typicode.com

### Endpoints de JSONPlaceholder

| Método | Endpoint | Función |
|---|---|---|
| GET | /todos | Consultar tareas |
| GET | /todos?userId=1 | Consultar tareas de un usuario |
| POST | /todos | Simular la creación |
| PATCH | /todos/:id | Simular una actualización |
| DELETE | /todos/:id | Simular la eliminación |

### Campos JSON recibidos

- `id`: identificador de la tarea.
- `userId`: identificador del usuario.
- `title`: título de la tarea.
- `completed`: estado de cumplimiento.

TaskFlow completa los campos de descripción y prioridad que no proporciona la API.

### Limitaciones conocidas

- JSONPlaceholder es una API de prueba.
- Las operaciones de creación, actualización y eliminación son simuladas.
- Los cambios no se guardan permanentemente en el servidor.
- La consulta remota requiere conexión a Internet.
- El nombre del usuario se almacena localmente mediante SharedPreferences.
- La configuración del nombre no representa un sistema de autenticación.

El contrato de API presentado al inicio de este README corresponde a la planificación inicial del proyecto. La API utilizada actualmente es JSONPlaceholder.

## Pruebas

Para comprobar la calidad del código se ejecutaron los siguientes comandos:

- `dart format lib test`
- `flutter analyze`
- `flutter test`

### Resultados

- Formato: 20 archivos revisados y 3 modificados.
- Análisis estático: sin errores ni advertencias.
- Pruebas automáticas: 4 pruebas superadas.

Las pruebas se encuentran en la carpeta `test/`.

## Capturas

Evidencias de las funcionalidades del proyecto:

- Pantalla de lista de tareas.
- Pantalla de detalle.
- Formulario de tareas.
- Manejo de errores y botón Reintentar.
- Búsqueda y filtros.
- Configuración del usuario.
- Resultados del análisis estático y pruebas automáticas.

Las capturas se incorporarán al repositorio como evidencia del funcionamiento de TaskFlow.