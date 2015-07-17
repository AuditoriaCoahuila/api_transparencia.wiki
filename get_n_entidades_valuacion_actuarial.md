Regresa la valuacion actuarial de n municipios

Parametros: 
* accion (string): get_n_entidades_valuacion_actuarial
* id_entidad (integer): es una lista de ids de entidades deseadas separadas por comas

Ejemplo de llamada:
* http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_n_entidades_valuacion_actuarial&id_entidad=1,2,3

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
		"valuacion_actuarial":{
			"2013":{
				"Personal Activo":{
					"N\u00famero de trabajadores":{
						"concepto":"N\u00famero de trabajadores",
						"valor_hombre":"71",
						"valor_mujer":"52",
						"valor_total":"123"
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