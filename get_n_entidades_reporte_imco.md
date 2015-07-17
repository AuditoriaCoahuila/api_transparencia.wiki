Obtiene los valores de los conceptos del reporte del IMCO para n entidades

Parametros: 
* accion (string): get_n_entidades_reporte_imco
* id_entidad (string): cadena de id de entidades deseadas separadas por comas

Ejemplo de llamada:
* http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_n_entidades_reporte_imco&id_entidad=1,2,3

Ejemplo de respuesta:

```json 
{"1":{
		"datos_entidad":{
			"id":"1",
			"tipo_entidad":"Municipios",
			"nombre":"ABASOLO",
			"nombre_completo":"ABASOLO",
			"descripcion":"El municipio de Abasolo se localiza en ..."
		},
		"indicadores":{
			"1":{
				"id":"1",
				"concepto":"Regi\u00f3n",
				"tipo_dato":"varchar",
				"anio":"2015",
				"valor":"centro"
			},
			"2":{
				"id":"2",
				"concepto":"Mes de aprobaci\u00f3n de la adenda",
				"tipo_dato":"varchar",
				"anio":"2015",
				"valor":"agosto"
			},
			...
		}
	},
	...
}
```
***
Volver al inicio [[home]]