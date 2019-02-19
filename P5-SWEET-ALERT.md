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

# Sweet Alert
Este control presenta ventanas de mensajes emergentes (VME) de diferentes tipos, con efectos y diseños atractivos.

<a href="https://ibb.co/Sxzq6rt"><img src="https://i.ibb.co/j5S78Ry/Captura-de-pantalla-2018-12-20-a-la-s-23-38-42.png" alt="Captura-de-pantalla-2018-12-20-a-la-s-23-38-42" border="0"></a>

## Metodos
### EmailRegister
Aquí se debe ingresar un mail para que el control se desbloquee.

En GeneXus

`RAMP_AddOns_SweetAlert1.EmailRegister = "su@email"`

### msgSW
Genera el render de la VME. Este método requiere de los siguientes parámetros de entrada
* Title: Titulo del mensaje.
* Type: Tipo de VME. Este esta basado en un dominio llamado "RAMP_msgSW_Types" el cual tiene los siguientes valores, 'Success', 'Error', 'Warning', 'Info' y 'Question'.
* Text: Texto del VME.
* ButtonColor: Color del botón. Este acepta colores en formato html.
* buttonText: Texto del botón.

En GeneXus

`RAMP_AddOns_SweetAlert1.msgSW("Titulo", &RAMP_msgSW_Types, "Texto del mensaje, Texto del mensaje, Texto del mensaje, Texto del mensaje, Texto del mensaje, ", "red", "Confirmar todo")`

### mini_msgWS

Despliega un mini mensaje al estilo este control (SW) como mini alerta.

(solo en la version completa)

### wiz_msgWS

Despliega un pequeño wizzard al estilo SW.

(solo en la version completa)
