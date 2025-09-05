<img width="1500" height="1000" alt="DC" src="https://github.com/user-attachments/assets/e7079669-742c-409b-bdc6-aae0d7dd09c1" />

**BC: Usuario**

* Usuario (Aggregate Root)
Representa a la persona que usa el sistema. Es AR porque centraliza entidades y objetos de valor como Rol, CorreoElectrónico y PreferenciasNotificación.
* RepositorioUsuarios (Repository)
Interfaz para recuperar, agregar y actualizar usuarios. Separa la persistencia del dominio.
* GestionUsuarios (Service)
Lógica de negocio que no corresponde a una sola entidad (editar, eliminar usuarios).
* FactoryUsuarios (Factory)
Se encarga de crear un Usuario asegurando invariantes.
* Rol (Value Object)
Identifica permisos del usuario (admin, usuarioComún) y define si puede gestionar usuarios. Es VO porque se identifica por sus valores, no por identidad propia.
* CorreoElectrónico (Value Object)
Modela la dirección de email validando el formato. Es VO porque solo importa el valor y su validez.
* PreferenciasNotificación (Value Object)
Define cómo quiere recibir notificaciones el usuario (canal y frecuencia). VO porque se identifica por sus valores.


**BC: Notificación**

* Notificacion (Aggregate Root)
Representa un aviso generado para el usuario (mensaje, canal, fecha, leído/no leído). Es AR porque agrupa atributos y garantiza consistencia.
* RepositorioNotificaciones (Repository)
Maneja la persistencia de notificaciones (recuperar y agregar).
* GestionNotificaciones (Service)
Permite marcar notificaciones como leídas y listar notificaciones activas.

**BC: ListaSeguimiento**

* ListaSeguimiento (Aggregate Root)
Colección de destinos que un usuario quiere seguir. Es AR porque mantiene la coherencia de los ítems que contiene.
* LineaLista (Entity)
Representa una entrada dentro de la lista (destino agregado + fecha). Tiene identidad dentro del agregado.
* RepositorioListaSeguimiento (Repository)
Persistencia de listas de seguimiento.
* GestionListaSeguimiento (Service)
Maneja operaciones de negocio sobre la lista (agregar, eliminar y listar destinos).

**BC: Destino**

* Destino (Aggregate Root)
Representa una ciudad/punto turístico con datos relevantes (nombre, país, población, coordenadas, foto). Es AR porque encapsula invariantes sobre sus atributos y relaciones.
* Coordenadas (Value Object)
Contiene latitud y longitud, con validación de rango. Es VO porque no tiene identidad propia, solo importa el valor.
* Calificación (Value Object)
Permite a los usuarios puntuar y comentar un destino. Es VO porque cada calificación se define por valores (puntuación, comentario, autor).
* RepositorioDestinos (Repository)
Persistencia de destinos.
* GestionDestinos (Service)
Operaciones de negocio como buscar, clasificar y editar destinos.
* FactoryDestinos (Factory)
Encargada de construir destinos garantizando la consistencia inicial.

**Justificación de diseño**

* Aggregate Root: usado en Usuario, Notificacion, ListaSeguimiento, Destino porque son las principales unidades de consistencia del sistema.
* Entity: utilizado en LineaLista porque requiere identidad única dentro de la lista.
* Value Objects: para datos que no requieren identidad y que deben ser inmutables y validables (CorreoElectrónico, Rol, PreferenciasNotificación, Coordenadas, Calificación).
* Repository: abstrae persistencia y facilita testeo sin acoplar al dominio.
* Services: encapsulan lógica que involucra varias entidades/agregados o que no encaja en un solo objeto.
* Factory: garantiza que la creación de agregados respete las reglas del dominio.


**Relación entre clases y bounded contexts**

* Usuarios: gestiona usuarios, roles, correo y preferencias.
* Notificación: maneja el ciclo de vida de las notificaciones asociadas a un usuario.
* ListaSeguimiento: relaciona usuarios con destinos a través de listas personalizadas.
* Destino: concentra los datos de los destinos turísticos y la interacción con calificaciones.
