Voy a utilizar la Wiki del repositorio para tomar notas del curso.

Web interesante sobre diseño y control con Arduino: [Smartians are cloud-connected motors that breathe new life into the things around you.](https://www.frolicstudio.com/portfolio/smartians)

Diseño 3d:
Autodesk (versión Fussion) versión para educación licencia de 3 años.
Freecad.

Arduinojson.

No usar el pin 13 de Arduino porque al resetear da señales transitorias de activación que no se producen en otros pines (12...).

Alternativa de AppInventor sería Bluetooth Electronics para Android para generar interfaces de control vía bluetooth:
[Bluetooth Electronics](https://play.google.com/store/apps/details?id=com.keuwl.arduinobluetooth&hl=es)
El orden por niveles de programación gráfica sería:

* Scrath.
* Scrath para Arduino.
* Arduino blocks.

Servidor MQTT para telemetría. Servidor Mosquito de envío/recepción de mensajes.
Un Arduino publica por ejemplo el que controla los sensores y otro arduino susbcribe (sala de control) y lleva las alarmas o actuadores. Nodered para programar IoT. 



