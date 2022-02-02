# Connection Factories

Se debe crear una "connection factory" por cada cola destino que utilice nuestra aplicación. Debemos crear las siguientes conexiones:

* jms/ForgotPasswordFactory

## Crear connection Factory

Para crear una connection factory, debemos realizar los siguientes pasos:

* Clic en el botón "New..." y luego especificar los siguientes valores:
    * JNDI Name: jms/ForgotPasswordFactory
    * Resource Type: javax.jms.ConnectionFactory
* Clic en el botón "Ok"

Repetir el procedimiento para las restantes conexiones.