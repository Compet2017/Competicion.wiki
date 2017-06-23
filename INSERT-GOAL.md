# INSERT GOAL

Enviar una determinada estación como próxima meta para la cual se planificará la ruta.

## action:

El mensaje a enviar es:

| Variable  | Descripción de la variable |
| ------------- | ------------- |
| action_type | Tipo de acción que se desea ejecutar en el servidor |
| x | Componente X de la posición actual (m) |
| y | Componente Y de la posición actual (m) |
| theta | Orientación actual del robot (rad) |
| name | Nombre de la estación de parada a la que se desea que vaya el robot |

```
{ “action”: 
	{
	“action_type” : “insert_goal”,
    “x” : 123.4 ,
	“y” : 123.4 ,
	“theta” : 123.4,
	“name” : “……”
	}
}


```

## ack

| Variable  | Descripción de la variable |
| ------------- | ------------- |
| action_type | Tipo de acción que se desea ejecutar en el servidor |


```
{ “ack”: 
	{
	“action_type” : “insert_goal” 

	}
}

```