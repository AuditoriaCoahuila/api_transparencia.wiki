Regresa los datos de ley de ingresos y presupuesto de egresos para una entidad
http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_entidad_pe_li&id_entidad=1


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