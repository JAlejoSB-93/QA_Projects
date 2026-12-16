# Urban Routes: bug reports

## Bug reports

| ID del error | Título | Pasos a seguir | Resultado esperado | Resultado actual | Severidad |
| --- | --- | --- | --- | --- | --- |
| UR-1 | Cuando se selecciona el campo "Desde" el campo de búsqueda no está vacío. | 1. Abrir la aplicación Urban Routes. | Se selecciona el campo "Desde". El cursor parpadea. El campo de búsqueda está vacío. | Se selecciona el campo "Desde", el cursor parpadea, pero el campo tiene un placeholder. | Trivial |
|  |  | 2. Hacer clic en el campo "Desde" |  |  |  |
| UR-2 | No se muestra la lista de lugares al buscar en la casilla "Desde". | 1. Abrir la aplicación Urban Routes. | Se muestra la lista de lugares. (Por ejemplo estaciones de metro). | No se muestra ninguna lista de sugerencias ni resultados de búsqueda. | Crítico |
|  |  | 2. Hacer clic en el campo "Hasta". |  |  |  |
|  |  | 3. Escribir un lugar, por ejemplo "Subway" (Metro). |  |  |  |
| UR-3 | Cuando se ingresa una dirección en el espacio "Desde" no aparece ningún pin. | 1. Abrir la aplicación Urban Routes. | El mapa hace zoom sobre el pin de la dirección seleccionada. La vista coincide con la descripción del diseño. | No aparece ningun pin en el mapa. Requiere completar el campo "Hasta" | Grave |
|  |  | 2. Hacer click en el campo "Desde" que debe estar vacío. |  |  |  |
|  |  | 3. Ingresar una dirección (ejemplo: East 2nd Street, 601). |  |  |  |
| UR-4 | Cuando se ingresa una dirección en el espacio "Hasta" no aparece ningún pin. | 1. Abrir la aplicación Urban Routes. | El mapa hace zoom sobre el pin de la dirección seleccionada. La vista coincide con la descripción del diseño. | No aparece ningun pin en el mapa. Requiere completar el campo "Desde" | Grave |
|  |  | 2. Hacer click en el campo "Hasta" que debe estar vacío. |  |  |  |
|  |  | 3. Ingresar una dirección (ejemplo: 1300 1st St). |  |  |  |
| UR-5 | Los lugares no se renderizan en 3D | 1. Abrir la aplicación Urban Routes | El objeto se renderiza en 3D. | Los objetos del mapa no se renderizan en 3D al aplicar zoom. | Menor |
|  |  | 2. Ampliar el mapa varias veces sobre un objeto 3D (por ejemplo: Los Angeles International Airport LAX). |  |  |  |
| UR-6 | Los campos de "Desde" y "Hasta" desaparecen cuando se hace click en el botón de modo de vista de pantalla completa | 1. Abrir la aplicación Urban Routes. | El modo de vista de pantalla completa se activa y las pestañas del navegador se ocultan. Todos los objetos de la interfaz del mapa están en su lugar. El nivel de zoom no cambia. | Las pestañas del navegador se ocultan, pero desaparecen los campos de "Desde" y "Hasta". | Grave |
|  |  | 2. Hacer clic en el botón del modo de vista de pantalla completa en la esquina superior derecha. |  |  |  |
| UR-7 | El mapa en modo Relieve no coincide con el diseño | 1. Abrir la aplicación Urban Routes | La casilla de verificación se rellena. El mapa se muestra en modo Relieve y coincide con el diseño. | La visualización del mapa en modo Relieve difiere del diseño especificado en los requerimientos. | Menor |
|  |  | 2. Acercar el cursor al botón del modo de mapa en la esquina superior izquierda. |  |  |  |
|  |  | 3. Acercar el cursor al botón del modo Relieve. |  |  |  |
|  |  | 4. Hacer clic en el botón del modo Relieve. |  |  |  |
| UR-8 | Los edificios no se muestran según el diseño | 1. Abrir la aplicación Urban Routes | El edificio se muestra según el diseño. | El edificio no se muestra como en el diseño | Trivial |
|  |  | 2. Hacer zoom en un edificio. |  |  |  |
| UR-9 | No aparece el ícono de "Parque" al hacer zoom. | 1. Abrir la aplicación Urban Routes | Se muestra el ícono del parque. | No aparece ningún ícono | Menor |
|  |  | 2. Hacer zoom en un parque de la ciudad (ejemplo: Vista Hermosa Natural Park). |  |  |  |
| UR-10 | No carga ninguna información sobre la aplicación al hacer click sobre el logo de Urban Routes. | 1. Abrir la aplicación Urban Routes | Se muestra la información sobre la aplicación. | No ocurre nada | Trivial |
|  |  | 2. Hacer clic en el logotipo de Urban Routes. |  |  |  |
