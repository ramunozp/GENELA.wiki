# 4- GENELA
Esta version permite probar todas las opciones disponibles.
Todas las opciones disponibles para este UC se utilizan desde el Data Provider (DP).
La forma mas facil y dinamica de usar esto, es usar un Data Provider.

**nota**: para los iconos AWESOME, se deben copiar la definición que entregan ellos, a menos que se indique lo contrario. por ejemplo:
	
`
<i class="fab fa-accessible-icon"></i>
`

## PROFILE:
Seccion qe permite panejar la parte del perfil, la seccion superior del sedebar.

> **icon**: permite personalizar el icono junto al titulo. Este solo permite usar iconos de AWESOME FONT
(https://fontawesome.com/icons?d=gallery)
> **title**: Permite definir el titulo en el menú
> **pic**: define icono de usuario. esta imagen puede ser cargada desde genexus, por ejemplo, solo basta definir el link de la imagen cargada en el modelo, es decir:
	imagen.link()
> **name**: Nombre del usuario.
> **msg**: Mensaje de bienvenida.

## CATEGORY
Permite definir el contenido del menú.

> **CategoryItem**: Categoría para el menú. Esto puede repetirse "N" veces, según se necesite.
>
>> **id**: indice de la categoria.
>> **name**: nombre de la categoria.
>> **menu**: define la sección de los menus
>>
>>> **MenuItem**: corresponde a un item de menú
Esto puede repetirse "N" veces, según se necesite.
>>>> **id**: indice del menú
>>>> **name**: nombre del menú
>>>> **icon**: define el icono AWESOME FONT (https://fontawesome.com/icons?d=gallery) que acompaña el menu.
>>>>
>>>> **subMenu**: sección de las opciones de menú
>>>>
>>>>> **id**: indice del sub menu.
>>>>> **name**: nombre de la opción
>>>>> **url**: link de la opción. solo basta usar el método link de GeneXus, por ejemplo:
	
`ObjetoGX.link()`

## VERSION
texto que se puede usar para desplegar la version de la aplicación

## URLLOGOUT
link para deslogear de la app.

## THEMECOLORCUSTOM
Sección que permite personalizar los colores principales de GENELA.

> **color1**: color principal. este color define la sección del Profile, opciones de menú activa y version
>
> **color2**: Color que define el color del menu inactivo.
>
> **color3**: color de la barra vertical que marca el menu activo.

**nota**: Los colores soportados son en formato RGB y HEX.

### Estructura de ejemplo

    GENELA_sideBar_sdtContentData
	
    {
	
        Profile
		
        {
		
            icon = "" 
			
            title = "GENELA"
            
			pic = GENELA_user.Link()
			
            name = "Rodo!"
            
			msg = "Welcome..." 
        
		}
        
		Category
        
		{
            
			CategoryItem
            
			{
                
				id = 1
                
				name = "Category One" 
                
				Menu
                
				{
                    
					MenuItem
                    
					{
                        
						id = 1
                        
						name = "Demos" 
                        
						icon = "fa fa-home"
                        
						subMenu
                        
						{
                            
							subMenuItem
                            
							{
                                
								id = 1
                                
								name = "Notify" 
                                
								url = ADDONS_Notify.Link() 
                            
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
            
			color1 = "#660009" 
            
			color2 = "#592727"
            
			color3 = "#FFE900" 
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