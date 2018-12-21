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

# Notify
Corresponde a paneles que permiten generar paneles de notificaciones, las que cuentan con un titulo, mensaje, tipos de notificación y efectos visuales para la entrada y salida de la notificación.

<a href="https://ibb.co/KNKrtxD"><img src="https://i.ibb.co/3fRCxmv/Captura-de-pantalla-2018-12-09-a-la-s-19-55-33.png" alt="Captura-de-pantalla-2018-12-09-a-la-s-19-55-33" border="0"></a>

## Tipos de notificación
Básicamente, existen 4 tipos de notificación, las que pudieran existir en todo tipo de elementos similares, los que se listan a continuación:
1. Info (Información)
1. Notice (Noticia)
1. Error (Error)
1. Success (Exito)

## Efectos <a href="https://ibb.co/84gpJR8"><img src="https://i.ibb.co/84gpJR8/js-svg.png" alt="js-svg" border="0"></a>
Efectos que están disponibles para ser asignados, tanto a la entrada, como a la salida de la notificación. La totalidad de ellos se pasan a listan a continuación:
1. Bounce
1. flash
1. bounce
1. pulse
1. rubberBand
1. Rubber Band
1. shake
1. headShake
1. Head Shake
1. swing
1. tada
1. wobble
1. jello
1. bounceIn
1. Bounce In
1. bounceInDown
1. Bounce In Down
1. bounceInLeft
1. Bounce In Left
1. bounceInRight
1. Bounce In Right
1. bounceInUp
1. Bounce In Up
1. bounceOut
1. Bounce Out
1. bounceOutDown
1. bounceOutLeft
1. bounceOutRight
1. bounceOutUp
1. fadeIn
1. Fade In
1. fadeInDown
1. Fade In Down
1. fadeInDownBig
1. Fade In Down Big
1. fadeInLeft
1. Fade In Left
1. fadeInLeftBig
1. Fade In Left Big
1. fadeInRight
1. Fade In Right
1. fadeInRightBig
1. Fade In Right Big
1. fadeInUp
1. Fade In Up
1. fadeInUpBig
1. Fade In Up Big
1. fadeOut
1. Fade Out
1. fadeOutDown
1. Fade Out Down
1. fadeOutDownBig
1. Fade Out Down Big
1. fadeOutLeft
1. Fade Out Left
1. fadeOutLeftBig
1. Fade Out Left Big
1. fadeOutRight
1. Fade Out Right
1. fadeOutRightBig
1. Fade Out Right Big
1. fadeOutUp
1. Fade Out Up
1. fadeOutUpBig
1. Fade Out Up Big
1. flipInX
1. Flip In X
1. flipInY
1. Flip In Y
1. flipOutX
1. Flip Out X
1. flipOutY
1. Flip Out Y
1. lightSpeedIn
1. Light Speed In
1. lightSpeedOut
1. Light Speed Out
1. rotateIn
1. Rotate In
1. rotateInDownLeft
1. Rotate In Down Left
1. rotateInDownRight
1. Rotate In Down Right
1. rotateInUpLeft
1. Rotate In Up Left
1. rotateInUpRight
1. Rotate In Up Right
1. rotateOut
1. Rotate Out
1. rotateOutDownLeft
1. Rotate Out Down Left
1. rotateOutDownRight
1. Rotate Out Down Right
1. rotateOutUpLeft
1. Rotate Out Up Left
1. rotateOutUpRight
1. Rotate Out Up Right
1. hinge
1. jackInTheBox
1. Jack In The Box
1. rollIn
1. Roll In
1. rollOut
1. Roll Out
1. zoomIn
1. Zoom In
1. zoomInDown
1. Zoom In Down
1. zoomInLeft
1. Zoom In Left
1. zoomInRight
1. Zoom In Right
1. zoomInUp
1. Zoom In Up
1. zoomOut
1. Zoom Out
1. zoomOutDown
1. Zoom Out Down
1. zoomOutLeft
1. Zoom Out Left
1. zoomOutRight
1. Zoom Out Right
1. zoomOutUp
1. Zoom Out Up
1. slideInDown
1. Slide In Down
1. slideInLeft
1. Slide In Left
1. slideInRight
1. Slide In Right
1. slideInUp
1. Slide In Up
1. slideOutDown
1. Slide Out Down
1. slideOutLeft
1. Slide Out Left
1. slideOutRight
1. Slide Out Right
1. slideOutUp
1. Slide Out Up

