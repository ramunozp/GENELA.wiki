# GENELA UC v 1.2.1
User control para proyectos GeneXus 10 Evolution 3 y GeneXus 15.

<a href="https://ibb.co/NxpPD8h"><img src="https://i.ibb.co/wyCXG9H/Captura-de-pantalla-2018-12-09-a-la-s-16-47-44.png" alt="Captura-de-pantalla-2018-12-09-a-la-s-16-47-44" border="0"></a>

## Manual basico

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

### **1- NOTAS IMPORTANTES**
GENELA se compone de 7 UC, tal vez, por este motivo, cuando instalamos una nueva versión, abecés GeneXus no es capas de generarlos todos de una sola vez. Para ello se debe hacer re-build all (siempre) hasta que instale todos los UC.

¿Como comprobarlo?

 En la carpeta web, abrir una consola y escribir el comando:

`C:\KB\MIOS\PruebaNavBarEvo3\CSharpModel\web>dir RAMP*`


Tras la ejecución, debería entregar el listado de los 7 UC's mas la carpeta. por ejemplo:

	Mode                LastWriteTime         Length Name

	----                -------------         ------ ----

	d-----       02-12-2018     23:09                RAMP-Lite

	-a----       02-12-2018     23:09              0 RAMP_AddOns_Graphics.1.02.00.VER

	-a----       02-12-2018     23:09              0 RAMP_addOns_inputTextStyles.1.02.00.VER

	-a----       02-12-2018     23:09              0 RAMP_AddOns_Notify.1.02.00.VER

	-a----       02-12-2018     23:09              0 RAMP_AddOns_StatsPanels.1.02.00.VER

	-a----       02-12-2018     23:09              0 RAMP_GENELA_SideBar.1.02.00.VER

	-a----       02-12-2018     23:09              0 RAMP_GENELA_TopBar.1.02.00.VER`


Deben asegurarse que solo tienen una versión instalada, es decir, la completa o la lite (RAMP o RAMP-Lite).

**EmailRegister**

Este es un método disponible en todos los UC's que permite activarlo y desbloquear el uso. Aquí se debe ingresar un mail para que el control se desbloquee.

***

### **2- HISTORIA**

Este desarrollo fue realizado principalmente en GeneXus 10 Evolution 3.    
El UC, básicamente es un MasterPage desarrollado bajo algunas tecnologías que GeneXus no usaba o no completamente.   

**Nota**: no se testeado oficialmente en GX16.
  
La historia de esto nació con el afán de tomar diseños de "Template" de internet bajo Bootstrap. Estos template fueron _re-escritos_ bajo **Bootstrap v4** usando la nueva forma de diseñar, en este caso, se uso **FlexBox**.   
Sin embargo, las capacidades de este, junto con el diseño, están sujetos solo al template original, salvo pequeños cambios estéticos y/o funcionales que no implican un cambio en el comportamiento original.   

### **Objetivo**   
El objetivo principal de este UC es proveer un MasterPage, basados en Template de internet (ejemplo: http://bit.ly/2ojIU1O) para proyectos GeneXus.   

### **Adicionales**   
Se le agregaron varios controles adicionales (AddOns). Ellos están basados, también, en controles existentes en la web, no necesariamente implementan todas las capacidades de los controles originales 😔, ya sea por una incapacidad de convertirlo en UC para GeneXus o por decisión explicita del desarrollador. Lo último no implica que no se desarrolle en el futuro (salvo que no se pueda implementar) y sea entregado en una actualización o adicionar AddOns nuevos.   

### **Otros UC**   
Los invito a que pruebes el otro UC disponible en el marketplace de GeneXus.   
navBarPage:[ http://bit.ly/2p9Shn4]( http://bit.ly/2p9Shn4 )  

<a href="https://ibb.co/hZ2jTrz"><img src="https://i.ibb.co/rc5SXqr/Captura-de-pantalla-2018-12-09-a-la-s-19-16-56.png" alt="Captura-de-pantalla-2018-12-09-a-la-s-19-16-56" border="0"></a>

## **Condiciones de la versión lite y completa**

### **Lite**
Esta versión tiene todas las funcionalidades, y su limitación es solo que aparece la leyenda Lite con diferentes formas de destacado, en este caso, colores.

### **Completa**
* No tiene restricción de uso.   
* Actualizaciones gratis. Considera todo lo que hoy tiene el UC's, es decir:   
1. TopBat   
1. Side Bar   
1. SweetAlert   
1. Notify Panel   
1. StatPanel   
1. Graphics   
1. Input Style   
* No están consideradas las personalizaciones que el usuario pueda requerir a menos que sea algo que se pueda dejar en la versión completa.   
* Se requiere ingresar un KEY que podrás generar una vez cancelado. Si no se ingresa, podrían aparecer leyendas en el UC que indiquen que no se esta ejecutando con la key valida.   
* Una vez liberada una versión nueva, no se consideran errores de versiones anteriores, es decir, se trabaja siempre con la ultima versión publicada en el MarketPlace de GeneXus o por otra vía, en el caso de la versión ilimitada.   
* Bugs se deben informar en el MarketPlace de GeneXus y en este Mail con el asunto "Bugs UC GENELA" y en el cuerpo indicar claramente el UC afectado, describir el problema, deseable, adjuntando imágenes y se responderá lo antes posible.   
* De manera oficial, solo soporta GeneXus Evolution 3 y GeneXus 15.   
* El UC GENELA esta basado en controles y template existentes en la WEB, por lo tanto, su comportamiento esta sujeto a como funcionan los originales.   

## Tecnologias   
* Se reconstruyo completamente usando Bootstrap V4 con usando el modulo de FlexBox.   
* CSS's reconstruidos usando lenguaje de programación de hojas de estilo SASS.   
* HTML5   
* JQuery   
* y más ...   

***

### **3- INSTALACION**
Se debe seguir las indicaciones del siguiente video 
[Instalación del UC](http://bit.ly/2KGmgKV)

### OTROS VIDEOS

1. [Demo](http://bit.ly/2IAW83L)
1. [Update](http://bit.ly/2xJx2vb)
1. [InputBox - Mascaras](http://bit.ly/2RVLM2n)
1. [Colores](http://bit.ly/2SoRgDl)
1. [MarketPlace](http://bit.ly/2JSS2YC)