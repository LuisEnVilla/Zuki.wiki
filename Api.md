# Funcionamiento de Api CheckTrips

- Permitir el intercambio de la información por medio de esta App.
- Mostrar datos por medio de un TOP 4, además de hacer consultas según funcionarios, viajes, instituciones y gastos de manera específica, delimitando las respuestas según los criterios de búsqueda realizados por el usuario.
- Además con consultas predeterminadas, como los viajes mas costosos en viáticos, hospedaje y pasajes.
- Con una consulta simple, la aplicación te devolverá un JSon con todos los datos que necesitas.

# Peticiones Validas
## TOP
La consulta top devuelve un JSON con los 4 viajes mas, actuales, con mas gastos en pasajes, mas gastos en viáticos, y las unidades con mas viajes.

Tendrás que redirigir la petición a **  checktrips.jit.su/api/top ** y esperar un objeto JSON.
El objeto JSON tiene la siguiente estructura.

```
{
  "Recientes": [
    {
      "_id": "54264475f1e8c5127ca5e9ca",
      "Funcionario_id": {
        "_id": "54261c6ff1e8c5112edf74d5",
        "Correo": "omar.cruz@ifai.org.mx",
        "Aclaraciones": 0,
        "Vistas": 0,
        "Viajes": [
          "54264475f1e8c5127ca5e9ca"
        ],
        "Trabajo": {
          "Cargo": "Departamento de lo Consultivo A",
          "CargoSuperior": " Subdirecci\u00f3n de lo Consultivo",
          "Institucion": "INSTITUTO FEDERAL DE ACCESO A LA INFORMACI\u00d3N Y PROTECCI\u00d3N DE DATOS ORGANISMO AUT\u00d3NOMO en proceso de reestructuraci\u00f3n",
          "Puesto": "JEFE DE DEPARTAMENTO",
          "Clave": "OC3",
          "UnidadAdministrativa": "Direcci\u00f3n General De Asuntos Juradicos"
        },
        "Nombre": {
          "Nombres": "Omar",
          "ApellidoP": "Cruz",
          "ApellidoM": "Ibinarriaga"
        }
      },
      "Tipo": "Nacional",
      "GastoPasaje": 697.55,
      "Tema": "Supervision, Vigilancia, Verificacion y Sanciones",
      "FechaInicio": "08\/05\/2013",
      "Consecutivo": "2013.N.0034",
      "Aclaraciones": 3,
      "Destino": {
        "Pais": "Mexico",
        "Ciudad": "Queretaro",
        "Estado": "Queretaro",
        "Zona": "No Aplica"
      },
      "Origen": {
        "Pais": "Mexico",
        "Ciudad": "Ciudad de Mexico",
        "Estado": "Distrito Federal"
      }
    },...]}
```


Donde vemos la siguiente jerarquía
`{Categorías : [Array Viajes:{Datos de Viaje ,{Datos de Funcionario}}]}`
 
## Búsqueda por Consecutivo

Para realizar una consulta por medio del consecutivo del viaje se realiza una petición GET al servidor con la siguiente url:

**checktrips.jit.su/api/viaje/consecutivo/[número de consecutivo]**

Lo que devolverá un objeto JSON con la siguiente estructura:

