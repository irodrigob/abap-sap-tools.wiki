# Introducción

En este paquete tenemos la funcionalidad asociada al transporte de ordenes. 

El paquete donde estarán todos los objetos es el ZSAP_TOOLS_TRANS_ORDER.

# BADIs

Dentro del paquete se han creado una BADI para poder ajustar los datos o realizar cualquier tarea adicional que sea necesaria. La BADI es la siguiente: ZSPT_TRANS_ORDER_ENHACEMENT y las definiciones creadas son:

* ZSPT_BADI_TRANSPORT_COPY --> Definición que se usará en los transporte de copias. Los métodos habilitados son los siguientes:
  * BEFORE_RELEASE_ORDER --> Método que se lanzará antes del proceso de liberación. Parámetros:
    * IV_ORDER --> Orden a liberar
    * IS_ORDER_DATA --> Datos de la orden
    * CS_RETURN --> Resultado del proceso
  * CHANGE_SYSTEM_USER --> Método que se lanza cuando se llama al servicio que devuelve los usuarios del sistema
    * CT_SYSTEM_USER --> Lista de usuarios que se mostrarán

