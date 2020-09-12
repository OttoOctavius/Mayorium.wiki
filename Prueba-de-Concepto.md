
## Objetivo acordado con el docente:
 Script con productos precargados.

## Backend
Se creo una app para el servicio rest del mayorista compuesta de:

![Diagrama de Arquitectura](https://github.com/OttoOctavius/Mayorium/blob/master/docs/PoC-DiagramaArq.png)

### Modelo
 Producto: Poseen los precios del minorista y cliente final junto al stock. Se extendio de la clase Model del framework, dando tambien la funcionalidad de un Repositorio para hacer querys.

![Diagrama de Estado](https://github.com/OttoOctavius/Mayorium/blob/master/docs/PoC-DiagramaEstado.png)

### View
 Servicios para enumerar los productos y para crearlos. La validacion de los objetos ingresados se delego a ProductoSerializer el cual tambien hace la conversion entre la representación json y el modelo.

### Repositorio
 Nexo entre la capa de negocio para ser consumida por el servicio y la base de datos.

## Frontend
Los componentes principales del frontend son:

* api/mayorista.ts: Las promises con el servicio rest y una separación minima entre errores de negocio y sistema (por status).
* components/ProductoMayoristaCard.tsx: Tarjeta con la información del producto.
* components/CrearProductoModal.tsx: Formulario y validacion de datos para crear Producto.

## Casos de Uso
 1. Usuario ingresa como minorista y ve un listado de productos.
 2. Usuario ingresa como mayorista y puede ingresar productos.

![Casos de Uso](https://github.com/OttoOctavius/Mayorium/blob/master/docs/PoC-CasosdeUso.png)
