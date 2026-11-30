
# Presentación escrita de TaskFlow

## 1. Proyecto

- **Repositorio:** https://github.com/RubenMero/taskflow
- **APK:** [Descargar TaskFlow v1.0.0](https://github.com/RubenMero/taskflow/releases/tag/v1.0.0)
- **Problema que resuelve:** TaskFlow permite organizar actividades académicas, registrar tareas y controlar su cumplimiento. Facilita la identificación de tareas pendientes y completadas para mejorar la organización de las entregas semanales.
- **Usuario objetivo:** estudiantes que necesitan organizar sus actividades académicas.
- **Historial:** el repositorio cuenta con al menos 16 commits remotos correspondientes al desarrollo del proyecto.

## 2. Resultado de la aplicación

### Listado remoto de tareas

![Listado remoto de tareas](capturas/01-lista.png)

La pantalla muestra las tareas obtenidas desde la API, incluyendo su título, prioridad y estado.

### Detalle de una tarea

![Detalle de una tarea](capturas/02-detalle.png)

Permite consultar la información de una tarea seleccionada y gestionar su estado.

### Formulario y validación

![Formulario y validación](capturas/03-formulario.png)

El formulario permite registrar tareas y valida los campos obligatorios antes de guardar.

### Error recuperable y Reintentar

![Error recuperable y Reintentar](capturas/04-error.png)

Cuando ocurre un problema de conexión, la aplicación muestra un mensaje de error y permite recuperar la lista mediante el botón Reintentar.

## 3. Cómo funciona

### Arquitectura

TaskFlow utiliza MVVM, Repository, Provider y ChangeNotifier para separar la interfaz, la lógica y el acceso a los datos.

El flujo de funcionamiento es:

View → ViewModel → Repository → TaskApiService → API.

### API y endpoints utilizados

La aplicación utiliza JSONPlaceholder mediante la librería Dio.

- URL base: https://jsonplaceholder.typicode.com
- Usuario de prueba: `userId = 1`.
- Tiempo máximo configurado para conexión y recepción: 10 segundos cada uno.

| Método | Endpoint | Función |
|---|---|---|
| GET | /todos?userId=1 | Consultar tareas del usuario |
| POST | /todos | Simular la creación de una tarea |
| PATCH | /todos/:id | Simular la actualización de una tarea |
| DELETE | /todos/:id | Simular la eliminación de una tarea |

Los campos recibidos desde la API son `id`, `userId`, `title` y `completed`.

### Flujo comprobado

Se comprobó la consulta remota de tareas, la visualización del detalle, la creación, edición y eliminación de tareas, la búsqueda, los filtros y el manejo de errores.

También se verificó el almacenamiento local del nombre del usuario mediante SharedPreferences.

### Pruebas

Se realizaron las siguientes comprobaciones:

- `dart format lib test`: formato del código completado.
- `flutter analyze`: sin errores ni advertencias.
- `flutter test`: pruebas automáticas superadas.
- `flutter build apk --release`: APK generado correctamente.
- `flutter install --release`: instalación exitosa en un teléfono Android Infinix X6886.

Se realizaron pruebas de aceptación directamente desde el APK instalado.

### Limitaciones conocidas

- JSONPlaceholder es una API de prueba que simula las operaciones de creación, actualización y eliminación.
- Los cambios realizados no se almacenan permanentemente en el servidor.
- La consulta remota requiere conexión a Internet.
- El servicio API no envía los campos de descripción y prioridad al servidor.
- El nombre del usuario se almacena localmente y no corresponde a un sistema de autenticación.