## Métodos disponibles
Al momento de programar, existen los siguientes métodos que se pueden usar con este control:
1. EmailRegister
1. setAniEnter
1. setAniExit
1. setIcon
1. setTitle
1. setMessage
1. setShadow
1. setDelay
1. setType
1. setWidth
1. setAniSpeed
1. setPosition
1. showNotify

### EmailRegister

Aquí se debe ingresar un mail para que el control se desbloquee.

En GeneXus
`RAMP_AddOns_Notify1.EmailRegister("su@email")`

### setAniEnter

Como se puede inferir de su nombre, este método establecer el efecto de entrada que usara la notificación al aparecer.

En GeneXus
`RAMP_AddOns_Notify1.setAniEnter(&styleIN)`

donde, `&styleIN` es una variable basada en el dominio de estilos de Notify **RAMP_Notify_Animate**

### setAniExit

Similar al anterior, pero esta vez, es para establecer el efecto de salida.

En GeneXus
`RAMP_AddOns_Notify1.setAniExit(&styleOUT)`

donde, `&styleOUT` es una variable basada en el dominio de estilos de Notify **RAMP_Notify_Animate**

### setIcon

Permite establecer el icono que acompaña al titulo. Como el resto, usa iconos de AWESOME FONT 4.7. En este caso, se debe usar solo el icono sin los tag HTML, por ejemplo:

El icono según AWESOM FONT `<i class="fa fa-free-code-camp" aria-hidden="true"></i>` y se debe usar así `fa fa-free-code-camp`. 

En GeneXus

`RAMP_AddOns_Notify1.setIcon("fa fa-free-code-camp")`

### setTitle
Establece el titulo de la notificación.

En GeneXus
`RAMP_AddOns_Notify1.setTitle( "Notificación animada")`

### setMessage
Mensaje de la notificación.

En GeneXus
`RAMP_AddOns_Notify1.setMessage( "Esto es una notificación bootstrap")`

### setShadow
Muestra una sombra paralela

En GeneXus
`RAMP_AddOns_Notify1.setShadow( RAMP_Notify_Shadow.True)`

Donde, ** RAMP_Notify_Shadow** es un dominio en GeneXus. Tiene 2 valores posibles `True` y `False`

### setDelay
Retraso en milisegundos antes de que se cierre el aviso

En GeneXus
`RAMP_AddOns_Notify1.setDelay(2000)`

### setType
Tipo de aviso, 'notice', 'info', 'success', or 'error'.

En GeneXus
`RAMP_AddOns_Notify1.setType(&type)`

Donde, **&type**, es una variable GeneXus que esta basada en el dominio **type** la que tiene definidos todos los tipos de notificaciones antes mencionados.

### setWidth
Ancho del aviso.

En GeneXus
`RAMP_AddOns_Notify1.setWidth(500)`

### setAniSpeed
Velocidad a la que el aviso se anima al aparecer y cerrarse.

En GeneXus
`RAMP_AddOns_Notify1.setAniSpeed(RAMP_Notify_Animate_Speed.Slow)`

Donde, **RAMP_Notify_Animate_Speed** es un domino en GeneXus que tiene 3 opciones disponibles, `Slow`, `Normal` y `Fast`.

### setPosition
Posición donde aparece la notificación.

En GeneXus
`RAMP_AddOns_Notify1.setPosition(RAMP_Notify_Position.Top_Right)`

donde, **RAMP_Notify_Position** es un dominio y tiene todas las posiciones que permite, en este caso, `Bottom_Left`, `Bottom_Right`, `Top_Left` y `Top_Right`.

### showNotify
Este realizara el render del UC o dicho de otra forma, desplegara la notificación.

En GeneXus
`RAMP_AddOns_Notify1.showNotify()`