
![model 02](https://github.com/m4nu117/Ing-Software2-Grupo-8/assets/151095668/bda468f6-78e3-4581-af61-d6d02317176d)


| Concepto      | Descripción                                    | Observaciones                                    |
| ------------- | ---------------------------------------------- | ------------------------------------------------ |
| Inmueble      | Propiedad o predio que se alquilará           | N/A                                              |
| Propietario   | Persona en posesión del predio                | Crea la publicación                              |
| Administrador | Persona que administra los inmuebles publicados|                                                  |
| Avaluo        | Valor actual de la propiedad                   | Determinado por las administraciones o gobiernos|
| Precio alquiler | Valor cobrado por cada noche                 |                                                  |


Modelo Conceptual 2

![Modelo-Conceptual](https://github.com/m4nu117/Ing-Software2-Grupo-8/assets/117242039/6f7c02c5-b688-473a-8a23-501166476149)

| Concepto       | Descripción                                               | Observaciones                                                                      |
|----------------|-----------------------------------------------------------|------------------------------------------------------------------------------------|
| Propiedad      | Representa una propiedad que se puede alquilar.          | Contiene información sobre la propiedad, como ciudad, barrio, tipo, etc.          |
| Dueño          | Representa al dueño de una propiedad.                     | Almacena información de los dueños de las propiedades, como nombre y correo.      |
| Reserva        | Representa una reserva de una propiedad por parte de un cliente. | Contiene detalles de la reserva, como fechas, número de huéspedes, etc.          |
| Cliente        | Representa un cliente que reserva una propiedad.          | Almacena información de los clientes, incluyendo sus reservas.                    |
| Foto           | Representa una fotografía de una propiedad.              | Guarda las imágenes de las propiedades, junto con su descripción.                 |
| Pago           | Representa un pago realizado por un cliente por el alquiler de una propiedad. | Contiene detalles de los pagos, como el monto y la fecha.                       |
| Administrador  | Representa un administrador del sistema.                 | Puede tener funcionalidades para administrar el sistema, como gestionar usuarios.  |
| Bono           | Representa un bono que se puede otorgar a un cliente.    | Contiene detalles de los bonos, como el monto y el cliente al que pertenecen.     |
| ServicioPago   | Representa un servicio de pago para acreditar los pagos de los clientes. | Puede contener métodos para procesar pagos, como realizarPagosPSE.              |
| BaseDeDatos    | Representa una base de datos para almacenar y recuperar la información del sistema. | Puede proporcionar métodos para interactuar con la base de datos.              |
