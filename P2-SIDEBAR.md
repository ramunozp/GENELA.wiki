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

# 4- SIDEBAR
Esta version permite probar todas las opciones disponibles.
Todas las opciones disponibles para este UC se utilizan desde el Data Provider (DP).
La forma más fácil y dinámica de usar esto, es usar un Data Provider.

<a href="https://ibb.co/RyqpcS8"><img src="https://i.ibb.co/8cHD9Bk/Captura-de-pantalla-2018-12-09-a-la-s-16-51-36.png" alt="Captura-de-pantalla-2018-12-09-a-la-s-16-51-36" border="0"></a>

**nota**: para los iconos AWESOME FONT 4.7.0 (https://fontawesome.com/v4.7.0/icons/), se deben copiar la definición que entregan ellos, a menos que se indique lo contrario. por ejemplo:
	
`<i class="fa fa-sign-language" aria-hidden="true"></I>`

<a href="https://ibb.co/Bty8Tby"><img src="https://i.ibb.co/zrXKPpX/Captura-de-pantalla-2018-12-09-a-la-s-19-19-00.png" alt="Captura-de-pantalla-2018-12-09-a-la-s-19-19-00" border="0"></a>

## PROFILE:
Seccion qe permite panejar la parte del perfil, la sección superior del sedebar.

<a href="https://ibb.co/qN7b86t"><img src="https://i.ibb.co/m9bQKpL/Captura-de-pantalla-2018-12-09-a-la-s-19-20-35.png" alt="Captura-de-pantalla-2018-12-09-a-la-s-19-20-35" border="0"></a>

> **icon**: permite personalizar el icono junto al titulo. Este solo permite usar iconos de AWESOME FONT
(https://fontawesome.com/icons?d=gallery)
>
> **title**: Permite definir el titulo en el menú
>
> **pic**: define icono de usuario. esta imagen puede ser cargada desde GeneXus, por ejemplo, solo basta definir el link de la imagen cargada en el modelo, es decir:
>
>	`imagen.link()`
>
> **name**: Nombre del usuario.
>
> **msg**: Mensaje de bienvenida.

## CATEGORY
Permite definir el contenido del menú.

> **CategoryItem**: Categoría para el menú. Esto puede repetirse "N" veces, según sé necesite.
> 
>> _id_: indice de la categoria.
>> _name_: nombre de la categoria.
>> _menu_: define la sección de los menus
>>
>>> **MenuItem**: corresponde a un item de menú
Esto puede repetirse "N" veces, según se necesite.
>>>> _id_: indice del menú
>>>> _name_: nombre del menú
>>>> _icon_: define el icono AWESOME FONT (https://fontawesome.com/icons?d=gallery) que acompaña el menu.
>>>>
>>>> **subMenu**: sección de las opciones de menú
>>>>
>>>>> _id_: indice del sub menu.
>>>>> _name_: nombre de la opción
>>>>> _url_: link de la opción. solo basta usar el método link de GeneXus, por ejemplo:
>>>>>	
>>>>>`ObjetoGX.link()`
>>>>.
>>>>
>>>.
>>>
>>.
>>
>.
>

## VERSION
texto que se puede usar para desplegar la versión de la aplicación que se esta desarrollando.

## URLLOGOUT
link para deslogear de la app, es decir, asignar el método `link()` del objeto a cargar.

## THEMECOLORCUSTOM
Sección que permite personalizar los colores principales de GENELA.

> _color1_: color principal. este color define la sección del Profile, opciones de menú activa y version
>
> _color2_: Color que define el color del menu inactivo.
>
> _color3_: color de la barra vertical que marca el menu activo.

**nota**: Los colores soportados son en formato RGB y HEX.

### Estructura de ejemplo un DP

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
            
            color1 = "" 
            
            color2 = ""
            
            color3 = "" 
        }
        
    }

##  Métodos disponibles

Este UC tiene un método importante, el cual permitirá activar este UC.

### EmailRegister

Aquí se debe ingresar un mail para que el control se desbloquee.