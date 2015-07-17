Regresa todos los datos asociados a n entidades

Parametros: 
* accion (string): get_n_entidades_todos_datos
* id_entidad (string): cadena de id de entidades deseadas separadas por comas

Ejemplo de llamada:
* http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_n_entidades_todos_datos&id_entidad=1,2,3

Ejemplo de respuesta:

```json 
{"1":
	{
		"porcentaje_cumplimiento":{
			"2014":{
				"anio":"2014",
				"porcentaje_cumplimiento":97.5,
				"numero_normas_cumplidas":"78"
			}
		},
		"datos_entidad":{
			"id":"1",
			"tipo_entidad":"Municipios",
			"nombre":"ABASOLO",
			"descripcion_corta":"El municipio de Abasolo ...",
			"descripcion_250":"El municipio de Abasolo se localiza en la ...",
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
			"li_pe": {
				"pe_oficial":"19798540",
				"li_oficial":"18638290",
				"pe_auditoria":"19798540",
				"li_auditoria":"18638290",
				"pe_diferencia":"0","li_diferencia":"0"
			},
			"indicadores": {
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
				}
			},
			"cuentas_publicas": {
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
							"valor":"16452765.77"}
						},
					"Gastos y Otras P\u00e9rdidas":{
						"Gastos y Otras P\u00e9rdidas":{
							"concepto":"Gastos y Otras P\u00e9rdidas",
							"valor":"16562926.26"
						}
					}
				}
			},
			"informacion_presupuestal": {
				"2014":{
					"Ingresos":{
						"Ley de Ingresos 2014":{
							"concepto":"Ley de Ingresos 2014",
							"valor":"326500000"
						},
						"Ingresos Per C\u00e1pita por Municipio":{
							"concepto":"Ingresos Per C\u00e1pita por Municipio",
							"valor":"2387.48126211107"
						}
					},
					"Egresos":{
						"Presupuesto de Egresos 2014 (Adenda)":{
							"concepto":"Presupuesto de Egresos 2014 (Adenda)",
							"valor":"326500000"
						},
						"Egresos Per C\u00e1pita por Municipio":{
							"concepto":"Egresos Per C\u00e1pita por Municipio",
							"valor":"2387.48126211107"
						},
						"Cap\u00edtulo 1000":{
							"concepto":"Cap\u00edtulo 1000",
							"valor":"160480000"
						},
						...
					},
					...
				}
			},
			"valuacion_actuarial": {
				"2013":{
					"Personal Activo":{
						"N\u00famero de trabajadores":{
							"concepto":"N\u00famero de trabajadores",
							"valor_hombre":"592",
							"valor_mujer":"209",
							"valor_total":"801"
						},
						"Edad Promedio":{
							"concepto":"Edad Promedio",
							"valor_hombre":"43.71",
							"valor_mujer":"41.44",
							"valor_total":"43.12"
						}
					},
					"Personal Jubilado y Pensionado":{
						"N\u00famero de trabajadores":{
							"concepto":"N\u00famero de trabajadores",
							"valor_hombre":"88",
							"valor_mujer":"32",
							"valor_total":"120"
						},
						...
					}
				}		
			}
		},
	...
	}
}
```
***
Volver al inicio [[home]]