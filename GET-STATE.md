# GET STATE

Obtiene el estado actual del robot. 

## action:

El mensaje a enviar es:

| Variable  | Descripción de la variable |
| ------------- | ------------- |
| action_type | Tipo de acción que se desea ejecutar en el servidor |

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
| status| Determina el modo en el que está funcionando el robot. Véase [estados](#Estados)|
| x  | Componente X de la posición actual (m)  |
| Y  | Componente Y de la posición actual (m)  |
| theta  | Orientación actual del robot (rad)  |
| wheel_speed| Velocidad actual de la rueda motriz (m/s)  |
| wheel_deviation| Desviación de la rueda con respecto a la dirección actual (rad)  |
| warnings| Array de cadenas de texto con las descripciones de cada aviso que se recibe por el bus CAN del robot. El formato de la cadena es de la forma "12.X.X.Description" donde: "12.": Identificador de la variable CAN de avisos y alarmas. "X.X": byte y bit de dicho byte que identifica el tipo de aviso. |
| alarms| Array de cadenas de texto con las descripciones de cada alarma que se recibe por el bus CAN del robot. Que exista alguna alarma activada implica que el robot no se puede mover. Dependiendo de la alarma, podría ser necesario un acuse manual en el robot. El formato de la cadena es de la forma "12.X.X.Description" donde: "12.": Identificador de la variable CAN de avisos y alarmas. "X.X": byte y bit de dicho byte que identifica el tipo de alarma. |


### Estados

* MANUAL: El robot solo puede ser tripulado por el usuario.
* AUTO SAFE STOP: El robot espera a que se le envíe un “reset” para que empiece a calcular (en caso de que se le haya indicado una estación de parada).
* AUTO WAITING ROUTE: El robot está calculando una ruta.
* AUTO FOLLOWING ROUTE: El robot está siguiendo la ruta calculada.
* AUTO TELEOP: El robot está siendo teleoperado. Se entra en este modo cada vez que se envían comandos de teleoperación y el modo previo no era MANUAL. El “reset” termina este modo, volviendo a AUTO SAFE STOP o AUTO WAITING ROUTE dependiendo si hay una estación de parada almacenada.
* AUTO ERROR: El robot no se mueve. Hay alguna alarma activada o ha habido algún problema en los diferentes módulos. Este estado de error es generado por el módulo de supervisión.
* –TYPE_1- … -TYPE_N- WATCHDOG ERROR: Existen problemas de comunicación a la hora de recibir los mensajes que el servidor Websocket necesita. TYPE_x indica cuál de ellos es. Este estado de error es generado por el módulo del servidor Websocket


### Ejemplo de respuesta

```
{ “ack”: 
	{
    “action_type” : “get_state” 
    “state” :
	    {
	    “id” : “……”,
	    “current_goal” : “……”,
	    “status” : “……” ,
	    “x” : 123.4,
	    “y” : 123.4,
	    “theta” : 123.4,
	    “wheel_speed” : 123.4,
	    “wheel_deviation” : 123.4,
	    “warnings” : 
            [
            “12.X.X : warning description 1”,
            “12.X.X : warning description 2”
            ]
	    “alarms” : 
            [
            “12.X.X : alarm description 1”,
            “12.X.X : alarm description 2”
            ]
    	}
    }
}


```

