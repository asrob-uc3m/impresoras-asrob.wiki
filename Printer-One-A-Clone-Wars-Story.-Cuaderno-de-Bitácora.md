En esta página documentaremos de forma cronológica todo lo que vayamos haciendo en las reuniones de [[Grupo de trabajo | Printer One A Clone Wars Story]].

Las intervenciones que se realicen fuera de dicho contexto también se documentarán aquí siguiendo el mismo orden, y se las etiquetará con el texto [intervencion]

# 2017

## Diciembre de 2017

### 1 de diciembre de 2017 [intervencion]
Ante la posibilidad de necesitar las impresoras para formar nuevos operadores la próxima semana, [@Siotma](https://github.com/Siotma) se acercó un rato de 17:00 a  19:00:
* En Hija Resurrection:
  * Se finalizó la instalación de la nueva fuente de alimentación de Hija Resurrection y con el objetivo de dejarla operativa ([Ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/35#issuecomment-348684235)).
  * Tras conectorizar la fuente de alimentación y conectarla a la impresora, se realizó una prueba de calentamiento insatisfactoria: el calentador del extrusor no funcionaba, como ya pasó en otra ocasión. Dado que pretendemos que la impresora sea fiable y aprovechando que teníamos otro calentador nuevecito en el armario, el calentador fue sustituido.
  * Para cambiarlo, hubo que desmontar el extrusor puesto que el prisionero que afianza el calentador era inaccesible ya que estaba orientado hacia arriba. Finalmente, se montó el extrusor de nuevo, dejando el prisionero orientado hacia abajo para facilitar su accesibilidad en un futuro.
  * Se realizó una nueva prueba de calentamiento de cama y extrusor, satisfactoria, aunque el extrusor calentaba muy lentamente.
  * Lo más preocupante vino cuando se intentó mover los motores: al moverse, provocan una caída de potencia considerable en el resto de la impresora, y mientras están alimentados, la fuente de alimentación emite un ruido electrónico poco recomendable. Incluso, si se insiste mucho con el movimiento, la fuente acaba apagándose, probablemente que por seguridad.
  * Con la información de los dos últimos puntos, se plantea que nunca hemos evaluado la calidad de la electrónica de esta impresora: calidad de la RAMPS, calidad de los MOSFET  y calidad de los pololu, principalmente. Se sospecha que unos MOSFET de baja calidad pueden provocar un calentamiento lento e ineficiente del extrusor y que si alguno, de los pololu estuviera defectuoso podría interferir en el funcionamiento del resto de los componentes.
  * Dado que tenemos en el armario otra RAMPS nuevecita de BQ (tiene 4 pololu y hasta pantalla LCD), se plantea que podamos evaluar la posibilidad de sustituir la actual por esa y ver si cambia el comportamiento de la impresora. 

## Noviembre de 2017

### 28 de noviembre de 2017
<img align="right" width="300" src="https://raw.githubusercontent.com/wiki/asrob-uc3m/impresoras-asrob/files/images/2017_11_28_Dedalo_flexible_web.jpg"></img>
En la reunión de hoy (18:00 a 21:00 horas), hemos trabajado en lo siguiente:
* En Dédalo, ya estamos cerca de terminar con su puesta a punto ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/31)):
  * Se han impreso cuatro piezas para facilitar el ajuste de la nivelación de la cama caliente ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/31#issuecomment-347659805)).
  * Se han instalado las piezas anteriores con la ayuda de muelles y tornillos más largos, y se han realizado pruebas de impresión satisfactorias ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/31#issuecomment-347679986)) (ver imagen).
  * Se han actualizado los perfiles de impresión en GitHub ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/31#issuecomment-347688363)).
* En Hija Resurrection:
  * Se ha iniciado el proceso para sustituir por completo la antigua fuente de alimentación ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/35#issuecomment-347843025)).
  * Tras analizar las conexiones y el cableado de los sensores de temperatura, se han mejorado el cableado de ambos sensores y las soldaduras del termistor del extrusor ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/35#issuecomment-347914657)).
* En Blacky:
  * Se han impreso correctamente distintas piezas, entre ellas las piezas de ajuste de la cama de Dédalo, lo que prueba el buen estado de esta impresora ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/33#issuecomment-347916271)).

* En los PCs de Hija Resurrection y Blacky se ha detectado que no es posible guardar nuevos perfiles de impresión. Esto es un problema de cara a realizar nuevos ajustes por lo que debe subsanarse ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/38)).

### 22 de noviembre de 2017
<img align="right" width="300" src="https://raw.githubusercontent.com/wiki/asrob-uc3m/impresoras-asrob/files/images/2017_11_22_Heating_curves_blacky_new_power_supply.jpg"></img>
En la reunión de hoy (17:00 a 21:00 horas), hemos trabajado en lo siguiente:
* En Dédalo, se ha continuado con su puesta a punto ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/31#issuecomment-346937941)):
  * Se ha colocado la varilla superior del soporte de filamento tras haberla cortado a medida.
  * Se ha colocado una bobina de filamento en el nuevo soporte y se ha comprobado su estabilidad y robustez.
  * Se ha impreso una pieza para ventilador de capa.
