Obtiene el catalogo de un tipo de entidades 

Parametros: 
* accion (string): get_catalogo_entidades_x_tipo_entidad
* id_tipo_entidad (integer): es el id del tipo de entidad deseado

Ejemplo de llamada:
* http://tnservice.asecoahuila.gob.mx/web_service.php?accion=get_catalogo_entidades_x_tipo_entidad&id_tipo_entidad=6

Ejemplo de respuesta:

```json 
{"1":
	{
		"id":"1",
		"tipo_entidad":"Municipios",
		"nombre":"ABASOLO",
		"descripcion_250":"El municipio de Abasolo se localiza en ...",
		"nombre_completo":"ABASOLO"
	},
	...
}
```
***
Volver al inicio [[home]]