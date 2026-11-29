# Mejoras de solicitudes y entregas

WEB y SUPERVISOR pueden elegir una dieta para cada persona seleccionada, tomando inicialmente la dieta de la nómina. La elección se registra solo en el pedido; no altera la dieta habitual. Con guardia de 24 horas se aplica a ambas comidas. Los clientes anteriores que no manden dietas conservan su comportamiento. El servidor acepta exclusivamente el catálogo existente y sigue verificando servicio, trabajador activo, duplicados y cierre.

La pestaña Pedidos y entregas se abre en Pendientes. Los retirados se ocultan al confirmar la entrega; están disponibles en Entregados o Todos, con posibilidad de revertir si el turno sigue abierto.

Rendimiento: estado y hora se escriben juntos; los lotes indexan una vez los pedidos y agrupan filas contiguas, validando antes de escribir. La interfaz refleja únicamente las entregas confirmadas por el servidor y actualiza el resumen de forma agrupada, sin recargar toda la lista tras cada lote. Antes del cierre se vuelve a consultar el estado. Actualizar pedidos permite conciliar movimientos realizados por otras terminales. No se modifica el esquema de Sheets ni la auditoría.

## Validación
- Seleccionar dos personas ficticias como SUPERVISOR, elegir dietas distintas y comprobar que se registran correctamente sin modificar la nómina. WEB mantiene selección individual.
- Como NUTRICION, entregar individualmente y por lote; comprobar Pendientes, Entregados y reversión. Confirmar cierre solo con datos ficticios.
- Medir tiempos reales en el entorno de pruebas comparando una entrega individual y un lote con la versión anterior. No se garantiza una latencia fija: depende de Apps Script, Sheets y la red.
