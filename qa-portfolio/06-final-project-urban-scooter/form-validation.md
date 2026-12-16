# Urban Scooter: form validation

## Field validation

| Campo | Nombre de la clase | Límites | Datos de prueba dentro de la clase (contenido del campo) | Datos de prueba en los límites (contenido del campo) | Explicación | Estado | Enlace al informe de errores |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FORMULARIO PARA QUIÉN ES EL SCOOTER |  |  |  |  |  |  |  |
| Nombre | Acepta letras latinas |  | Mariana |  |  | Aprobado |  |
|  | Acepta guiones |  | Mari-ana |  |  | Aprobado |  |
|  | Acepta espacios |  | Ana María |  |  | Aprobado |  |
|  | De 2 a 15 carácteres | 2,15 | 6-Oliver | 2-Ol, 3-Oli, 15-Marianasofialuz, 14-Marianasofialu | 1-O ya se prueba en clase "No acepta 1 carácter", 16-Marianasofialuna ya se prueba en "No acepta 16 o más carácteres" | Aprobado |  |
|  | No acepta entrada vacía |  | string vacío | 0-"" |  | Aprobado |  |
|  | No acepta texto con caracteres de otros idiomas |  | 加布里埃爾F加布爾 |  |  | Aprobado |  |
|  | No acepta números |  | Luna123 |  |  | Aprobado |  |
|  | No acepta carácteres especiales |  | Mari@, $%/& |  |  | Aprobado |  |
|  | No acepta 1 carácter | 1,0 | 1-L |  | 0- se prueba en clase "No acepta entrada vacía", 2- se prueba en clase "De 2 a 15 carácteres" | Aprobado |  |
|  | No acepta 16 o más carácteres | 16 | 18-Mariana sofia luna | 16-Marianasofialuna | 15- ya se prueba en "De 2 a 15 carácteres" | Aprobado |  |
| Apellido | Acepta letras latinas |  | Perez |  |  | Aprobado |  |
|  | Acepta guiones |  | Perez-Verdel |  |  | Aprobado |  |
|  | Acepta espacios |  | De La Villa |  |  | Aprobado |  |
|  | De 2 a 15 carácteres | 2,15 | 5-Perez | 2-Lu, 3- Per, 15-Perezperezperez, 1-L,14-Perezperezpere | 16-Perez perezperez ya se prueba en "No acepta 16 o más carácteres", 5-Perez ya se prueba en "Acepta letras latinas" | Aprobado |  |
|  | No acepta entrada vacía | 0 | 0-"" |  |  | Aprobado |  |
|  | No acepta texto con caracteres de otros idiomas |  | Смирнов |  |  | Aprobado |  |
|  | No acepta números |  | Perez123 |  |  | Aprobado |  |
|  | No acepta carácteres especiales |  | G@arc/a |  |  | Aprobado |  |
|  | No acepta 1 caracter. | 1,0 | 1-P |  |  | Aprobado |  |
|  | No acepta 16 o más carácteres | 16 | 22-Perez Rodriguez Suarez | 16-Perez Perezperez |  | No aprobado | FPB-2 |
| Dirección | Acepta letras latinas |  | Carreras |  |  | Aprobado |  |
|  | Acepta números |  | 15635 |  |  | Aprobado |  |
|  | Acepta espacios |  | Carrera calle |  |  | Aprobado |  |
|  | Acepta guiones |  | Calle-115 |  |  | Aprobado |  |
|  | Acepta puntos |  | Paza.A |  |  | Aprobado |  |
|  | Acepta comas |  | Camino,32 |  |  | Aprobado |  |
|  | De 5 a 50 carácteres | 5,50 | 8-Carreras | 5-Calle, 6-Avenid, 49-CalleCalleCalleCalleCalleCalleCalleCalleCalleCall, | 4-Call ya se prueba en "no acepta 4 o menos caracateres. 51-CalleCalleCalleCalleCalleCalleCalleCalleCalleCalleX ya se prueba en "No acepta 51 o más carácteres", 8-Carreras ya se prueba en "Acepta letras latinas" | Aprobado |  |
|  |  |  |  | 50- CalleCalleCalleCalleCalleCalleCalleCalleCalleCalle |  | No aprobado | FPB-3 |
|  | Acepta espacio antes de la dirección |  | " Carreras" |  |  | Aprobado |  |
|  | Acepta espacio después de la dirección |  | "Carreras " |  |  | Aprobado |  |
|  | No acepta carácteres especiales |  | Carrer@ |  |  | Aprobado |  |
|  | No acepta texto con caracteres de otros idiomas |  | 北京市朝阳区建国门路 |  |  | Aprobado |  |
|  | No acepta 4 o menos carácteres | 4,1 | 4- call | 2, ST |  | Aprobado |  |
|  | No acepta 51 o más carácteres | 51 | 51-CalleCalleCalleCalleCalleCalleCalleCalleCalleCalleX | 53-CalleCalleCalleCalleCalleCalleCalleCalleCalleCalleXYZ |  | Aprobado |  |
|  | No acepta entrada vacía | 0 | string vacío |  |  | No aprobado | FPB-4 |
| Estación de metro | Acepta estación de metro real de L.A |  | Downtown Santa Monica |  |  | Aprobado |  |
|  | No acepta estación de metro inventada de LA |  | Downtown Santa Bogota |  |  | Aprobado |  |
|  | El campo de texto sugiere alternativas de estaciones de metro a medida que se completa el campo |  | Downtown |  | A medida que se escribe, el campo va mostrando coincidencias. | Aprobado |  |
|  | No acepta entrada vacía | 0 | string vacío |  |  | Aprobado |  |
| Teléfono | Acepta números |  | "12345678911" |  |  | Aprobado |  |
|  | Acepta el símbolo + |  | "+573216547891" |  |  | Aprobado |  |
|  | De 10 a 12 caracteres | 10,12 | 11-97846512356 | 10- 1234567891, | 13- 1234567891234 ya se prueba en "No acepta 13 o más carácteres", 9- 123456789, ya se prueba en "No acepta 9 o menos carácteres" | No aprobado | FPB-5 |
|  |  |  |  | 11- 12345678912, |  | Aprobado |  |
|  |  |  |  | 12- 123456789123 |  | Aprobado |  |
|  | No acepta entrada vacía | 0 | " " |  |  | Aprobado |  |
|  | No acepta letras latinas |  | unodostrescuatro |  |  | Aprobado |  |
|  | No acepta texto con caracteres de otros idiomas |  | ٠١٢٣٤٥٦٧٨٩١ |  |  | Aprobado |  |
|  | No acepta carácteres especiales |  | 123@#456 |  |  | Aprobado |  |
|  | No acepta punto |  | 310.123.123 |  |  | Aprobado |  |
|  | No acepta 9 o menos carácteres | 0,9 | 9-123456789 | 8-12345678 | 10- 1234567891 ya se prueba en "De 10 a 12 caracteres" | Aprobado |  |
|  | No acepta 13 o más carácteres | 13 | 13- 1234567891234 | 16-9876543215879615 |  | No aprobado | FPB-6 |
| ALQUILER |  |  |  |  |  |  |  |
| Fecha de entrega | Acepta fechas a partir del día siguiente |  | 19/11/2026 |  | Fecha actual al momento de hacer la prueba: (18/11/2026) | Aprobado |  |
|  | Solo acepta una fecha a la vez |  |  |  |  | Aprobado |  |
|  | No acepta entrada vacía |  | string vacío |  |  | Aprobado |  |
|  | No acepta días anteriores al actual |  | 2026-03-11 00:00:00 |  |  | No aprobado | FPB-7 |
|  | No acepta entradas manuales |  | 21/11/2026 |  |  | No aprobado | FPB-8 |
|  | No acepta seleccionar día actual |  | 18/11/2026 |  |  | No aprobado | FPB-7 |
| Periodo de alquiler | Solo acepta una elección |  |  |  |  | Aprobado |  |
|  | Acepta elegir día 1 |  |  |  |  | Aprobado |  |
|  | Acepta elegir día 2 |  |  |  |  | Aprobado |  |
|  | Acepta elegir día 3 |  |  |  |  | Aprobado |  |
|  | Acepta elegir día 4 |  |  |  |  | Aprobado |  |
|  | Acepta elegir día 5 |  |  |  |  | Aprobado |  |
|  | Acepta elegir día 6 |  |  |  |  | Aprobado |  |
|  | Acepta elegir día 7 |  |  |  |  | Aprobado |  |
|  | No acepta entrada vacía |  | string vacío |  |  | Aprobado |  |
| Color del scooter | Acepta entrada vacía |  |  |  |  | Aprobado |  |
|  | Acepta dos selecciones |  |  |  |  | Aprobado |  |
|  | Acepta solo color gris |  |  |  |  | Aprobado |  |
|  | Acepta solo color negro |  |  |  |  | Aprobado |  |
| Comentario | Acepta entrada vacía |  |  |  |  | Aprobado |  |
|  | Acepta letras latinas |  | Hola |  |  | Aprobado |  |
|  | Acepta números |  | 4568 |  |  | Aprobado |  |
|  | Acepta espacios |  | Hola Scooter |  |  | Aprobado |  |
|  | Acepta guiones |  | My-scooter |  |  | Aprobado |  |
|  | Acepta puntos |  | Scooter.free |  |  | Aprobado |  |
|  | Acepta comas |  | scooter,gris, negro |  |  | Aprobado |  |
|  | De 0 a 24 carácteres | 0,24 | 0-" ", 1- H, | 23-Favor dejar en porteria, 24-Llamar antes de entregar | 25-Dejar en porteria torre 2 - ya se prueba en "No acepta 25 o más carácteres" | Aprobado |  |
|  | No acepta carácteres especiales |  | Hol@ M/ # |  |  | No aprobado | FPB-9 |
|  | No acepta texto con carácteres de otros idiomas |  | ありがとう |  |  | No aprobado | FPB-10 |
|  | No acepta 25 o más carácteres | 25 | 25-Dejar en porteria torre 2 | 30-Calle 45 numero 12 edificio 3A |  | No aprobado | FPB-11 |
