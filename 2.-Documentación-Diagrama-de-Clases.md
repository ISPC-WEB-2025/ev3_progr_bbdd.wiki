# Documentación del Diagrama de Clases

---

## 1. Descripción General

El sistema está diseñado con una arquitectura orientada a objetos que separa las responsabilidades en diferentes clases. La estructura principal se basa en la gestión de usuarios y sus perfiles, con diferentes roles y niveles de acceso.

### Descripción del Sistema

---

## Clases Principales

### `SistemaAut`

* **Descripción:** Clase principal que gestiona el sistema de autenticación y usuarios.
* **Atributos:**
    * `usuarios`: Diccionario que almacena todos los usuarios del sistema.
    * `usuario_actual`: Referencia al usuario que ha iniciado sesión.

### `Usuario` (Clase Base)

* **Descripción:** Clase base abstracta para todos los tipos de usuarios.
* **Atributos:**
    * `id_usuario`: Identificador único del usuario.
    * `nombre_usuario`: Nombre de usuario para login.
    * `contrasena`: Contraseña del usuario.
    * `perfil`: Referencia al objeto `Perfil`.
* **Métodos principales:**
    * `es_admin()`: Método para determinar el tipo de usuario.

### `Perfil`

* **Descripción:** Clase que maneja la información personal del usuario.
* **Atributos:**
    * `id_perfil`: Identificador único del perfil.
    * `nombre`: Nombre del usuario.
    * `apellido`: Apellido del usuario.
    * `email`: Correo electrónico.
    * `telefono`: Número de teléfono.
    * `direccion`: Dirección física.

---

## Clases de Usuario Específicas

### `UsuarioEstandar`

* **Descripción:** Clase que representa a un usuario estándar.
* **Hereda de:** `Usuario`.

### `Admin`

* **Descripción:** Clase que representa a un administrador.
* **Hereda de:** `Usuario`.

---

## Relaciones entre Clases

### Composición

* `SistemaAut` contiene múltiples instancias de `Usuario`.
* `Usuario` contiene una instancia de `Perfil`.

### Herencia

* `UsuarioEstandar` y `Admin` heredan de `Usuario`.

---

## Consideraciones de Diseño

### Separación de Responsabilidades

* La clase `SistemaAut` maneja la lógica del sistema.
* Las clases de usuario manejan la lógica de autenticación.
* La clase `Perfil` maneja la información personal.

### Extensibilidad

* El sistema permite agregar nuevos tipos de usuarios heredando de `Usuario`.

### Seguridad

* Control de acceso basado en roles mediante el método `es_admin()`.

---

Este diagrama simplificado representa la estructura base del sistema, enfocándose en las clases principales y sus relaciones fundamentales. A medida que se avance en el desarrollo, se irá documentando detalles de implementación como menús y métodos más específicos.

### Notas de Diseño
- El diseño separa claramente la lógica de autenticación, los datos personales y la interfaz de usuario (menús).
- Permite extender fácilmente funcionalidades (por ejemplo, agregar validaciones, utilidades, o nuevos tipos de usuario).
- La clase `Perfil` centraliza los datos personales, facilitando su gestión y validación.

## Diagrama de Clases (Mermaid)

```mermaid
classDiagram
    class SistemaAut {
        -usuarios: dict
        -usuario_actual: Usuario
    }

    class Usuario {
        #id_usuario: int
        -nombre_usuario: str
        -contrasena: str
        -perfil: Perfil
        +es_admin()
        +verificar_contrasena()
    }

    class UsuarioEstandar {
        +editar_perfil()
        +mostrar_perfil()
    }

    class Admin {
        +gestionar_usuarios()
        +eliminar_usuario()
        +cambiar_rol_usuario()
        +ver_detalles_usuario()
    }

    class Perfil {
        -id_perfil: int
        -nombre: str
        -apellido: str
        -fecha_nacimiento: date
        -email: str
        -telefono: str
        -direccion: str
        +actualizar_perfil()
    }

    SistemaAut --> Usuario
    Usuario --> Perfil
    Usuario <|-- UsuarioEstandar
    Usuario <|-- Admin
```
---