Cumplimiento de un requerimiento de todas las entidades de un tipo 

Parametros: 
* accion (string): get_cumplimiento_todas_entidades_un_criterio
* id_tipo_criterio (int): id del criterio deseado

Ejemplo de llamada:
* http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_cumplimiento_todas_entidades_un_criterio&id_criterio=1   


Ejemplo de respuesta:

```json 
{"1":
	{
		"datos_entidad":{
			"id":"1",
			""tipo_entidad":"Municipios",
			"nombre":"ABASOLO",
			"nombre_completo":"ABASOLO",
			"descripcion":"El municipio de Abasolo se ..."
		},
		"criterios":{
			"1":{
				"porcentaje_cumplimiento":"1",
				"concepto":"\u00bfLa Ley de Ingresos est\u00e1 disponible en la p\u00e1gina del Congreso local? ",
				"respuesta_criterio":"La ley de ingresos del municipio de Abasolo, si .."
			}
		}
	},
	...
}
```
***
Volver al inicio [[home]]