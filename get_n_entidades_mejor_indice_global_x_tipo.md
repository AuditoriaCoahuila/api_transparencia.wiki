n entidades de un tipo con el mayor indice de cumplimiento 

Parametros: 
* accion (string): get_n_entidades_mejor_indice_global_x_tipo
* id_tipo_entidad (int): id del tipo de entidad deseada
* n (int): numero de entidades 

Ejemplo de llamada:
* http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_n_entidades_mejor_indice_global_x_tipo&id_tipo_entidad=6&n=2

Ejemplo de respuesta:

```json 
{"38":
	{
		"porcentaje_cumplimiento":0.63333333333333,
		"datos_entidad":{
			"id":"38",
			"tipo_entidad":"Municipios",
			"nombre":"ZARAGOZA",
			"nombre_completo":"ZARAGOZA",
			"descripcion":"El municipio de Zaragoza se localiza ..."
		}
		,
		"criterios":{
			"1":{
				"porcentaje_cumplimiento":"1",
				"concepto":"\u00bfLa Ley de Ingresos est\u00e1 disponible en la p\u00e1gina del Congreso local? ",
				"respuesta_criterio":"La Ley de ingresos del municipio de Zaragoza ...."
			},
			...
		}
	},
	...
}
```
***
Volver al inicio [[home]]