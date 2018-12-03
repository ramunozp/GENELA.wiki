# 5- TOPBAR
Esta barra permite visualizar en qué opción de menú se esta, mostrando el título del objeto cargado. 
Ademas, tiene un icono para ocultar el menú (SideBar) y otro icono para un menú desplegable 
personalizable, al lado derecho. 

## TITLEINFO
Sección que define los adornos de la sección que informa el objeto cargado. por ejemplo:
<< titulo objeto genexus >>, donde "<<" y ">>" serian los adornos.

## PANEL
Permite definir la sección inicial del menú.

> buttonIco: icono del menú en la barra.
> imgProfile: define icono de usuario. puede ser la misma imagen cargada en el perfil.
> nameProfile: define el nombre
> profile: text ode adorno.

## OPTIONS
define las opciones de menú

> OptionsItem
propiedades de un menú. Esto puede repetirse "N" veces, según se necesite.
>
>> ico: icono AWESOME FONT del menú.
>>
>> name: Nombre del menú
>>
>> url: link del menú. para usarlo, solo basta usar el método link de GeneXus, por ejemplo:
	
`ObjetoGX.link()`

## LOGOUT
sección que define el botón de desconexión en este menu. No esta disponible en la version lite.

> ico: icono AWESOME FONT del menú.
>
> name: titulo del menú.
>
> url: link del menú. mismo tratamiento de los anteriores.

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
