Regresa todos los datos asociados a una entidad
http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_entidad_todos_datos&id_entidad=1
get_n_entidades_todos_datos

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
Volver al inicio [[home]]
