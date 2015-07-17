Los web services contenidos en la API son:

### get_evaluacion_entidad

Descripcion del web service: Detalle de cumplimiento de informacion de una entidad

Parametros: 
* accion (string): get_evaluacion_entidad
* id_entidad (integer): es el id de la entidad deseada

Ejemplo de llamada:
* http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_evaluacion_entidad&id_entidad=1

Ejemplo de respuesta:

```json 
{"1":
    {"porcentaje_cumplimiento":
        {"2014":
            {"anio":"2014",
            "porcentaje_cumplimiento":97.5,
            "numero_normas_cumplidas":"78"}},
        "datos_entidad":          
            {"id":"1",
            "tipo_entidad":"Municipios",
            "nombre":"ABASOLO",
            "descripcion_corta":"El municipio de...",
            "nombre_completo":"ABASOLO"}}}
```
***

//Detalle de cumplimiento de información de n entidades: get evaluacion_n_entidades
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_evaluacion_n_entidades&id_entidad=1,2,3,4

 //Obtencion de relacion de documentos de una entidad: get_documentos_entidad
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_documentos_entidad&id_entidad=1

//Obtencion de relacion de documentos de n entidades: get_documentos_n_entidades
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_documentos_n_entidades&id_entidad=1,2,3



 //Cumplimiento de un requerimiento de todas las entidades de un tipo: get_cumplimiento_x_tipo_entidad_un_criterio
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_cumplimiento_x_tipo_entidad_un_criterio&id_tipo_entidad=6&id_criterio=1
  
//Cumplimiento de un requerimiento de todas las entidades:   get_cumplimiento_todas_entidades_un_criterio
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_cumplimiento_todas_entidades_un_criterio&id_criterio=1   
    
//Cumplimiento de todos los requerimientos de todas las entidades de un tipo:  get_cumplimiento_x_tipo_entidad_todos_criterios
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_cumplimiento_x_tipo_entidad_todos_criterios&id_tipo_entidad=6

//Cumplimiento de todos los requerimientos de todas las entidades: get_cumplimiento_todas_entidades_todos_criterios
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_cumplimiento_todas_entidades_todos_criterios

//n entidades de un tipo con el mayor indice de cumplimiento: get_n_entidades_mejor indice_x_tipo
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_n_entidades_mejor_indice_global_x_tipo&n=3&id_tipo_entidad=6

//n entidades con el mayor indice de cumplimiento: get_n_entidades_mejor_indice
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_n_entidades_mejor_indice_global&n=3

// Obtiene el catalogo de tipo de entidades: get_catalogo_tipo_entidades
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_catalogo_tipo_entidades

// Obtiene el catalogo de un tipo de entidades:get_catalogo_entidades_x_tipo_entidad
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_catalogo_entidades_x_tipo_entidad&id_tipo_entidad=6

//Obtiene el catalogo de todas las entidades: get_catalogo_entidades_todos_tipos
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_catalogo_entidades_todos_tipos

//Obtiene el catalogo de criterios de evaluacion: get_catalogo_criterios_evaluacion
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_catalogo_criterios_evaluacion

//Busqueda de documentos por palabras clave: get_documentos_x_palabras_clave
ESPERANDO SOLR
         
//Obtencion de relacion de documentos por tema: get_documentos_x_tema    
ESPERANDO SOLR


NUEVOS WEB SERVICES
// Permite obtener los valores de la tabla de montos base del imco para una entidad: get_entidad_reporte_imco
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_entidad_reporte_imco&id_entidad=1


// Permite obtener los valores de la tabla de montos base del imco para n entidades: get_n_entidades_reporte_imco
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_n_entidades_reporte_imco&id_entidad=1,2,3

// Permite obtener los montos de presupuestos de egresos e ingresos de una entidad: get_entidad_pe_li
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_entidad_pe_li&id_entidad=1

// Permite obtener los montos de presupuestos de egresos e ingresos de n entidades: get_n_entidades_pe_li
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_n_entidades_pe_li&id_entidad=1,2,3

// Permite obtener toda la informacion relacionada con una entidad: get_entidad_todos_datos
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_entidad_todos_datos&id_entidad=1

// Permite obtener toda la informacion relacionada con n entidades: get_n_entidades_todos_datos
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_n_entidades_todos_datos&id_entidad=1,2,3

// Permite obtener el catalogo de todas las columnas de la tabla base del reporte imco: get_catalogo_reporte_imco
LISTO
http://desarrollo.optimit.com.mx/auditoria_coahuila/web_service.php?accion=get_catalogo_reporte_imco

