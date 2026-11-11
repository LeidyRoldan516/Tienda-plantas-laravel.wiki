# Entregable 2 — El Rincón de las Plantas

## 1. Descripción

En esta segunda entrega se amplió la tienda virtual **El Rincón de las Plantas** mediante internacionalización, pruebas automatizadas, integración de servicios web, inversión de dependencias y despliegue con contenedores.

La aplicación:

- Está disponible en español e inglés.
- Proporciona una API pública de plantas al equipo siguiente.
- Consume el catálogo de NFTs proporcionado por el equipo anterior.
- Consume Gemini como servicio externo para generar recomendaciones.
- Utiliza interfaces e implementaciones intercambiables para aplicar inversión de dependencias.
- Cuenta con pruebas automatizadas.
- Se despliega con Docker en Google Cloud Platform.

---

## 2. Repositorio y aplicación desplegada

- **Repositorio:** [Tienda-plantas-laravel](https://github.com/LeidyRoldan516/Tienda-plantas-laravel)
- **Aplicación desplegada:** [http://34.136.112.77/](http://34.136.112.77/)
- **API pública de plantas:** [http://34.136.112.77/api/plantas-disponibles](http://34.136.112.77/api/plantas-disponibles)
- **Documentación de la API:** [docs/API-PLANTAS.md](https://github.com/LeidyRoldan516/Tienda-plantas-laravel/blob/main/docs/API-PLANTAS.md)

---

## 3. Cumplimiento de los requisitos

| Requisito | Implementación |
|---|---|
| Aplicación en dos idiomas | Internacionalización completa en español e inglés |
| Textos sin estar escritos directamente en las vistas | Archivos de traducción ubicados en `resources/lang/es` y `resources/lang/en` |
| Pruebas automatizadas | Pruebas para internacionalización, API de plantas, recomendaciones y consumo de NFTs |
| Proporcionar un servicio | API pública `GET /api/plantas-disponibles` |
| Consumir el servicio del equipo anterior | Consumo del catálogo público de NFTs de Monoverse |
| Consumir un servicio externo | Integración con Gemini para recomendaciones |
| Inversión de dependencias | Interfaz de recomendaciones con implementaciones Gemini y local |
| Actualización de diagramas | Diagramas de arquitectura, clases, dependencias y consumo de servicios |
| Contenedores | Docker y Docker Compose |
| Despliegue | Máquina virtual en Google Cloud Platform |
| Trabajo colaborativo | Desarrollo mediante ramas, commits y Pull Requests |

---

## 4. Funcionalidades principales

La aplicación conserva las funcionalidades desarrolladas en la primera entrega y agrega los nuevos requerimientos de la segunda.

### Funcionalidades existentes

- Registro e inicio de sesión.
- Roles de cliente y administrador.
- Administración de categorías.
- Administración de plantas.
- Catálogo público.
- Carrito de compras.
- Creación y consulta de pedidos.
- Recomendaciones personalizadas.
- Gestión del perfil del usuario.

### Funcionalidades nuevas

- Selector de idioma español e inglés.
- Persistencia del idioma seleccionado.
- Traducción de páginas públicas, autenticación, perfil, cliente y administración.
- API pública de plantas disponibles.
- Catálogo de NFTs aliados consumido desde Monoverse.
- Paginación del catálogo externo.
- Manejo de errores del servicio externo.
- Pruebas automatizadas de las nuevas funcionalidades.
- Aplicación de inversión de dependencias.
- Despliegue mediante Docker.

---

# 5. Arquitectura actualizada

La aplicación se encuentra desplegada mediante contenedores Docker en una máquina virtual de Google Cloud Platform.

La tienda proporciona una API pública que puede consumir el equipo siguiente. También consume la API de Monoverse, correspondiente al equipo anterior, y Gemini como servicio externo.

```mermaid
flowchart TB
    Usuario["Cliente o administrador"]
    EquipoSoftware["Equipo siguiente<br/>Portal de software"]
    Monoverse["Equipo anterior<br/>API de Monoverse"]
    Gemini["Servicio externo<br/>API de Gemini"]

    subgraph GCP["Google Cloud Platform"]
        subgraph Docker["Contenedores Docker"]
            App["Aplicación Laravel<br/>El Rincón de las Plantas"]
            Queue["Procesador de cola"]
            DB[("Base de datos MySQL")]
        end
    end

    Usuario -->|"Navegación web"| App
    EquipoSoftware -->|"GET /api/plantas-disponibles"| App
    App -->|"GET /api/v1/nfts?page=n"| Monoverse
    App -->|"Solicitudes de recomendaciones"| Gemini
    App -->|"Consultas y operaciones"| DB
    Queue -->|"Procesamiento en segundo plano"| DB
```

## Responsabilidades de los componentes

- **Aplicación Laravel:** contiene la lógica de la tienda, autenticación, catálogo, carrito, pedidos, recomendaciones, internacionalización y administración.
- **API de plantas:** proporciona al equipo siguiente las plantas que tienen existencias disponibles.
- **Monoverse:** proporciona el catálogo público de NFTs del equipo anterior.
- **Gemini:** genera recomendaciones personalizadas de plantas.
- **MySQL:** almacena usuarios, plantas, categorías, carritos, pedidos, preferencias y recomendaciones.
- **Procesador de cola:** permite ejecutar tareas en segundo plano dentro del despliegue.
- **Docker:** empaqueta los componentes necesarios para ejecutar el sistema.
- **Google Cloud Platform:** aloja la aplicación desplegada.

> El catálogo de NFTs se consulta en tiempo real y no se guarda en la base de datos de la tienda.

---

# 6. Diagrama de clases actualizado

El siguiente diagrama muestra las entidades principales de la tienda y sus relaciones.

Los NFTs no aparecen como una entidad del dominio porque se consultan desde Monoverse y no se almacenan en la base de datos local.

```mermaid
classDiagram
    class User {
        id
        name
        email
        rol
    }

    class Categoria {
        id
        nombre
    }

    class Planta {
        id
        nombre
        descripcion
        precio
        stock
        imagen_url
    }

    class CarritoCompras {
        id
        usuario_id
    }

    class ItemCarrito {
        id
        carrito_id
        planta_id
        cantidad
    }

    class Pedido {
        id
        usuario_id
        estado
        total
        fecha
    }

    class ItemPedido {
        id
        pedido_id
        planta_id
        cantidad
        precio_unitario
    }

    class PerfilPreferencias {
        id
        usuario_id
        experiencia
        espacio
        iluminacion
        tiempo
        mascotas
    }

    class Recomendacion {
        id
        usuario_id
        contenido
        created_at
    }

    Categoria "1" --> "*" Planta : clasifica
    User "1" --> "0..1" CarritoCompras : posee
    CarritoCompras "1" --> "*" ItemCarrito : contiene
    Planta "1" --> "*" ItemCarrito : seleccionada

    User "0..1" --> "*" Pedido : realiza
    Pedido "1" --> "*" ItemPedido : contiene
    Planta "1" --> "*" ItemPedido : comprada

    User "1" --> "0..1" PerfilPreferencias : registra
    User "1" --> "*" Recomendacion : recibe
    Recomendacion "*" --> "*" Planta : recomienda
```

## Consideraciones del modelo

- Una categoría puede clasificar varias plantas.
- Cada usuario puede tener un carrito de compras.
- Un carrito contiene diferentes plantas mediante sus elementos.
- Un pedido contiene uno o varios elementos de pedido.
- Un usuario puede registrar un perfil de preferencias.
- Un usuario puede recibir varias recomendaciones.
- Una recomendación puede incluir varias plantas.
- La relación entre recomendaciones y plantas utiliza una tabla intermedia.
- No existe un modelo local de NFT.

---

# 7. Servicio proporcionado al equipo siguiente

La tienda proporciona un servicio público para que el equipo siguiente pueda consultar las plantas disponibles.

## Endpoint

```http
GET /api/plantas-disponibles
Accept: application/json
```

## URL desplegada

```text
http://34.136.112.77/api/plantas-disponibles
```

## Características

- No requiere autenticación.
- Devuelve únicamente plantas con existencias mayores que cero.
- Ordena las plantas por identificador.
- Incluye categoría, descripción, precio, stock, imagen y enlace de detalle.
- Devuelve la información en formato JSON.
- Evita consultas innecesarias a la base de datos mediante carga anticipada de categorías.

## Ejemplo de respuesta

```json
{
  "data": [
    {
      "id": 1,
      "nombre": "Monstera",
      "categoria": "Interior",
      "descripcion": "Planta de interior con hojas grandes.",
      "precio": 45000,
      "stock": 8,
      "imagen_url": null,
      "detalle_url": "http://34.136.112.77/catalogo/1"
    }
  ],
  "meta": {
    "total": 1,
    "proveedor": "El Rincón de las Plantas"
  }
}
```

## Equipo consumidor

El servicio fue compartido con el equipo encargado del **portal de venta de software a medida**, que corresponde al equipo siguiente.

La documentación completa está disponible en:

[Documentación de la API de plantas](https://github.com/LeidyRoldan516/Tienda-plantas-laravel/blob/main/docs/API-PLANTAS.md)

---

# 8. Servicio consumido del equipo anterior

El equipo anterior corresponde a la tienda de NFTs **Monoverse**.

Nuestra aplicación consume su catálogo público mediante el siguiente servicio:

```http
GET https://monoverse-414457182299.us-central1.run.app/api/v1/nfts?page=1
Accept: application/json
```

## Integración realizada

Se agregó una sección pública llamada **NFTs aliados**, disponible en:

```text
/nfts
```

Esta sección:

- Consulta Monoverse cada vez que se abre la página.
- Presenta los NFTs mediante tarjetas.
- Conserva los nombres y descripciones proporcionados por Monoverse.
- Presenta el precio y la moneda original.
- Permite abrir el detalle del NFT en la tienda proveedora.
- Soporta paginación.
- No necesita autenticación.
- No almacena los NFTs en la base de datos local.
- Muestra un mensaje controlado cuando Monoverse no está disponible.
- Valida que el número de página sea correcto.
- Funciona en español e inglés.

## Flujo del consumo

```mermaid
sequenceDiagram
    actor Cliente
    participant Tienda as Tienda de plantas
    participant Servicio as Monoverse

    Cliente->>Tienda: Abre /nfts?page=1
    Tienda->>Servicio: GET /api/v1/nfts?page=1
    Servicio-->>Tienda: JSON con NFTs y paginación
    Tienda-->>Cliente: Presenta los NFTs aliados
```

## Manejo de errores

Si Monoverse no responde, presenta un error HTTP o devuelve una estructura no válida, la aplicación muestra un mensaje amigable. De esta forma se evita que el usuario reciba un error interno del servidor.

---

# 9. Servicio externo: Gemini

La aplicación utiliza Gemini como servicio externo para generar recomendaciones personalizadas.

El usuario registra información como:

- Experiencia con plantas.
- Espacio disponible.
- Nivel de iluminación.
- Tiempo disponible para el cuidado.
- Presencia de mascotas.

La aplicación utiliza esas preferencias y el inventario disponible para solicitar una recomendación a Gemini.

## Flujo general

```mermaid
sequenceDiagram
    actor Cliente
    participant Tienda as Aplicación Laravel
    participant Gemini as API de Gemini
    participant DB as MySQL

    Cliente->>Tienda: Registra preferencias
    Tienda->>DB: Guarda preferencias
    Cliente->>Tienda: Solicita recomendación
    Tienda->>Gemini: Envía preferencias e inventario
    Gemini-->>Tienda: Devuelve recomendación
    Tienda->>DB: Guarda el resultado
    Tienda-->>Cliente: Presenta plantas recomendadas
```

Gemini genera la recomendación en el idioma activo seleccionado por el usuario.

> **Pendiente de evidencia:** agregar prueba y pantallazo del funcionamiento de Gemini en la aplicación desplegada.

---

# 10. Inversión de dependencias

Para desacoplar la lógica de recomendaciones del proveedor externo se utiliza una interfaz.

El controlador no depende directamente de Gemini. Depende de `RecomendacionServiceInterface`, que puede ser implementada por diferentes servicios.

```mermaid
classDiagram
    class RecomendacionController {
        +generar()
    }

    class RecomendacionServiceInterface {
        <<interface>>
        +generarRecomendacion()
    }

    class GeminiRecomendacionService {
        +generarRecomendacion()
    }

    class LocalRecomendacionService {
        +generarRecomendacion()
    }

    class AppServiceProvider {
        +register()
    }

    RecomendacionController ..> RecomendacionServiceInterface : depende de
    GeminiRecomendacionService ..|> RecomendacionServiceInterface : implementa
    LocalRecomendacionService ..|> RecomendacionServiceInterface : implementa
    AppServiceProvider ..> RecomendacionServiceInterface : selecciona
```

## Implementaciones

### GeminiRecomendacionService

Utiliza Gemini para generar las recomendaciones personalizadas.

### LocalRecomendacionService

Genera recomendaciones mediante lógica local, sin depender de Gemini.

### AppServiceProvider

Selecciona cuál implementación debe utilizarse al resolver la interfaz.

> La implementación local es una alternativa configurable. Actualmente no se activa automáticamente como recuperación después de un error de Gemini.

---

# 11. Internacionalización

La aplicación fue internacionalizada en:

- Español.
- Inglés.
**Mejoras de internacionalización en el registro**

Se incorporaron botones para mostrar y ocultar las contraseñas en el formulario de registro. Estos controles utilizan el sistema de traducciones de Laravel, permitiendo visualizar las opciones «Mostrar/Ocultar» en español y «Show/Hide» en inglés.

Esta mejora facilita la verificación de las contraseñas ingresadas y mantiene la compatibilidad del formulario con los dos idiomas disponibles.

## Implementación

Los textos se administran mediante los archivos:

```text
resources/lang/es
resources/lang/en
```

El middleware `SetLocale` determina el idioma activo y conserva la selección del usuario durante la navegación.

El selector de idioma está disponible en:

- Páginas públicas.
- Inicio de sesión y registro.
- Catálogo.
- Perfil del cliente.
- Carrito.
- Pedidos.
- Recomendaciones.
- Catálogo de NFTs aliados.
- Panel de administración.

## Elementos traducidos

- Navegación.
- Formularios.
- Botones.
- Títulos.
- Mensajes de validación.
- Mensajes de sesión.
- Mensajes de error.
- Paginación.
- Estados de los pedidos.
- Mensajes de recomendaciones.
- Panel administrativo.

Los nombres de las plantas y demás información almacenada como datos del negocio conservan su contenido original.

---

# 12. Pruebas automatizadas
# 12. Pruebas automatizadas

Se implementaron pruebas automatizadas utilizando el framework de pruebas de Laravel para validar las funcionalidades principales de la segunda entrega, verificar las restricciones de seguridad y comprobar el correcto funcionamiento de los servicios del sistema.

## Pruebas de internacionalización

Verifican:

- Cambio entre español e inglés.
- Persistencia del idioma.
- Traducción de páginas públicas.
- Traducción en páginas autenticadas.
- Traducción en el panel administrativo.

Archivo principal:

```text
tests/Feature/InternacionalizacionTest.php
```

## Pruebas de la API de plantas

Verifican:

- Acceso público.
- Respuesta JSON.
- Filtro por existencias.
- Orden de las plantas.
- Datos de categoría.
- Respuesta cuando no existen plantas disponibles.

Archivo:

```text
tests/Feature/Api/PlantasDisponiblesTest.php
```

## Pruebas adicionales de acceso a la API de plantas

Se incorporaron pruebas para verificar el acceso de usuarios autenticados a la API de plantas disponibles.

Verifican:

- Acceso de clientes autenticados al endpoint de plantas disponibles.
- Respuesta correcta de la API.
- Consulta de información de plantas y categorías.
- Ausencia de modificaciones en los registros de la base de datos durante las consultas.

Archivo:

```text
tests/Feature/Api/PlantasAccesoTest.php
```

Estas pruebas complementan las verificaciones existentes de la API y permiten comprobar que las consultas se realizan sin alterar la información almacenada.

## Pruebas de seguridad del panel administrativo

Se incorporaron pruebas automatizadas para verificar el control de acceso a las funcionalidades administrativas.

Verifican:

- Redirección de visitantes no autenticados hacia el inicio de sesión.
- Restricción de acceso a usuarios con rol de cliente.
- Acceso permitido a usuarios con rol de administrador.
- Protección de las rutas del panel principal, gestión de plantas y gestión de categorías.

Archivo:

```text
tests/Feature/AdminSeguridadTest.php
```

Estas pruebas permiten comprobar que las rutas administrativas respetan los permisos establecidos según el rol del usuario.

## Pruebas del catálogo de NFTs

Verifican:

- Acceso público.
- Consulta a Monoverse.
- Envío del encabezado `Accept: application/json`.
- Paginación.
- Validación de páginas incorrectas.
- Respuestas vacías.
- Manejo de errores HTTP.
- Manejo de tiempos de espera.
- Manejo de estructuras JSON incorrectas.
- Presentación en español e inglés.
- Escape de contenido externo.
- Bloqueo de enlaces peligrosos.
- Ausencia de escrituras en la base de datos.
- Acceso para usuarios autenticados.

Archivo:

```text
tests/Feature/CatalogoNftTest.php
```

Resultado de las pruebas específicas del catálogo de NFTs:

```text
34 pruebas aprobadas
171 aserciones
```

## Pruebas de recomendaciones

Se incluyen pruebas para:

- Generación de recomendaciones.
- Implementación local del servicio.
- Manejo de respuestas del proveedor.
- Comportamiento de las recomendaciones.

Archivos relacionados:

```text
tests/Feature/RecomendacionTest.php
tests/Feature/LocalRecomendacionServiceTest.php
```

## Comandos de ejecución

Para ejecutar todas las pruebas automatizadas:

```bash
php artisan test
```

Para ejecutar únicamente las pruebas del catálogo de NFTs:

```bash
php artisan test --filter=CatalogoNftTest
```

Para ejecutar las pruebas de seguridad del administrador:

```bash
php artisan test --filter=AdminSeguridadTest
```

Para ejecutar las pruebas adicionales de acceso a la API:

```bash
php artisan test --filter=PlantasAccesoTest
```

## Resultados de las pruebas automatizadas

Después de incorporar las pruebas de seguridad y acceso a la API, se ejecutó la suite completa de pruebas automatizadas del proyecto.

**Resultado obtenido en el entorno local de desarrollo:**

```text
91 pruebas aprobadas
0 pruebas fallidas
```

Este resultado permite comprobar que las funcionalidades cubiertas por las pruebas existentes y las nuevas verificaciones se ejecutan correctamente en el entorno local.

Las pruebas adicionales fortalecen la validación de los permisos de administración y del acceso a la API de plantas, complementando las pruebas de internacionalización, catálogo de NFTs y recomendaciones.

**Evidencia:** Se debe adjuntar una captura de la terminal con el resultado de `php artisan test`.

> **Pendiente de evidencia:** verificar y documentar el resultado definitivo de la suite completa en el entorno utilizado para la entrega, una vez integrados los cambios.

---

# 13. Despliegue

La aplicación utiliza Docker para mantener un entorno consistente entre desarrollo y producción. Se realiza la carga de la imagen de la aplicación en dockerhub y cada vez que se carga un nuevo tag tiene que actualizarse manualmente en le servidor de gcp.

## Componentes definidos

- Aplicación Laravel.
- Base de datos MySQL.
- Procesador de cola.
- phpMyAdmin para administración.
- Volúmenes para conservar la información.

## Archivos relacionados

```text
Dockerfile
docker-compose.yml
docker-compose.prod.yml
.dockerignore
docker.sh
docker.bat
actualizar-vm.sh
```

## Entorno de producción

La aplicación está desplegada en una máquina virtual de Google Cloud Platform:

[http://34.136.112.77/](http://34.136.112.77/)

El contenedor de producción ejecuta la aplicación Laravel y se comunica con el contenedor de MySQL.


---

# 14. Pantallazos
<img width="601" height="252" alt="image" src="https://github.com/user-attachments/assets/16d47a2c-d1a0-4d20-8793-98cc6b0a8020" />


<img width="710" height="44" alt="image" src="https://github.com/user-attachments/assets/efb636b2-4dbc-416c-87ea-ce3e5d7496c6" />


<img width="959" height="484" alt="image" src="https://github.com/user-attachments/assets/37924dd9-f6c0-4501-9f27-cb448c1a211a" />

En esta sección se deben agregar las evidencias tomadas desde la aplicación desplegada.

## Evidencias necesarias

### Internacionalización

- Página de inicio en español.
- Página de inicio en inglés.
- Panel del cliente en inglés.
- Panel administrativo en inglés.

### API proporcionada

- Respuesta de `GET /api/plantas-disponibles`.
- JSON recibido desde la URL desplegada.

### Servicio consumido

- Página de NFTs aliados.
- Primera página del catálogo.
- Segunda página del catálogo.
- Cambio de idioma en la sección de NFTs.

### Servicio externo

- Formulario de preferencias.
- Recomendación generada mediante Gemini.
- Resultado guardado en la aplicación.

### Pruebas

- Ejecución de las pruebas automatizadas.
- Resultado definitivo de la suite.

### Despliegue

- Aplicación ejecutándose en GCP.
- Contenedores activos.
- URL pública funcionando.

> Los pantallazos deben tomarse desde la versión final desplegada para evitar evidencias diferentes al código entregado.

---

# 15. Decisiones de arquitectura

## Laravel y patrón MVC

Laravel permite separar las responsabilidades mediante:

- Modelos para los datos.
- Controladores para la lógica de las solicitudes.
- Vistas Blade para la interfaz.
- Rutas web y API.
- Middleware para autenticación, roles e idioma.

## API pública sin autenticación

La API de plantas es pública porque su propósito es compartir el catálogo disponible con el equipo siguiente. Solo permite consultar información y no modifica los datos de la tienda.

## Consumo en tiempo real de Monoverse

Los NFTs no se almacenan localmente. Se consultan directamente desde Monoverse para evitar duplicación y datos desactualizados.

## Manejo controlado de fallos

Si Monoverse no está disponible, la tienda continúa funcionando y presenta un mensaje entendible al usuario.

## Inversión de dependencias

La lógica de recomendaciones depende de una interfaz y no directamente de Gemini. Esto permite utilizar distintas implementaciones.

## Internacionalización mediante archivos de idioma

Los textos se encuentran separados de las vistas, permitiendo agregar o modificar idiomas sin reescribir la lógica de la aplicación.

## Contenedores Docker

Docker facilita que la aplicación funcione con una configuración semejante en desarrollo y producción.

---

# 16. Trabajo colaborativo

El desarrollo se realizó mediante:

- Ramas independientes por funcionalidad.
- Commits individuales.
- Pull Requests.
- Revisión de los cambios antes de integrarlos.
- Protección de la rama principal.
- Distribución de tareas entre los integrantes.

Entre las ramas desarrolladas se encuentran:

```text
feature/internacionalizacion
feature/api-plantas-disponibles
feature/catalogo-nft-externo
feature/david-tests-usabilidad
```

---

# 17. Participantes

| Integrante | Responsabilidades principales |
|---|---|
| Leidy Roldán | Internacionalización, API pública de plantas, integración del catálogo de NFTs, pruebas y documentación |
| Simón Martínez | Integración, revisión de Pull Requests, Docker, despliegue en GCP, Gemini y pruebas en producción |
| David | Apoyo en desarrollo, pruebas y documentación del proyecto |Pruebas automatizadas de seguridad del administrador y acceso a la API de plantas; mejoras de usabilidad en el formulario de registro y la página principal; incorporación de traducciones en español e inglés; verificación de pruebas y documentación de evidencias|

Todos los integrantes participan en diferentes tareas del desarrollo y no se utilizan roles rígidos.

---

# 18. Enlaces relacionados

- [Repositorio](https://github.com/LeidyRoldan516/Tienda-plantas-laravel)
- [Aplicación desplegada](http://34.136.112.77/)
- [API de plantas](http://34.136.112.77/api/plantas-disponibles)
- [Documentación de la API](https://github.com/LeidyRoldan516/Tienda-plantas-laravel/blob/main/docs/API-PLANTAS.md)
- [API de Monoverse](https://monoverse-414457182299.us-central1.run.app/api/v1/nfts?page=1)
- [Documentación de Monoverse](https://github.com/wavilla1/ArquitecturaDeSoftware/blob/main/docs/API.md)
- [Entregable 1](https://github.com/LeidyRoldan516/Tienda-plantas-laravel/wiki/Entregable-1)
- [Pantallazos](https://github.com/LeidyRoldan516/Tienda-plantas-laravel/wiki/Pantallazos)