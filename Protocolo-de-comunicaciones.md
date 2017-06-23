# ARQUITECTURA DEL SISTEMA

Los robots disponen de un PC donde se ejecutan los diferentes módulos que permiten la conducción autónoma. Dichos módulos se han desarrollado de manera que se puedan comunicar entre ellos a través del sistema de ROS (Robot Operating System). 
Uno de estos módulos, Websocket Server, es el encargado de proporcionar el canal de comunicaciones el canal de comunicaciones a sistemas externos, siendo posible el intercambio de datos sin necesitar instalar ROS. También disponen de un router Wifi, necesario para poder comunicarse con cada uno de ellos sin utilizar ningún cableado a través de la zona de trabajo.

La forma de solicitar la conexión al servidor Websocket es a través de la petición  HTTP “ws://XXX.XXX.XXX.XXX:YYYY/ws”. Una vez se establece dicha conexión, ésta no se cerraría hasta que el cliente terminase la conexión.

El listado de estaciones se obtiene con una petición a "http://UUU.UUU.UUU.UUU:VVVV/stop_stations.xml". En el fichero "stop_stations.xml" se guarda la información de las diferentes estaciones de parada a las que los robots van a ir.

```
<stop_stations>
	<station>
		<name>a</name>
		<x>32</x>
		<y>9.5</y>
		<theta>0</theta>
	</station>
	<station>
		<name>aa</name>
		<x>33</x>
		<y>10.5</y>
		<theta>0</theta>
	</station>
	<station>
		<name>aaa</name>
		<x>34</x>
		<y>11.5</y>
		<theta>0</theta>
	</station>
</stop_stations>
``` 

# DESCRIPCIÓN DE LOS MENSAJES

Los mensajes pueden clasificarse en mensajes de entrada y mensajes de salida.

Por un lado, todos los mensajes que recibe el servidor son “action” (acción). Hay varios tipos de acción que se pueden recibir, y con cada una existe una estructura del mensaje diferente.

| Variable  | Descripción |
| ------------- | ------------- |
| action_type  | Tipo de acción a ejecutar en el servidor  |
| ---------  | Variables específicas para cada tipo de acción  |

Por otra parte, los mensajes que envía el servidor pueden ser de dos formas: “ack” (confirmación), siendo la respuesta de los mensajes de acción; y “error”. Ambos tipos de mensaje se generan en respuesta de los mensajes de acción. 

Así como la estructura de los mensajes de confirmación dependen del tipo de acción que se ha recibido, los mensajes “error” siempre están compuestos por la misma estructura:

* ACK 

| Variable  | Descripción |
| ------------- | ------------- |
| action_type  | Tipo de acción ejecutada en el servidor  |
| ---------  | Variables específicas para cada tipo de acción  |

* ERROR

| Variable  | Descripción |
| ------------- | ------------- |
| description| Descripción del error  |
| request | Se proporciona el mensaje "action" que ha generado el resultado de error  |


# Listado de mensajes

* [GET STATE](https://github.com/Compet2017/Competicion/wiki/Get-State)
* [INSERT GOAL](https://github.com/Compet2017/Competicion/wiki/Insert-Goal)
* [GET ROUTE](https://github.com/Compet2017/Competicion/wiki/Get-Route)
* [RESET](https://github.com/Compet2017/Competicion/wiki/Reset)
* [CANCEL FOLLOWING](https://github.com/Compet2017/Competicion/wiki/Cancel-Following)