* En Blacky, se ha sustituido la fuente de alimentación ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/33#issuecomment-346625263)):
  * Tras los numerosos problemas que daba la fuente anterior, no merece la pena continuar utilizándola.
  * Se ha sustituido por otra fuente de alimentación de menor potencia que la anterior, aunque igualmente presenta buena capacidad de calentamiento (ver imagen).
  * Con la nueva fuente de alimentación, los problemas de encendido han desaparecido.

### 21 de noviembre de 2017
<img align="right" width="300" src="https://raw.githubusercontent.com/wiki/asrob-uc3m/impresoras-asrob/files/images/2017_11_21_Working_on_Dedalo.jpg"></img>
En la reunión de hoy (19:00 a 21:00 horas), hemos trabajado en lo siguiente:
* En Dédalo, se ha continuado con su puesta a punto ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/31#issuecomment-346937941)):
  * Se ha colocado el soporte para el filamento, para lo cual se ha tenido que desmontar una parte importante de la estructura de la impresora para añadir nuevas tuercas y arandelas que afiancen el sistema (ver imagen).
  * Tras la colocación de las tuercas, se ha procedido a volver a montar la estructura, comprobando que se respetaban las medidas correctas.
  * Finalmente se realizaron algunas pruebas de impresión sencillas.

### 15 de noviembre de 2017
<img align="right" width="300" src="https://raw.githubusercontent.com/wiki/asrob-uc3m/impresoras-asrob/files/images/2017_11_15_Blacky_spool_holder_for_Dedalo.jpg"></img>
En la reunión de hoy (16:00 a 20:00 horas), hemos trabajado en lo siguiente:
* En Blacky:
  * La fuente de alimentación hoy ha funcionado correctamente y se han podido imprimir dos piezas para el soporte de filamento de Dédalo ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/33#issuecomment-344990311)) (ver imagen).
* En Hija Resurrection, se han hecho pruebas de impresión para comprobar si continúa el problema de falta de potencia ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/35#issuecomment-344990853)):
  * Se ha sustituido el filamento negro que tan malos resultados daba por un recorte de filamento amarillo utilizando para ello una bobina vacía.
  * Se han impreso dos piezas de prueba, con éxito.
* En Dédalo, se ha continuado su puesta a punto ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/31#issuecomment-344783262)):
  * Se ha sustituido el microcontrolador de la placa por uno más potente, se le ha flasheado un bootloader y ya es posible subir nuevos firmwares.
  * Se ha subido una versión ajustada de Marlin
  * Se le ha dotado de una bobina para el filamento.
  * Se le ha dotado de un soporte para filamento, impreso por Blacky.
* Además, se ha hecho un nuevo backup de los PCs ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/3#issuecomment-344913565)).

### 13 de noviembre de 2017
<img align="right" width="300" src="https://raw.githubusercontent.com/wiki/asrob-uc3m/impresoras-asrob/files/images/2017_11_13_Dedalo_CaliCat.jpg"></img>
En la reunión de hoy (9:00 a 13:00 horas), hemos trabajado en lo siguiente:
* En Dédalo, se ha continuado su puesta a punto ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/31#issuecomment-343892021)):
  * Se ha continuado investigando cómo subir un Marlin a la placa, o flashear un nuevo bootloader, sin éxito.
  * Se han realizado pruebas de impresión con el nuevo extrusor, en las que se observan claramente cómo las oscilaciones en el eje Y han desaparecido (ver imagen).
* En Blacky:
  * Se han implementado las mismas modificaciones en el script de invitado que hace dos semanas se hicieron en el PC de Hija Resurrection ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/2#issuecomment-344012705)).
  * Ha sido imposible imprimir ninguna pieza dado que la fuente de alimentación ha dado problemas durante toda la sesión ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/33#issuecomment-343999612)).
* En Hija Resurrection:
  * Se ha añadido una nueva fuente de alimentación dedicada a la cama caliente, y se han impreso piezas de prueba con éxito ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/35#issuecomment-344007565)).


### 09 de noviembre de 2017
<img align="right" width="300" src="https://raw.githubusercontent.com/wiki/asrob-uc3m/impresoras-asrob/files/images/2017_11_09_Dedalo_new_extruder.jpg"></img>
En la reunión de hoy (19:00 a 21:00 horas), hemos trabajado en lo siguiente:
* En Blacky, se ha continuado investigando el encendido de la nueva fuente de alimentación ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/33#issuecomment-343455991)).
  * La prueba de encendido se ha realizado con éxito, incluso se ha podido imprimir una pieza de prueba.
  * Como ya se tiene una teoría sólida del funcionamiento de la fuente de alimentación, se han soldado un interruptor y dos leds que faciliten su uso.
* En Dédalo, se ha continuado con su puesta a punto ([ver Issue](https://github.com/asrob-uc3m/impresoras-asrob/issues/31#issuecomment-343311065)):
  * Se ha sustituido la pieza del extrusor por una nueva que permite su fijación mediante tornillos.
  * Para acoplar correctamente la pieza se ha tenido que mecanizar los agujeros de sujección del motor para permitir que los engranajes queden juntos. De lo contrario hubieran sido necesarios nuevos engranajes.
  * Se ha continuado investigando cómo subir un Marlin a la placa, sin éxito.
