Producto {
		"ean": "",
		"descripcion": "",
		"categorias": [],
		"precios": [{ "comercio": "_idComercio",
					"importe": "",
					"fecha": ""
		
					}]
}

Comercio {
	"nombre": "",
	"direccion":"",
	"ubicacion":  {
					"longitud":"",
					"latitud":""					
					},
	"cadena":"ObjectId()",
	"nombreCadena":"",
	"promociones":[],
	"telefono";""
}
Cadena{
	"nombre":"",
	"promociones": []
}
Provincia {
	"nombre":"",
	"localidades":[{
			"nombre":""
	}]
}
Ubicaciones{
	"nombre":"",
	"longitud":"",
	"latitud";"",
	"radio"
}
Tarjetas{
	"nombre":"",
	"tipo":"",
	"institucion":"",
	"promociones":[]
}
ListaDeCompras{
	"nombre":"",	
	"productos":[{"nombre":"",
				"descripcion":"",
				"cantidad":""
	}]
}
/*Meto acá realizadas, simuladas y chango, según el estado*/
Compras {
	"estado":""
	"fecha":"",
	"comercio": {
				"nombre":"",
				"longitud":"",
				"latitud";""
				},
	"productos":[{"nombre":"",
				"descripcion":"",
				"cantidad":"",
				"precio":"",
				"descuento"
	}],
	"total":"",
	"descuento":""
}
/*Datos del usuario*/
Usuario{
	"usuario":"",
	"nativo":{
				"token":"",
				"vencimiento":""
			},
	"facebook":{
				"token":"",
				"vencimiento":""
			},
	"google":{
				"token":"",
				"vencimiento":""
			},
	"descuentoAcumulado":""
}
PrecioRelevado{
	"fecha":"",
	"usuario":"",
	"ubicacion":{
					"longitud":"",
					"latitud":"",
					"comercio": ObjectId()
				},
	"descripcion":"",
	"ean":"",
	"importe":"",
}