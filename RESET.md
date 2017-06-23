
# RESET

Rearmar el robot para recuperarse del estado de error / Planificar para la meta almacenada y arrancar cuando la ruta haya sido calculada.

## action:

El mensaje a enviar es:

| Variable  | Descripción de la variable |
| ------------- | ------------- |
| action_type | Tipo de acción que se desea ejecutar en el servidor |


```
{ “action”: 
	{
	“action_type” : “reset” 
	}
}


```

## ack

| Variable  | Descripción de la variable |
| ------------- | ------------- |
| action_type | Tipo de acción ejecutada en el servidor |

```
{ “ack”: 
	{
	“action_type” : “reset” 
	}
}

```
