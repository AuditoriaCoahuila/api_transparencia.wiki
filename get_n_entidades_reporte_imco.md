Obtiene los valores de los conceptos del reporte del IMCO para n entidades
http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_n_entidades_reporte_imco&id_entidad=1,2,3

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