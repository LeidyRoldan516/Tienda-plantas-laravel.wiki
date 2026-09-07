# Funcionalidades

## 1. Consulta y búsqueda de plantas

El cliente podrá consultar las plantas disponibles en el catálogo y buscar productos por su nombre, categoría o palabras clave.

### Acciones principales

- Consultar las plantas disponibles.
- Buscar plantas por nombre.
- Buscar plantas por categoría.
- Buscar mediante palabras clave.
- Consultar la información detallada de una planta.

## 2. Administración del carrito de compras

El cliente podrá agregar plantas al carrito, seleccionar cantidades, modificar los elementos agregados, eliminar productos y consultar el total antes de finalizar la compra.

### Acciones principales

- Agregar una planta al carrito.
- Modificar la cantidad de una planta.
- Eliminar una planta del carrito.
- Consultar los elementos agregados.
- Calcular el total del carrito.

## 3. Creación y consulta de pedidos

El cliente podrá convertir el contenido de su carrito en un pedido, consultar sus productos, verificar la fecha de creación y conocer su estado.

### Acciones principales

- Crear un pedido a partir del carrito.
- Registrar los productos y cantidades solicitadas.
- Consultar los pedidos realizados por el cliente.
- Consultar el detalle de un pedido.
- Verificar el estado del pedido.
- Cancelar el pedido cuando su estado lo permita.

## 4. Recomendaciones personalizadas mediante inteligencia artificial

Esta será la funcionalidad diferenciadora del proyecto. El cliente proporcionará información sobre sus condiciones y preferencias, y un agente externo de inteligencia artificial analizará los datos para recomendar plantas existentes en el catálogo.

### Información considerada

- Nivel de experiencia cuidando plantas.
- Tipo de espacio disponible.
- Cantidad de luz del lugar.
- Tiempo disponible para el cuidado.
- Presencia de mascotas.
- Preferencias personales.

### Funcionamiento esperado

1. El cliente completa su perfil de preferencias.
2. Laravel consulta las plantas disponibles en el catálogo.
3. El sistema envía al agente de inteligencia artificial las preferencias y la información necesaria del catálogo.
4. El agente analiza los datos y devuelve las recomendaciones.
5. Laravel valida que las plantas recomendadas existan en la base de datos.
6. El cliente recibe las plantas sugeridas y una explicación de cada recomendación.

La inteligencia artificial no tendrá acceso directo a la base de datos ni podrá recomendar plantas que no estén registradas en el catálogo.
---

[Volver a la página principal](Home)