```
[
  {
    "_id": "54264475f1e8c5127ca5e9b7",
    "Funcionario_id": {
      "_id": "54261c6ef1e8c5112edf7445",
      "Correo": "christian.laris@ifai.org.mx",
      "Aclaraciones": 0,
      "Vistas": 0,
      "Viajes": [
        "54264475f1e8c5127ca5e9b7",
        "54264475f1e8c5127ca5e9b8",
        "542c65cdf1e8c5152dae96f3"
      ],
      "Trabajo": {
        "Cargo": "Direcci\u00f3n de Relaciones Interinstitucionales y P\u00fablicas",
        "CargoSuperior": " Direcci\u00f3n General de Capacitaci\u00f3n Promoci\u00f3n y Relaciones Institucionales",
        "Institucion": "INSTITUTO FEDERAL DE ACCESO A LA INFORMACI\u00d3N Y PROTECCI\u00d3N DE DATOS ORGANISMO AUT\u00d3NOMO en proceso de reestructuraci\u00f3n",
        "Puesto": "DIRECTOR DE AREA",
        "Clave": "MC2",
        "UnidadAdministrativa": "Direcci\u00f3n General De Capacitaci\u00f3n  Promoci\u00f3n Y Relaciones Institucionales"
      },
      "Nombre": {
        "Nombres": "Christian",
        "ApellidoP": "Laris",
        "ApellidoM": "Cuti\u00f1o"
      }
    },
    "Resultado": "Dar a conocer el desarrollo del derecho de acceso a la informaci\u00f3n publica",
    "Tipo": "Nacional",
    "GastoPasaje": 8031,
    "Actividad": "Participaci\u00f3n del comisionado presidente en el evento.",
    "CostoHospedaje": 0,
    "TipoRepresentacion": "Alto nivel",
    "Tema": "POL\u00cdTICAS DE ACCESO A LA INFORMACI\u00d3N",
    "ViaticosDevueltos": 625,
    "FechaInicio": "28\/02\/2013",
    "Consecutivo": "2013.N.0013",
    "TarifaDiaria": 1250,
    "Acuerdo": "No disponible",
    "MecanismoOrigen": "Invitaci\u00f3n",
    "Antecedentes": "No disponible",
    "ViaticosComp": 625,
    "FechaFin": "28\/02\/2013",
    "TipoComision": "Participaci\u00f3n en evento p\u00fablico",
    "Oficio": "IFAI\/SG\/043\/2013",
    "Observaciones": "No aplica",
    "GastosViaticos": 625,
    "MotivoComision": "COORDINAR LA PARTICIPACION DEL COMISIONADO PRESIDENTE DEL IFAI EN EL FORO NACIONAL DE ANALIS Y REFLEXION SOBRE LA REFORMA CONSTITUCIONAL EN MATERIA DE TRANSPARENCIA Y ACCESO A LA INFORMACION PUBLICA EN MEXICO; ORGANIZADA POR LA COMISION ESTATAL PARA LA TRANSPARENCIA Y EL ACCESO A LA INFORMACION PUBLICA DE DURANGO Y LA CONFERENCIA MEXICANA PARA EL ACCESO A LA INFORMACION PUBLICA (COMAIP).",
    "UnidadResponsable": "Direcci\u00f3n General de Capacitaci\u00f3n; Promoci\u00f3n y Relaciones Institucionales",
    "InstitutoGenera": "Comisi\u00f3n Estatal para la Transparencia y el Acceso a la Informaci\u00f3n p\u00fablica de Durango y la COMAIP",
    "Moneda": "MXP",
    "Contribucion": "Participar en evento",
    "URLComunicado": "No disponible",
    "ViaticosNoComp": 62.5,
    "Aclaraciones": 1,
    "Vistas": 0,
    "GastoTotal": 8656,
    "Ranking": 11,
    "Pasaje": {
      "LineaOrigen": "Aerom\u00e9xico",
      "LineaRegreso": "Aerom\u00e9xico",
      "VueloOrigen": "AM 2428",
      "TipoPasaje": "A\u00e9reo",
      "CubrePasaje": "No disponible",
      "VueloRegreso": "AM 2601"
    },
    "DatosEvento": {
      "URL": "No disponible",
      "Nombre": "FORO NACIONAL DE ANALIS Y REFLEXION SOBRE LA REFORMA CONSTITUCIONAL EN MATERIA DE TRANSPARENCIA Y ACCESO A LA INFORMACION PUBLICA EN MEXICO",
      "FechaFinPart": "28\/02\/2013",
      "FechaInicioPart": "28\/02\/2013"
    },
    "Destino": {
      "Pais": "M\u00e9xico",
      "Ciudad": "Durango",
      "Estado": "Durango",
      "Zona": "No Aplica"
    },
    "Origen": {
      "Pais": "M\u00e9xico",
      "Ciudad": "Ciudad de M\u00e9xico",
      "Estado": "Distrito Federal"
    },
    "Hospedaje": {
      "FechaEntrada": "28\/02\/2013",
      "NombreHotel": "Hotel Gobernador",
      "CubreHospedaje": "No disponible",
      "FechaSalida": "28\/02\/2013"
    }
  }
]
```

## Obtener todos los Viajes o Funcionarios

La petición para obtener esto es la siguiente: 

**checktrips.jit.su/api/All/[viaje | funcionario]**

Por ejemplo:

La petición checktrips.jit.su/api/All/viaje nos devuelve un JSON con un arreglo de objetos Funcionario y la misma estructura que si buscamos por consecutivo. 

## Búsqueda por nombre de Funcionario


**checktrips.jit.su/api/funcionario/nombre/[param]**


donde param puede ser la búsqueda de un nombre concreto o parte del mismo.

Regresa un JSON Funcionario en caso de que la búsqueda sea satisfactoria, con la estructura mostrada anteriormente.

Ejemplo:

**checktrips.jit.su/api/funcionario/nombre/Al**

Nos arroja resultado de funcionarios que tengan nombres como: Alejandro, Alan, etc...

## Búsqueda de viajes por máximos Gastos en Pasaje, Viáticos y Hospedaje

**checktrips.jit.su/api/viaje/[maxPasaje | maxViaticos | maxHospedaje]/[limite]**

Arroja un arreglo de mayor a menor dependiendo del parámetro enviado, el limite es el establecido en [limite] o menor en caso de que los resultados sean menores al mismo


