
![modelado DDD](https://github.com/user-attachments/assets/2302d455-eb7b-4a0a-a378-e47a2ff52913)

## BC: Usuarios

### TipoRol (Enum)
Define los roles posibles de un usuario: admin o usuarioComun.
Es un Enum porque representa un conjunto finito e inmutable de valores predefinidos.

### PreferenciasNotificación (Value Object)
Atributos: notificacionesMail, notificacionesPantalla, notificacionesInmediatas.
Es un Value Object porque no tiene identidad propia, solo expresa configuraciones de un usuario y puede reemplazarse por otro objeto igual.

### Usuario (Aggregate Root / Entity)
Atributos: id, nombreUsuario, correoElectronico, nombreCompleto, fotoPerfil, tipoRol, estaBorrado, fechaHoraAlta, fechaHoraBaja.
Es un Aggregate Root, pues representa la entidad central del contexto de usuarios y gestiona su ciclo de vida.

### RepositorioUsuarios (Repository)
Métodos: obtenerPorId, obtenerPorNombreUsuario, almacenar, actualizar.
Encapsula el acceso a la persistencia de usuarios, siguiendo el patrón de Repository.


## BC: Destinos Favoritos

### DestinoFavorito (Entity)
Atributos: id, fechaHoraAlta, fechaHoraBaja.
Es una Entity porque tiene identidad única y su ciclo de vida importa (alta y baja).

### RepositorioDestinosFavoritos (Repository)
Métodos: existeDestinoEnLista, obtenerListaUsuario.
Permite consultar y gestionar los destinos favoritos de los usuarios.

## BC: Calificaciones

### Calificacion (Entity)
Atributos: fecha, estrellas, comentario, id.
Es una Entity porque cada calificación tiene identidad propia.

### Destino (Entity)
Atributos: nombre, poblacion, foto, pais, coordenadas, id, cantDadBusquedas.
Es una Entity, ya que cada destino es único y se referencia por su identidad.

### RepositorioDestinos (Repository)
Métodos: agregarDestino, modificarDestino.
Maneja la persistencia de los destinos.

## BC: Notificaciones

### Notificacion (Entity)
Atributos: fechaCreacion, mensaje, titulo, fueLeida, id.
Es una Entity, ya que cada notificación se identifica de manera única y su estado cambia (ej. leída/no leída).

### NotificacionService (Service)
Métodos: enviarNotificacion, enviarEmail.
Es un Domain Service, pues encapsula lógica de negocio que no pertenece a ninguna entidad específica.

### RepositorioNotificaciones (Repository)
Métodos: agregarNotificacion, obtenerNotificacion, actualizarNotificacion.
Gestiona el almacenamiento de notificaciones.

## BC: Administración

### ServicioAdministración (Service)
Métodos: generarReporte, registrarLogError, registrarMetrica, exportarReporte.
Es un Domain Service, centraliza operaciones de administración del sistema.

### Metrica (Entity)
Atributos: nombre, valor, fechaMedicion, id.
Es una Entity, ya que las métricas se identifican y almacenan con un ciclo de vida propio.

### logError (Entity)
Atributos: id, tipo, fechaHora, detalle.
Es una Entity, porque cada error registrado debe ser único para trazabilidad.

### tipoError (Enum)
Valores: api, interno.
Es un Enum, ya que representa un conjunto fijo de tipos de error posibles.

# Relación entre Clases y Bounded Contexts

Usuarios administra la creación, actualización y roles de usuarios.

Destinos Favoritos conecta a los usuarios con los destinos que marcan como favoritos.

Calificaciones permite que los usuarios valoren y comenten destinos.

Notificaciones informa a los usuarios sobre eventos relevantes (ej. nuevas calificaciones, recordatorios).

Administración centraliza métricas, logs de error y generación de reportes para el mantenimiento del sistema.