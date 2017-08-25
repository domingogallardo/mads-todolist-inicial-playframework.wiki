### Descripción

Como usuario registrarme y logearme para poder entrar a páginas restringidas sólo para mi. Incluir en la página de registro sólo los datos básicos: _usuario_, _email_ y _contraseña_. El resto de datos de un usario se introducirá en una página de actualización del perfil.

### COS - Condiciones de Satisfacción

#### Registro

- En el registro deberá pedirse: _usuario_, _email_ y _contraseña_.

|Nombre del campo|Descripción|Obligatorio|Criterios de aceptación|Especificación|
|--|--|--|--|--|
|**Usuario**| Nombre de usuario escogido por el usuario | Sí | Debe ser único | Texto: máximo 20 caracteres |
|**Email**| Correo electrónico del usuario | Sí | | Texto: máximo 20 caracteres |
|**Contraseña**| Contraseña del usuario | Sí | | Texto: máximo 10 caracteres |

#### Login

- Si el login ya existe se deberá dar un mensaje de error.
- En el login se pedirá el usuario y la contraseña. Si se introduce correctamente, se aparecerá un mensaje de bienvenida.
- Una vez logeado se podrá acceder a páginas restringidas.
- Si no se está logeado y se intenta acceder a una página restringida aparecerá un mensaje de error.

### Relación con otras features

#### Actualización del perfil

Un futura página permitirá actualizar los datos anteriores, junto con otros datos del perfil del usuario: _nombre_, _apellidos_, _fecha de nacimiento_ 

|Nombre del campo|Descripción|Obligatorio|Criterios de aceptación|Especificación|
|--|--|--|--|--|
|**Nombre** | Cadena con el nombre | No | | Texto: máximo 50 caracteres |
|**Apellidos** | Cadena con los apellidos | No | | Texto: máximo 50 caracteres |
|**Fecha de nacimiento**| Fecha de nacimiento | No | No puede ser menor de 1900 | Formato Date |


### Issues

- [x] [Crear proyecto, modelo JPA Usuario y UsuarioRepository](https://github.com/domingogallardo/mads-todolist-inicial/issues/1)
- [x] [Crear acciones, vistas y métodos de servicio para el registro de un nuevo usuario](https://github.com/domingogallardo/mads-todolist-inicial/issues/2)
- [x] [Login de usuarios registrados](https://github.com/domingogallardo/mads-todolist-inicial/issues/3)
- [x] [Autenticación](https://github.com/domingogallardo/mads-todolist-inicial/issues/4)