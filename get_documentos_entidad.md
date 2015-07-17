Detalle de cumplimiento de informacion de una entidad

Parametros: 
* accion (string): get_evaluacion_entidad
* id_entidad (int): id de la entidad deseada 

Ejemplo de llamada:
* http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_documentos_entidad&id_entidad=1

Ejemplo de respuesta:

```json 
{"1":
    {"datos_entidad":
        {"id":"1",
        "tipo_entidad":"Municipios",
        "nombre":"ABASOLO",
        "descripcion_corta":"El municipio de Abasolo ...",
        "nombre_completo":"ABASOLO"},
    "documentos":{
        "reporte_imco":{
            "2":{"nombre_archivo":"Ley201401.pdf",
                "url":"http:\/\/www.congresocoahuila.gob.mx\/portal\/wp-content\/uploads\/2014\/11\/Ley201401.pdf",
                "concepto":"\u00bfLa Ley de Ingresos est\u00e1 disponible en la p\u00e1gina del Congreso local? "},
            "41":{...}, ...
        },
        "generales":{
            "Cuentas p\u00fablicas municipales":{...},
            "Informaci\u00f3n Presupuestal":{...},
            "Valuaci\u00f3n Actuarial":{...}
        }
    }
}
```
***
Volver al inicio [[home]]