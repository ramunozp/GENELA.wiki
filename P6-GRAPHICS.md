### índice
1. [Notas Importantes](https://github.com/ramunozp/GENELA/wiki/P1---GENELA--USER-CONTROL#1--notas-importantes)
1. [Historia](https://github.com/ramunozp/GENELA/wiki/P1---GENELA--USER-CONTROL#2--historia)
1. [Instalación](https://github.com/ramunozp/GENELA/wiki/P1---GENELA--USER-CONTROL#3--instalacion)
1. [SideBar](https://github.com/ramunozp/GENELA/wiki/P2-SIDEBAR#4--sidebar)
1. [TopBar](https://github.com/ramunozp/GENELA/wiki/P3-TOPBAR#5--topbar)
1. [Notify](https://github.com/ramunozp/GENELA/wiki/P4-NOTIFY#notify)
1. [Sweet Alert](https://github.com/ramunozp/GENELA/wiki/P5-SWEET-ALERT#sweet-alert)
1. Graphics
1. Input Style
1. Stats Panel

***

# Graphics

Este control permite generar gráficos, pudiendo escoger los siguientes tipos:
1. Bar
1. Line
1. Radar
1. Pie
1. Doughnut
1. polarArea

Este control esta basado en un a estructura de datos (SDT) la cual es alimentada desde un "data provider" de GeneXus.

<imagen SDT>

## SDT

### LabelXAxis
Es esta sección estará todos los "label" del eje X.
* label -> Item: El valor del label en sí. Deben haber tantos, como datos a graficar.

### Graphics -> GraphicsItem
Aquí esta todo lo relacionado con el gráfico. Esta se puede repetir tantas veces como datos a graficar.
* Data -> DataItem: Agrupa los datos del grafico.
* Attributes: atributos del grafico.
  * label: etiqueta de los datos.
  * colorBorder: color de borde.
  * borderWidth: ancho del borde.
  * fill: rellenar.
  * pointBackgroundColor: color de los puntos.
  * pointBorderColor: color del borde de los puntos.
  * pointHoverBackgroundColor: color del punto al tener el foco del mouse.
  * pointHoverBorderColor: color del bordel al tener el foco del mouse.
  * type: tipo de grafico.
  * borderDash: tamaño el borde.
  * tension: 
* ColorRender -> background: color del grafico.
* Options: Opciones adicionales que son aplicables al gráfico completo.
  * Legend: atributos para la leyenda.
    * fontColorLegend: color de la fuente.
    * fontSizeLegend: tamaño de la fuente.
    * display: si se despliega o no en el render (true o false).
    * position: posición de la leyenda. los valores posibles son top, right, left, bottom
  * Title: Titulo del gráfico.
    * title: titulo en sí.
    * fontColorTitle: color de la fuente.
    * fontSizeTitle: tamaño de la fuente.
  * Scale: escala del grafico, pudiendo indicarle el máximo y el mínimo rango de datos a visualizar.
    * suggestedMin: valor minimo.
    * suggestedMax: valor Maximo
  * width: ancho Maximo del renderizado. Por lo general se manejan en porcentajes, ejemplo 99% lo que ocupara el 99% del contenedor.
  * border_whidth: indica el ancho del borde del renderizado.
  * border_color: color del borde.
  * border_type: tipo de borde. Los valores posibles son none, hidden, dotted, dashed, solid, double, groove, ridge, inset, outside.

## Metodos
### EmailRegister
Aquí se debe ingresar un mail para que el control se desbloquee.

En GeneXus

`RAMP_AddOns_SweetAlert1.EmailRegister = "su@email"`

### Como usar?
Para usarlo, solo basta entregarle resultado del dataProvider a una variable del tipo del SDT, el cual debe estar asignado a la propiedad del UC llamada DATA (propiedades del UC).

En GeneXus

`&sdt_AddOns_Graphics = dp_AddOns_Graphics.Udp()`

<imagen Properties UC>