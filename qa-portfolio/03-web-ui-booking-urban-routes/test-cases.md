# Urban Routes booking: test cases

## Book button logic

| ID del caso de prueba | Nombre del caso de prueba | Precondiciones | Número de pasos | Descripción de los pasos | Resultado esperado | Versión | Estado | Enlace al informe de errores |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| p-1 | Comprobación de la lógica del botón de reserva al rellenar todos los campos obligatorios del formulario de reserva. | 1. Abrir la aplicación Urban.Routes<br>2. Ingresar "1917 Bay St" en el campo Desde<br>3. Ingresar "615 S Broadway" en el campo Hasta<br>4. Elegir el modo Personal<br>5. Elegir Automóvil compartido como el tipo de transporte<br>6. Hacer clic en el botón Reservar | 1 | Agregar licencia de conducir | Texto en el botón "Reservar"<br>El recorrido será de ... kilómetros y se hará en ... minutos<br><br>Al hacer clic en el botón, se abre la ventana "Automóvil reservado" | Firefox<br>1920x1080 | APROBADO |  |
|  |  |  | 2 | Agregar tarjeta bancaria |  |  |  |  |
|  |  |  | 3 | Hacer clic en el botón de reserva |  |  |  |  |
| p-2 | Comprobación de la lógica del botón "Reservar" al rellenar todos los campos obligatorios a excepción del campo "Licencia de conducir" | 1. Abrir la aplicación Urban.Routes<br>2. Ingresar "1917 Bay St" en el campo Desde<br>3. Ingresar "615 S Broadway" en el campo Hasta<br>4. Elegir el modo Personal<br>5. Elegir Automóvil compartido como el tipo de transporte<br>6. Hacer clic en el botón Reservar | 1 | Agregar tarjeta bancaria | Texto en el botón "Reservar": Agregar licencia de conducir y reservar <br>El recorrido será de ... kilómetros y se hará en ... minutos<br>Al hacer clic en el botón, se abre la ventana "Agregar licencia de conducir" | Firefox<br>1920x1080 | NO APROBADO | S3UR-16 |
|  |  |  | 2 | Hacer clic en el botón de reserva |  |  |  |  |
| p-3 | Comprobación de la lógica del botón "Reservar" al rellenar todos los campos obligatorios a excepción del campo "Método de Pago" | 1. Abrir la aplicación Urban.Routes<br>2. Ingresar "1917 Bay St" en el campo Desde<br>3. Ingresar "615 S Broadway" en el campo Hasta<br>4. Elegir el modo Personal<br>5. Elegir Automóvil compartido como el tipo de transporte<br>6. Hacer clic en el botón Reservar | 1 | Agregar licencia de conducir | Texto en el botón "Reservar": Agregar método de pago y reservar <br>El recorrido será de ... kilómetros y se hará en ... minutos<br>Al hacer clic en el botón, se abre la ventana "Tarjeta agregada" | Firefox<br>1920x1080 | NO APROBADO | S3UR-17 |
|  |  |  | 2 | Hacer clic en el botón de reserva |  |  |  |  |
| p-4 | Comprobación de la lógica del botón "Reservar" al rellenar todos los campos obligatorios y se borran las direcciones. | 1. Abrir la aplicación Urban.Routes<br>2. Ingresar "1917 Bay St" en el campo Desde<br>3. Ingresar "615 S Broadway" en el campo Hasta<br>4. Elegir el modo Personal<br>5. Elegir Automóvil compartido como el tipo de transporte<br>6. Hacer clic en el botón Reservar | 1 | Agregar licencia de conducir | Texto en el botón "Reservar": "Agregar direcciones y reservar"<br>No se puede hacer clic en el botón | Firefox<br>1920x1080 | NO APROBADO | S3UR-18 |
|  |  |  | 2 | Agregar tarjeta bancaria |  |  |  |  |
|  |  |  | 3 | Eliminar las direcciones |  |  |  |  |
|  |  |  | 4 | Hacer clic en el botón de reserva |  |  |  |  |
| p-5 | Comprobación de la lógica del botón "Reservar" si no se ha completado ninguno de los campos obligatorios, y se han borrado las direcciones. | 1. Abrir la aplicación Urban.Routes<br>2. Ingresar "1917 Bay St" en el campo Desde<br>3. Ingresar "615 S Broadway" en el campo Hasta<br>4. Elegir el modo Personal<br>5. Elegir Automóvil compartido como el tipo de transporte<br>6. Hacer clic en el botón Reservar | 1 | Borrar las direcciones | Texto en el botón "Reservar": Agregar licencia de conducir y reservar <br><br>Al hacer clic en el botón, se abre la ventana "Agregar licencia de conducir" | Firefox<br>1920x1080 | NO APROBADO | S3UR-18 |
|  |  |  | 2 | Hacer clic en el botón reserva |  |  |  |  |
|  | Comprobación de la lógica del botón "Reservar" al rellenar todos los campos obligatorios a excepción del campo "Licencia de conducir" |  |  |  |  |  |  |  |

## Booking flow

