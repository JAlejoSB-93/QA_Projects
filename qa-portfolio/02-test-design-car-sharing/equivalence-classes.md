# Equivalence classes and boundary values

## Part 1

| Grupo de comprobaciones | Nombre de la clase | Límites | Datos de prueba dentro de la clase (contenido del campo) | Datos de prueba en los límites (contenido del campo) | Clarificación y optimización |
| --- | --- | --- | --- | --- | --- |
| Nombre | Texto de 2 a 14 carácteres | 2.14 | 5 - Norma | 2 - Lu     14 - Mariana Camilas           3 - Luz      13 - Oliver Gabriel | En los requerimientos no aclara si diferencia minúsculas de mayúsculas. |
|  |  |  |  |  | El valor "1 - L" se prueba en la clase "Texto con 1 carácter"    El valor "15 -  Oliverio Gabriel " se prueba en la clase "Texto de 15 carácteres o más" |
|  | Texto con 1 carácter | 1 | 1 - S |  | El valor "2 -  Lu" se prueba en la clase "Texto de 2 a 14 carácteres". El valor "0 - string vacío" se prueba en la clase "campo vacio" |
|  | Texto de 15 carácteres o más. | 15 | Marianas marainas | 15 - Oliverio Gabriel        16 - MarianosMarianos | El valor "14 - Mariana Camilas" se prueba en la clase "Texto de 2 a 14 carácteres" |
|  | Campo vacío |  | 0 - string vacío |  |  |
|  | Texto con solo alfabeto latino |  |  |  | El valor "Norma" se prueba en la clase "Texto de 2 a 14 carácteres". |
|  | Texto con caracter especial |  | Marian@ |  |  |
|  | Texto con espacio |  |  |  | El valor "Oliver Gabriel" se prueba en la clase "Texto de 2 a 14 carácteres" |
|  | Texto con guion |  | Maria-Camila |  |  |
|  | Texto con caracteres de otros idiomas |  | 加布里埃爾F加布爾 |  |  |
| Apellido | Texto de 2 a 14 carácteres | 2.14 | 5 - Perez | 2 - Pe     14 - Perez Rodríguez        3 - Paz      13 - Martinez Prada | El valor "15 Jiménez Martínez" ya se pruebe en la clase "15 carácteres o más". El valor "1 - P" ya se prueba en la clase "Texto con 1 carácter". |
|  | Texto con 1 carácter | 1 | 1 - P |  | El valor "0- string vacío" ya se prueba en la clase "campo vacío". El valor "2 - Pe" ya se prueba en la clase "Texto de 2 a 14 carácteres" |
|  | Texto de 15 carácteres o más. | 15 | 15 - PerezPerezPerez | 15 -  Jimenez Martinez      16 - Martinez Rodrigez | El valor "14 - Perez Rodríguez" ya se prueba en la clase "Texto de 2 a 14 carácteres" |
|  | Campo vacío |  | 0 - string vacío |  |  |
|  | Texto con solo alfabeto latino |  |  |  | El valor "Perez ya se prueba en la clase "Texto de 2 a 14 carácteres" |
|  | Texto con caracter especial |  | M@artinez |  |  |
|  | Texto con espacio |  | De Rodriguez |  | El valor "Perez Rodríguez" ya se prueba en la clase "Texto de 2 a 14 carácteres" |
|  | Texto con guion |  | De-Rodríguez |  |  |
|  | Texto con caracteres de otros idiomas |  | Смирнов |  |  |

## Part 2

| Grupo de comprobaciones | Nombre de la clase | Límites | Datos de prueba dentro de la clase (contenido del campo) | Datos de prueba en los límites (contenido del campo) | Clarificación y optimización |
| --- | --- | --- | --- | --- | --- |
| Distancia entre las direcciones | distancia > 0 |  | “Desde”: East 2nd Street, 601 “Hasta": 1811 E 20th St" |  |  |
|  | distancia = 0 |  | Desde”: East 2nd Street, 601 Hasta ”: East 2nd Street, 601 |  |  |
| Hora de salida | hora de salida 00:01 a 08:00 | 00:01 - 08:00 | 6:30 | 00:01  -  08:00  -  00:02  -  07:59 | El valor "00:00" ya se prueba en la clase "hora de salida 22:01 a 00:00". El valor "08:01" ya se prueba en la clase "hora de salida 08:01 a 12:00" |
|  | hora de salida 08:01 a 12:00 | 08:01 - 12:00 | 10:00 | 08:02  -  11:59  -  08:01  -  12:00 | El valor "08:00" ya se prueba en la clase "hora de salida 00:01 a 08.00". El valor "12:01" ya se prueba en la clase "hora de salida :12:01 a 18:00" |
|  | hora de salida 12:01 a 18:00 | 12:01 - 18:00 | 13:15 | 12:01  -  12:02  -  17:59  -  18:00 | El valor "12:00" ya se prueba en la clase "hora de salida 08:01  a 12:00". El valor "18:01 ya se prueba en la clase "18:01 a 22:00" |
|  | hora de salida 18:01 a 22:00 | 18:01 -  22:00 | 21:30 | 18:01  -  18:02  -  21:59  -  22:00 | El valor "18:00" ya se prueba en la clase "hora de salida 12:01 a 18:00". El valor "22:01" ya se prueba en la clase "hora de salida 22:01 a 00:00" |
|  | hora de salida 22:01 a 00:00 | 22:01 - 00:00 | 23:00 | 22:01  -  22:02  -  23:59  -  00:00 | El valor "22:00" ya se prueba en la clase "hora de salida 18:01 a 22:00". El valor "00:01" ya se prueba en la clase "hora de salida 00:01 a 08:00" |
