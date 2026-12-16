# Trip time and cost: test cases

## Test cases

| ID del caso de prueba | Nombre del caso de prueba | Condición previa | Número de pasos | Descripción de los pasos | Resultado esperado | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| p-1 | Cálculo del tiempo de conducción y el costo de un viaje en un automóvil compartido en Urban Routes con una hora de inicio de 06:30 | Abrir el servicio de Urban Routes | 1 | Introducir un destino en el campo “Desde”: East 2nd Street, 601 | La aplicación calcula la duración y el precio del viaje mediante un algorítmo específico. |  |
|  |  |  | 2 | Introducir un destino en el campo “Hasta": 1811 E 20th St" |  |  |
|  |  |  | 3 | Hacer click en botón "Personal" | T= 3,2Km / 45 km/h = (0,0711 h) = 4,26 min |  |
|  |  |  | 4 | Hacer click en ícono "compartir un automovil" | Precio= 4,26 min * 0,1 = $0,426 |  |
| p-2 | Cálculo del tiempo de conducción y el costo de un viaje en un automóvil compartido en Urban Routes con una hora de inicio de 10:00 | Abrir el servicio de Urban Routes | 1 | Introducir un destino en el campo “Desde”: East 2nd Street, 601 | La aplicación calcula la duración y el precio del viaje mediante un algorítmo específico. |  |
|  |  |  | 2 | Introducir un destino en el campo “Hasta": 1811 E 20th St" |  |  |
|  |  |  | 3 | Hacer click en botón "Personal" | T= 3,2Km / 30 km/h = (0,106 h) = 6,39 min |  |
|  |  |  | 4 | Hacer click en ícono "compartir un automovil" | Precio= 6,39 min * 0,1 = $0,639 |  |
| p-3 | Cálculo del tiempo de conducción y el costo de un viaje en un automóvil compartido en Urban Routes con una hora de inicio de 13:15 | Abrir el servicio de Urban Routes | 1 | Introducir un destino en el campo “Desde”: East 2nd Street, 601 | La aplicación calcula la duración y el precio del viaje mediante un algorítmo específico. |  |
|  |  |  | 2 | Introducir un destino en el campo “Hasta": 1811 E 20th St" |  |  |
|  |  |  | 3 | Hacer click en botón "Personal" | T= 3,2Km / 40 km/h = (0,08 h) = 4,8 min |  |
|  |  |  | 4 | Hacer click en ícono "compartir un automovil" | Precio= 4,8 min * 0,1 = $0,48 |  |
| p-4 | Cálculo del tiempo de conducción y el costo de un viaje en un automóvil compartido en Urban Routes con una hora de inicio de 21:30 | Abrir el servicio de Urban Routes | 1 | Introducir un destino en el campo “Desde”: East 2nd Street, 601 | La aplicación calcula la duración y el precio del viaje mediante un algorítmo específico. |  |
|  |  |  | 2 | Introducir un destino en el campo “Hasta": 1811 E 20th St" |  |  |
|  |  |  | 3 | Hacer click en botón "Personal" | T= 3,2Km / 25 km/h = (0,128 h) = 7,68 min |  |
|  |  |  | 4 | Hacer click en ícono "compartir un automovil" | Precio= 7,68 min * 0,1 = $0,768 |  |
| p-5 | Cálculo del tiempo de conducción y el costo de un viaje en un automóvil compartido en Urban Routes con una hora de inicio de 23:00 | Abrir el servicio de Urban Routes | 1 | Introducir un destino en el campo “Desde”: 4201 Whittier Blvd | La aplicación calcula la duración y el precio del viaje mediante un algorítmo específico. |  |
|  |  |  | 2 | Introducir un destino en el campo “Hasta": 1811 E 20th St" |  |  |
|  |  |  | 3 | Hacer click en botón "Personal" | T= 4,7 Km / 45 km/h = (0,104 h) = 6,26 min |  |
|  |  |  | 4 | Hacer click en ícono "compartir un automovil" | Precio= 6,26 min * 0,1 = $0,626 |  |
| p-5 | Cálculo de duración y costo de un viaje en un automóvil compartido en Urban Routes cuando la distancia es 0km (Mismo punto de origen y destino). | Abrir el servicio de Urban Routes | 1 | Introducir un destino en el campo “Desde”: East 2nd Street, 601 | La aplicación calcula la duración y el precio del viaje mediante un algorítmo específico. |  |
|  |  |  | 2 | Introducir un destino en el campo “Hasta": East 2nd Street, 601" |  |  |
|  |  |  | 3 | Hacer click en botón "Personal" | T= 0 KM/ 45 km/h = (0h ) = 0 min |  |
|  |  |  | 4 | Hacer click en ícono "compartir un automovil" | Precio= 0 min * 0,1 = $0 |  |
