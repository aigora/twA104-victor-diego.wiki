Bienvenido a la wiki de twA104-victor-diego !

CONTENIDO

El proyecto es un cruce de semáforos con un botón que controla a uno de los semáforos y dos sensores de distancia que calculan la velocidad en el otro semáforo y la representan en una pantalla LCD

OBJETIVOS

Que el radar de velocidad sea capaz de leer las distancias y escribirlas en la pantalla LCD de manera precisa y veloz.
Que tanto si no ocurre nada como si se dan todos los casos posibles los semáforos sigan funcionando y cambiandose entre ellos.

RESULTADO

Aunque si se ponen objetos muy cerca de los sensores se altera el calculo de la velocidad, por lo demás funcionan correctamente.

GUIA

El programa funciona solo, permitiendo al usuario pulsar el botón y que haga efecto cuando el semáforo 1 está en verde (para los coches) y medir la velocidad cuando esté encendido el semáforo 2.

FUNCIONES

Función Ping:![](v1.PNG)
El uso de la función sirve para, que a través de los parámetros del sensor, la ecuacion te calcule la distancia a la que se encuentra el objeto del sensor. Esta función nos sirve para ambos sensores y se encarga de devolvernos la distancia en centímetros, para luego usarla como variable.

