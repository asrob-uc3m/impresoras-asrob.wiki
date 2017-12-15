En esta página documentaremos de forma cronológica todo lo que vayamos haciendo en las reuniones de [[Grupo de trabajo | Printer One; A Clone Wars Story]].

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
  * Dado que tenemos en el armario otra RAMPS nuevecita de BQ (tiene 5 pololu y hasta pantalla LCD), se plantea que podamos evaluar la posibilidad de sustituir la actual por esa y ver si cambia el comportamiento de la impresora. 

## Noviembre de 2017

### 28 de noviembre de 2017 [intervencion]
<img align="right" width="200" src="https://raw.githubusercontent.com/wiki/asrob-uc3m/impresoras-asrob/files/images/2017_11_28_Dedalo_flexible_web.jpg"><br>
TODO