| ID del caso de prueba | Nombre del caso de prueba | Precondiciones | Número de pasos | Descripción de los pasos | Resultado esperado | Versión | Estado | Enlace al informe de errores |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P-1 | Aparición de la ventana emergente al reservar correctamente | 1. Abrir aplicación Urban Routes<br>2. Ingresar "1917 Bay St" en el campo Desde<br>3. Ingresar "615 S Broadway" en el campo Hasta<br>4. Elegir el modo Personal<br>5. Elegir Automóvil compartido como el tipo de transporte<br>6. Hacer clic en el botón "Reservar". | 1 | Agregar licencia de conducir | En el centro de la pantalla aparecerá una ventana con el título "Automóvil reservado". | Firefox<br>1920x1080 | APROBADO |  |
|  |  |  | 2 | Agregar tarjeta bancaria |  |  |  |  |
|  |  |  | 3 | Hacer clic en el botón de reserva |  |  |  |  |
| p-2 | Visualización de la marca del vehículo | 1. La ventana "Automovil reservado" está visible. | 1 | Observar la ventana emergente | Se muestra la marca del vehículo. | Firefox 1929 x 1080 | NO APROBADO | S3UR-3 |
| P-3 | Visualización de la placa del vehículo | 1. La ventana "Automovil reservado" está visible. | 1 | Observar la ventana emergente | Se muestra la placa del vehículo | Firefox 1929 x 1080 | NO APROBADO | S3UR-4 |
| P-4 | Visualización del ícono del vehículo | 1. La ventana "Automovil reservado" está visible. | 1 | Observar la ventana emergente | Se muestra el ícono del vehículo | Firefox 1929 x 1080 | APROBADO |  |
| P-5 | Visualización de la dirección del vehículo | 1. La ventana "Automovil reservado" está visible. | 1 | Observar la ventana emergente | Se muestra la dirección del automóvil | Firefox 1929 x 1080 | APROBADO |  |
| P-6 | Visualización del precio del viaje | 1. La ventana "Automovil reservado" está visible. | 1 | Observar la ventana emergente | Se muestra el precio del viaje | Firefox 1929 x 1080 | APROBADO |  |
| P-7 | Visualización del precio del temporizador | 1. La ventana "Automovil reservado" está visible. | 1 | Observar la ventana emergente | Se muestra el temporizador con el tiempo de espera gratuito | Firefox 1929 x 1080 | APROBADO |  |
| P-8 | Comprobación de la lógica del precio cuando los campos "Desde" y "Hasta" están completados | 1. Abrir aplicación Urban Routes<br>2. Ingresar "1917 Bay St" en el campo Desde<br>3. Ingresar "615 S Broadway" en el campo Hasta<br>4. Elegir el modo Personal<br>5. Elegir Automóvil compartido como el tipo de transporte<br>6. Hacer clic en el botón "Reservar". | 1 | Agregar licencia de conducir | Aparece el precio exacto del trayecto | Firefox 1929 x 1080 | APROBADO |  |
|  |  |  | 2 | Agregar tarjeta bancaria |  |  |  |  |
|  |  |  | 3 | Hacer clic en el botón de reserva |  |  |  |  |
| P-8 | Comprobación de la lógica del precio cuando los campos "Desde" y "Hasta" se borran. | 1. Abrir aplicación Urban Routes<br>2. Ingresar "1917 Bay St" en el campo Desde<br>3. Ingresar "615 S Broadway" en el campo Hasta<br>4. Elegir el modo Personal<br>5. Elegir Automóvil compartido como el tipo de transporte<br>6. Hacer clic en el botón "Reservar". | 1 | Agregar licencia de conducir | Aparece el precio por minuto del trayecto | Firefox 1929 x 1080 | NO APROBADO | S3UR-19 |
|  |  |  | 2 | Agregar tarjeta bancaria |  |  |  |  |
|  |  |  | 3 | Hacer clic en el botón de reserva |  |  |  |  |
|  |  |  | 4 | Borrar los datos de navegación |  |  |  |  |
| p-3 | Comprobación de la lógica del temporizador cuando el usuario hace clic en el campo "Reservar" | 1. Abrir aplicación Urban Routes<br>2. Ingresar "1917 Bay St" en el campo Desde<br>3. Ingresar "615 S Broadway" en el campo Hasta<br>4. Elegir el modo Personal<br>5. Elegir Automóvil compartido como el tipo de transporte<br>6. Hacer clic en el botón "Reservar". | 1 | Agregar licencia de conducir | El temporizador comienza a contar el tiempo de espera gratuito desde el momento en que el usuario hace clic en el campo "Reservar". | Firefox 1929 x 1080 | APROBADO |  |
|  |  |  | 2 | Agregar tarjeta bancaria |  |  |  |  |
|  |  |  | 3 | Hacer clic en el botón de reserva |  |  |  |  |
| p-4 | Comprobación de la función de cancelar el viaje mientras el temporizador está activado | 1. La ventana "Automovil reservado" con el temporizador de espera gratuito está visible. | 1 | Hacer clic en cancelar | Se cancela el viaje de forma gratuita | Firefox 1929 x 1080 | NO APROBADO | S3UR-5 |
| p-5 | Comprobación de la lógica del temporizador cuando se agota el tiempo. | 1. La ventana "Automovil reservado" con el temporizador de espera gratuito está visible. | 1 | Dejar finalizar el temporizador de espera gratuito | En cuanto el tiempo de espera gratuito se agote, el temporizador comenzará a contar el tiempo de uso compartido del vehículo. | Firefox 1929 x 1080 | NO APROBADO | S3UR-22 |
