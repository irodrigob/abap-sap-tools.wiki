# Introducción

El ABAP SAP Tools se compone de pequeños paquetes que cada uno haciendo su funcionalidad. Ahora mismo hay dos paquetes:

* ZSAP_TOOLS --> Paquete principal y contendrá los servicios generales de los proceso.
* [ZSAP_TOOLS_TRANS_ORDER](https://github.com/irodrigob/abap-sap-tools/wiki/Transporte-de-ordenes) --> Paquete con la utilidad de transportes de copia


# Instalación

Para realizar la instalación hay que usar [ABAP Git](https://github.com/abapGit/abapGit), en la página oficial esta muy bien explicado como instalarlo y hacerlo funcionar. Como la aplicación se ha creado un versión Trial de ABAP que solo tiene el idioma ingles instalado, la instalación hay que hacerla en dicho idioma. Si entramos en otro idioma distinto al EN, ABAP Git nos advertirá que tenemos que entrar en dicho idioma y parará la instalación.

Una vez tengamos instalado tenemos que entrar en SAP, en idioma EN, y hacer los siguientes pasos.

##  Activar proyecto de Gateway

Cada paquete tiene su propio proyecto de gateway lo que implica que hay que activarlo. Se activa por si acaso el ABAPGit se deja algo por hacer. Para ello hay que ir a la transacción SEGW y abrir los proyectos ZSAP_TOOLS*, modificar el proyecto (con el botón derecho del ratón o el icono del lápiz de la barra de herramientas, y generar el proyecto (con el botón derecho en el nombre del proyecto y seleccionar la opción *Generate runtime*.

## Generar los alías del servicio de Gateway

Iremos a la transacción */IWFND/MAINT_SERVICE* y en el listado localizar los servicios ZSAP_TOOLS_* hacer un click sobre y en el recuadro inferior derecho, *System Aliases*, veremos que no hay nada, lo que haremos será añadir un alias pulsando el botón que pone *Add System Alias* y rellenaremos los siguientes campos:

* Service Doc. Identifier --> ZSAP_TOOLS_CORE_SRV_0001 / ZSAP_TOOLS_TRANS_ORDER_SRV_0001
* SAP System Alias --> LOCAL
* Default system --> Lo marcaremos

Una vez introducido los datos pulsaremos *Enter* y nos saldrá esto (ejemplo del servicio principal):

![Alias servicio](https://github.com/irodrigob/abap-sap-tools/blob/main/docs/alias_servicio_gw.png)

Los campos de la derecha se han autocompletado de manera automático. Grabaremos los datos, nos pedirá orden de Customizing, e iremos a la pantalla anterior.

Podemos probar que va todo bien con el botón *SAP Gateway Client* (en el recuadro inferior izquierdo que pone *ICF Nodes*). Este botón abrirá un nuevo modo donde introduciremos la siguiente url */sap/opu/odata/sap/ZSAP_TOOLS_CORE_SRV/$metadata* en el campo *Request URI* y ejecutaremos. En el panel de la derecha nos tiene que salir las entities definidas.

Para probar el metada del servicio de transporte de ordenes */sap/opu/odata/sap/ZSAP_TOOLS_TRANS_ORDER_SRV/$metadata*.

# Utilidades

## Saber la URL del servidor de SAP

Para la aplicación frontend hay que saber la URL del servidor para poder llamar a los servicios de las utilidades. Si no se sabe la URL se ha creado el programa ZSPT_R_GET_HOST que visualiza la URL de SAP tanto del protocolo HTTP como HTTPs. 

