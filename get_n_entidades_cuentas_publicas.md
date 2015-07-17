Regresa las cuentas publicas de n municipios

Parametros: 
* accion (string): get_n_entidades_cuentas_publicas
* id_entidad (string): son los ids de las entidades deseadas separadas por comas 

Ejemplo de llamada:
* http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_n_entidades_cuentas_publicas&id_entidad=1,2,3 

Ejemplo de respuesta:

```json 
{"1":
	{
		"datos_entidad":{
			"id":"1",
			"tipo_entidad":"Municipios",
			"nombre":"ABASOLO",
			"nombre_completo":"ABASOLO",
			"descripcion":"El municipio de Abasolo se localiza en ..."
		},
		"cuentas_publicas":{
			"2014":{
				"Estado de Situaci\u00f3n Financiera":{
					"Activo":{
						"concepto":"Activo",
						"valor":"9611415.03"
					},
					"Pasivo":{
						"concepto":"Pasivo",
						"valor":"2880990.98"
					},
					"Hacienda P\u00fablica\/Patrimonio":{
						"concepto":"Hacienda P\u00fablica\/Patrimonio",
						"valor":"6733919.01"
					}
				},
				"Estado de Actividades":{
					"Ingresos":{
						"concepto":"Ingresos",
						"valor":"16452765.77"
					}
				},
				"Gastos y Otras P\u00e9rdidas":{
					"Gastos y Otras P\u00e9rdidas":{
						"concepto":"Gastos y Otras P\u00e9rdidas",
						"valor":"16562926.26"
					}
				}
			}
		}
	},
	...
}
```
***
Volver al inicio [[home]]