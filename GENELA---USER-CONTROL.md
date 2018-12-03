# GENELA UC v 1.2.0 
User control para proyectos GeneXus 10 Evolution 3 y GeneXus 15.

## Manual basico

### indice
1. Notas importantes
1. Historia
1. Activación
1. GENELA UC
1. TopBar
1. Notify
1. Sweet Alert
1. Graphics
1. 6
1. 7

***

### **1- NOTAS IMPORTANTES**
GENELA se compone de 7 UC, tal vez, por este motivo, cuando instalamos una nueva version, aveces genecus no es capas de generarlos todos de una sola vez. Para ello se debe hacer re-build all (siempre) hasta que instale todos los UC.

Como comprobarlo?

 En la carpeta web, abrir una consola y escribir el comando:

`dir RAMP*`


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
* El UC GENELA esta basado en controles y template existentes en la WEB, por lo tanto su comportamiento esta sujeto a como funcionan los originales.   

## Tecnologias   
* Se reconstruyo completamente usando Bootstrap V4 con usando el modulo de FlexBox.   
* CSS's reconstruidos usando lenguaje de programación de hojas de estilo SASS.   
* HTML5   
* JQuery   
* y más ...   

## **3- Activación**

1- GENELA
Esta version permite probar todas las opciones disponibles.
Todas las opciones disponibles para este UC se utilizan desde el Data Provider (DP).
La forma mas facil y dinamica de usar esto, es usar un Data Provider.

--nota: para los iconos AWESOME, se deben copiar la definición que entregan ellos, a menos que se indique lo contrario. por ejemplo:
	<i class="fab fa-accessible-icon"></i>

-----ESTRUCTURA-------
PROFILE:
Seccion que permite panejar la parte del perfil, la seccion superior del sedebar.

> icon: permite personalizar el icono junto al titulo. Este solo permite usar iconos de AWESOME FONT
(https://fontawesome.com/icons?d=gallery)
> title: Permite definir el titulo en el menú
> pic: define icono de usuario. esta imagen puede ser cargada desde genexus, por ejemplo, solo basta definir el link de la imagen cargada en el modelo, es decir:
	imagen.link()
> name: Nombre del usuario.
> msg: Mensaje de bienvenida.

CATEGORY
Permite definir e lcontenid del menú.

> CategoryItem: Categoria para el menú. Esto puede repetirce "N" veces, segun se necesite.

>> id: indice de la categoria.
>> name: nombe de la categoria.
>> menu: define la sección de los menus

>>> MenuItem: corresponde a un item de menú
Esto puede repetirce "N" veces, segun se necesite.

>>>> id: indice del menú
>>>> name: nombre del menú
>>>> icon: define el icono AWESOME FONT (https://fontawesome.com/icons?d=gallery) que acompaña el menu.

>>>> subMenu: seccion de las opciones de menú

>>>>> id: indice del sub menu.
>>>>> name: nombre de la opción
>>>>> url: link de la opción. solo basta usar el metodo link de genexus, por ejemplo:
	ObjetoGX.link()

VERSION
texto que se puede usar para desplegar la version de la aplicación

URLLOGOUT
link para deslogearce de la app.

THEMECOLORCUSTOM
seccion que permite personalizar los colores principales de GENELA.

> color1: color principal. este color define la seccion del Profile, opciones de menú activa y version
> color2: Color que define el color del menu inactivo.
> color3: color de la barra vertical que marca el menu activo.

--nota: Los colores soportados son en formato RGB y HEX.

Estructura de ejemplo
----------------------

GENELA_sideBar_sdtContentData
{
	Profile
	{
		icon = "" /*icon value*/
		title = "GENELA" /*title value*/
		pic = GENELA_user.Link() /*pic value*/
		name = "Rodo!"/*name value*/
		msg = "Welcome..." /*msg value*/
	}
	Category
	{
		CategoryItem
		{
			id = 1
			name = "Category One" /*name value*/
			Menu
			{
				MenuItem
				{
					id = 1
					name = "Demos" /*name value*/
					icon = "fa fa-home"
					subMenu
					{
						subMenuItem
						{
							id = 1
							name = "Notify" /*name value*/
							url = ADDONS_Notify.Link() /*url value*/
						}
					}
				}

			}
		}
	}
	version = 'version: x.x.x'
	urlLogout = GENELA_Logout.Link()
	themeColorCustom
	{
		color1 = "#660009" /*color1 base value*/
		color2 = "#592727" /*color2 menu value*/
		color3 = "#FFE900" /*color3 activate value*/
	}
}






2- TOPBAR
Esta barra permite visualizar en que opcion de menu se esta, mostrando el titulo del objeto cargado. 
Ademas, tiene un icono para ocultar el menu (SideBar) y otro icono para un menú desplegable 
personalizable, al lado derecho. 
La forma mas facil y dinamica de usar esto, es usar un Data Provider.

TITLEINFO
Sección que define los adornos de la seccion que informa el objeto cargado. por ejemplo:
<< titulo objeto genexus >>, donde "<<" y ">>" serian los adornos.

PANEL
Permite definir la seccion inicial del menú.

> buttonIco: icono del menú en la barra.
> imgProfile: define icono de usuario. puede ser la misma imagen cargada en el perfil.
> nameProfile: define el nombre
> profile: text ode adorno.

OPTIONS
define las opciones de menú

> OptionsItem
propiedades de un menú. Esto puede repetirce "N" veces, segun se necesite.

>> ico: icono AWESOME FONT del menú.
>> name: Nombre del menú
>> url: link del menú. para usarlo, solo basta usar el metodo link de genexus, por ejemplo:
	ObjetoGX.link()

LOGOUT
seccion que define el boton de desconección en este menu. No esta disponible en la version lite.

> ico: icono AWESOME FONT del menú.
> name: titulo del menú.
> url: link del menú. mismo tratamiento de los anteriores.

Estructura de ejemplo
----------------------
GENELA_topBar_sdtContentData
{
	TitleInfo
	{
		leftSep = '<i class="fa fa-angle-double-left" aria-hidden="true"></i>' /*left Sep value*/
		rightSep = '<i class="fa fa-angle-double-right" aria-hidden="true"></i>' /*right Sep value*/
	}
	Panel
	{
		buttonIco = '<i class="fa fa-wrench" aria-hidden="true"></i>' /*button Ico value*/
		imgProfile = GENELA_user.Link() /*img Profile value*/
		nameProfile = 'Rodo!' /*name Profile value*/
		profile = 'Developer | Designer | Full Stack' /*profile value*/
	}
	Options
	{
		OptionsItem
		{
			ico = '<i class="fa fa-user" aria-hidden="true"></i>' /*ico value*/
			name = 'Perfil' /*name value*/
			url = GENELA_Profile.Link() /*url value*/
		}

	}
	Logout
	{
		ico = '<i class="fa fa-sign-out" aria-hidden="true"></i>' /*ico value*/
		name = 'Logout' /*name value*/
		url = GENELA_Logout.Link() /*url value*/
	}
}