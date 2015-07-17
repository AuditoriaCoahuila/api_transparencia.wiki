Obtencion de relacion de documentos de n entidades 

Parametros: 
* accion (string): get_documentos_n_entidades
* id_entidad (string): cadena de ids de entidades deseadas separadas por una coma 

Ejemplo de llamada:
* http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_documentos_n_entidades&id_entidad=1,2,3

Ejemplo de respuesta:

```json 
{"1":
	{
		"datos_entidad":{
			"id":"1",
			"tipo_entidad":"Municipios",
			"nombre":"ABASOLO",
			"descripcion_corta":"El municipio de Abasolo se localiza en ....",
			"descripcion_250":"El municipio de Abasolo se localiza en .",
			"nombre_completo":"ABASOLO"
		},
		"documentos":{
			"reporte_imco":{
				"2":{
					"nombre_archivo":"Ley201401.pdf",
					"url":"http:\/\/www.congresocoahuila.gob.mx\/portal\/wp-content\/uploads\/2014\/11\/Ley201401.pdf",
					"concepto":"\u00bfLa Ley de Ingresos est\u00e1 disponible en la p\u00e1gina del Congreso local? "
				},
				...
			}
			"generales":{
				"Informaci\u00f3n Presupuestal":{
					"160":{
						"nombre_archivo":"allende",
						"url":"http:\/\/35161abc480623469b29-e69c1596827deb8b9c58fbb5c74a3545.r37.cf2.rackcdn.com\/2-. Cuentas P\u00fablicas Municipales 2014\/2.2 38 Cuentas P\u00fablicas 2014 PDF\/allende.pdf",
						"anio":"2014"
					},
					...
				},
				...
			}
			"criterios": {
				"1":{
					"porcentaje_cumplimiento":"1",
					"concepto":"\u00bfLa Ley de Ingresos est\u00e1 disponible en la p\u00e1gina del Congreso local? ",
					"respuesta_criterio":"La ley de ingresos del municipio de Abasolo, ..."
				},
				...
			}
		}
	},
	...
}
```
***
Volver al inicio [[home]]