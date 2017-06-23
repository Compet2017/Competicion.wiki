
# GET ROUTE

Obtener los puntos de la ruta que se está siguiendo actualmente.

## action:

El mensaje a enviar es:

| Variable  | Descripción de la variable |
| ------------- | ------------- |
| action_type | Tipo de acción que se desea ejecutar en el servidor |


```
{ “action”: 
	{
	“action_type” : “get_route” 
	}
}


```

## ack

| Variable  | Descripción de la variable |
| ------------- | ------------- |
| action_type | Tipo de acción ejecutada en el servidor |
| route |Ruta que está siguiendo el robot actualmente |
| id | Identificador de la ruta |
| waypoints | Array con el conjunto de puntos de la ruta que se está siguiendo |
| x | Componente X del waypoint (m)|
| y | Componente Y del waypoint (m) |
| theta | Orientación del robot en ese waypoint (rad) |

```
{ “ack”: 
	{
	“action_type” : “get_route” 
	“route” : 
		{
		“id” : 123.4,
		“waypoints” : 
			[
			{ “x” : 123.4, “y” : 123.4, “theta” : 123.4} 
			{ “x” : 123.4, “y” : 123.4, “theta” : 123.4} 
			{ “x” : 123.4, “y” : 123.4, “theta” : 123.4} 
			{ “x” : 123.4, “y” : 123.4, “theta” : 123.4} 			
			]
		}
	}
```