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

# 5- TOPBAR
Esta barra permite visualizar en qué opción de menú se esta, mostrando el título del objeto cargado. 
Ademas, tiene un icono para ocultar el menú (SideBar) y otro icono para un menú desplegable 
personalizable, al lado derecho. 

<a href="https://ibb.co/474Jtv0"><img src="https://i.ibb.co/HVGX4w9/Captura-de-pantalla-2018-12-09-a-la-s-20-04-59.png" alt="Captura-de-pantalla-2018-12-09-a-la-s-20-04-59" border="0"></a>

## ESTRUCTURA
La siguiente estructura se define para manejar los componentes del control.

<a href="https://ibb.co/FnzTY4n"><img src="https://i.ibb.co/g6JKWZ6/Captura-de-pantalla-2018-12-09-a-la-s-20-08-31.png" alt="Captura-de-pantalla-2018-12-09-a-la-s-20-08-31" border="0"></a>

## TITLEINFO
Sección que define los adornos de la sección que informa el objeto cargado. por ejemplo:
`<< titulo objeto genexus >>`, donde "<<" y ">>" serian los adornos.

## PANEL
Permite definir la sección inicial del menú.

> _buttonIco_: icono del menú en la barra en el TopBar.
> _imgProfile_: define icono de usuario. puede ser la misma imagen cargada en el perfil.
> _nameProfile_: define el nombre. 
> _profile_: text ode adorno.

## OPTIONS
Define las opciones de menú.

> **OptionsItem**: Propiedades de un menú. Esto puede repetirse "N" veces, según se necesite.
>
>> _ico_: icono AWESOME FONT del menú.
>>
>> _name_: Nombre del menú
>>
>> _url_: link del menú. para usarlo, solo basta usar el método link de GeneXus, por ejemplo:
>>	
>>`ObjectGX.link()`

## LOGOUT
Sección que define el botón de desconexión en este menu. 

**Nota**: No esta disponible el render en la version lite.

> _ico_: icono AWESOME FONT del menú.
>
> _name_: titulo del menú.
>
> _url_: link del menú. mismo tratamiento de los anteriores.

### Estructura de ejemplo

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

##  Métodos disponibles

Este UC tiene un método importante, el cual permitirá activar este UC.

### EmailRegister

Aquí se debe ingresar un mail para que el control se desbloquee.