INFORME DE PRUEBA

Proyecto: Urban Lunch

Se desarrolla prueba de APK en celular Xiaomi POCO X6 5G de la aplicación Urban Lunch.

Se crean 66 elementos para la lista de comprobación y se ejecutan 66 pruebas. De esas 59 fueron aprobadas y 7 resultaron no aprobadas. Esos 7 No aprobados generan 6 reportes únicos en Jira.

Las pruebas cubren las cinco pantallas del flujo: (1) Selección del punto de recogida, (2) Elección de platillos, (3) Confirmación del pedido, (4) Seguimiento de pedidos / recogida, y (5) Pedido enviado + feedback. Se ejecutó el 100 % de lo diseñado; no quedaron pruebas pendientes.

La sección "Elección de platillos" concentra la mayor cantidad de fallos. Es la pantalla con más elementos de UI e interacción (contador, botones +/-, navegación a detalle, pie de página con estados), por lo que es razonable que también concentre más defectos de estado visual y de retroalimentación al usuario.

Un segundo patrón claro es la ausencia de información esperada en pantallas de "cierre de proceso": la confirmación del pedido (UL-3, sin tiempo de entrega), el seguimiento (UL-4, sin tiempo de preparación) y la pantalla de pedido enviado (UL-5, sin dirección) fallan todos por datos que deberían mostrarse y no se muestran, más que por errores de lógica de negocio.

El manejo de errores es un punto débil transversal: tanto UL-1 (falta de feedback visual en el botón) como UL-6 (falta de mensaje ante geolocalización denegada) muestran que la app no siempre comunica su estado o los problemas al usuario de forma clara, aunque en el caso de UL-1 sí existe un mensaje de error alternativo.

Ningún defecto se encontró en la sección 1 (Selección del punto de recogida), que es la más simple del flujo (selección en mapa + lista desplegable).

No se recomienda el lanzamiento de esta parte de la app en su estado actual debido a que, aunque los errores detectados no son de severidad alta o crítica, si pueden dar una mala primera experiencia al usuario. Así mismo, se recomienda tener en cuenta los comentarios sobre las zonas grises detectadas en los requisitos y diseños.

Elaborado por: Jose Alejandro Salazar
