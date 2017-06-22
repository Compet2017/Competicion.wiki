# GET STATE

Obtiene el estado actual del robot. 

## action:

El mensaje a enviar es:

```
{ “action”: 
	{
“action_type” : “get_state” 
	}
}
```

## ack

| Variable  | Descripción de la variable |
| ------------- | ------------- |
| action_type | Tipo de acción que se desea ejecutar en el servidor |
| state  | Conjunto de variables que determinan el estado actual del robot  |
| id  | Identificador del robot  |
| current_goal| Estación de parada almacenada actualmente en el robot, y por tanto, próxima meta para la que se calculará un camino  |
| status| Determina el modo en el que está funcionando el robot. Véase estados|
| x  | Componente X de la posición actual (m)  |
| Y  | Componente Y de la posición actual (m)  |
| theta  | Orientación actual del robot (rad)  |
| wheel_speed| Velocidad actual de la rueda motriz (m/s)  |
