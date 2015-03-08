En esta sección se describe practicamente como se desarrolla la Base de Datos y sus variables:
***

**Delegaciones**

CatalogoDelegacion = {

    _id : id único,

    NombreDelegacion : String,

    Incidencias: String,

    NombreIncidencia : String,

    CantidadIncidencias : String,

    CantidadPersonasFeliz: Int,

    PorcentajePersonasFeliz: Float,

    Longitud: String,

    Altitud: String

}

**Catálogo Servicios**

Seleccionar el tema de acuerdo con el siguiente catálogo:

- Estaciones de taxi
- Mercados cercanos
- Hospitales cercanos
- Colegios cercanos
- Estacionamientos Cercanos
- Indicadores del servicio de agua
- Indicadores climaticos 
- Indicadores de la felicidad de los ciudadanos en la delegacion
- Incidencias en la delegacion 

CatalogoServicio = {
    
    _id : id única de identificación,

    Descripcion : String,

    Tema : String,

    Longitud : String,

    Altitud : String,

}
