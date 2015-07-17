Regresa los datos de ley de ingresos y presupuesto de egresos para n entidades


Parametros: 
* accion (string): get_n_entidades_pe_li
*  (integer): 

Ejemplo de llamada:
* http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_n_entidades_pe_li&id_entidad=1,2,3 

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
		"li_pe":{
			"pe_oficial":"19798540",
			"li_oficial":"18638290",
			"pe_auditoria":"19798540",
			"li_auditoria":"18638290",
			"pe_diferencia":"0",
			"li_diferencia":"0"
		}
	},
	...
}
```
***
Volver al inicio [[home]]