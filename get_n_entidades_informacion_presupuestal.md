Regresa la información presupuestal de n municipios

Parametros: 
* accion (string): get_n_entidades_informacion_presupuestal
* id_entidad (string): ids de entidades deseadas separadas por una coma 

Ejemplo de llamada:
* http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_n_entidades_informacion_presupuestal&id_entidad=1,2,3

Ejemplo de respuesta:

```json 
{"1":
	{
		"datos_entidad":{
			"id":"1",
			"tipo_entidad":"Municipios",
			"nombre":"ABASOLO",
			"nombre_completo":"ABASOLO",
			"descripcion":"El municipio de Abasolo se localiza ..."
		},
		"informacion_presupuestal":{
			"2014":{
				"Ingresos":{
					"Ley de Ingresos 2014":{
						"concepto":"Ley de Ingresos 2014",
						"valor":"18638290"
					},
					"Ingresos Per C\u00e1pita por Municipio":{
						"concepto":"Ingresos Per C\u00e1pita por Municipio",
						"valor":"17418.9626168224"
					}
				},
				"Egresos":{
					"Presupuesto de Egresos 2014 (Adenda)":{
						"concepto":"Presupuesto de Egresos 2014 (Adenda)",
						"valor":"19798540"
					},
					...
				},
				...
			},
			...
		}
	},
	...
}
					
```
***
Volver al inicio [[home]]