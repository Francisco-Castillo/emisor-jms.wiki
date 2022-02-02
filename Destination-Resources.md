# Destination Resources

En esta seccion debemos crear las colas de destino que recibiran los mensajes. Para crear una debemos realizar los siguientes pasos:

* Clic en el botón "New...", y espeficar los siguientes valores:
    * JNDI Name: jms/ForgotPassword
    * Resource Type: javax.jms.Queue
* Clic en el botón "Ok"

Repetir este procedimiento para cada cola de destino que hayamos definido en connection factory.