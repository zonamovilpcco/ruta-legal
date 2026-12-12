# Cambios por versión

## 0.8.1 – Corrección de compilación
- Se quitó un bloque repetido en `PedidoRepository.kt` que impedía construir el APK de la 0.8.0. No cambia nada de lo que hace la app.

## 0.8.0 – Editar y anular pedidos, eliminar clientes y ajustes de diseño
- **Editar un pedido guardado**: en el detalle, botón Editar pedido. Se pueden cambiar los datos del cliente, agregar o quitar productos, cambiar cantidades y opciones, el domicilio, el pago y la nota. Se guarda con el mismo número, vuelve a quedar por imprimir y el ticket dice "PEDIDO MODIFICADO". De los pedidos hechos antes de esta versión no se pueden cambiar las opciones de cada producto, solo quitarlos o agregar otros.
- **Anular un pedido**: botón Anular pedido, con confirmación y motivo (con sugerencias). No se borra: queda en la lista como Anulado, no cuenta en lo vendido de hoy ni en los pendientes por imprimir, y se puede Reactivar.
- **Eliminar clientes**: botón Eliminar cliente en la ficha, con confirmación. Sus pedidos se conservan con su nombre y teléfono.
- **Fotos con transparencia**: las fotos PNG con fondo transparente ahora quedan sobre fondo blanco (antes quedaban negras). Las que ya se subieron con fondo negro hay que subirlas de nuevo.
- **Categorías**: el nombre va en una franja debajo de la foto, sin taparla.
- **Tablet**: la columna de categorías muestra las miniaturas de las fotos. El botón Disponibles del encabezado tiene el estilo nuevo.
- Base de datos versión 4 (estado y motivo de anulación, pedido modificado y opciones elegidas por línea). Los datos existentes se conservan.

## 0.7.0 – Estilo nuevo, fotos, barra de navegación, Clientes y Agotados
- **Teléfono o usuario de WhatsApp**: el campo acepta el celular (10 dígitos, con o sin +57) o el usuario de WhatsApp que empieza por @ (de 3 a 35 caracteres: letras sin tilde, números, puntos y guiones bajos). En el ticket sale "Tel: ..." o "WhatsApp: @usuario". El campo de nombre ahora es solo el nombre.
- **Fotos**: cada categoría y cada producto puede tener su foto, que se agrega desde Menú (Agregar foto o Cambiar foto). La app la endereza, la achica y la guarda dentro de la base de datos, así que va incluida en la copia de seguridad.
- **Categorías estilo kiosco**: tarjetas grandes del mismo tamaño, con la foto y el nombre encima (sin foto se ve la mascota). Se achican un poco al tocarlas.
- **Barra de navegación** abajo: Inicio, Pedidos, Clientes y Ajustes. Transición suave entre pantallas.
- **Inicio más limpio**: encabezado con borde recto, Nuevo pedido, Menú, Disponibles y Agotados, franja "N pedidos por imprimir" (solo si hay) y últimos pedidos de hoy.
- **Clientes**: lista con buscador, botón Registrar cliente nuevo (con los mismos datos y revisiones) y corregir un cliente existente.
- **Agotados**: un interruptor por cada sabor de helado, fruta, topping, salsa, jugo o base. Lo agotado no se puede elegir en los pedidos ni sale en Disponibles.
- **Desplazamiento lateral**: en Menú entre categorías y en Pedidos entre Hoy, Por imprimir y Todos.
- **Estilo nuevo**: esquinas más discretas, botón tonal, y modo oscuro propio (fondo profundo, tarjetas más claras y encabezado rosa más hondo).
- Base de datos versión 3 (tabla de fotos). Las copias de las versiones anteriores se pueden recuperar.

## 0.6.0 – Pedidos anteriores, por imprimir y copia de seguridad
- **Pedidos anteriores**: lista con buscador (número, nombre o teléfono) y filtros Hoy, Por imprimir y Todos. Al tocar un pedido se ve su ticket y se puede **volver a imprimir** (RawBT), compartir la imagen o el texto.
- **Por imprimir**: un pedido queda como "Por imprimir" hasta que se toca Imprimir o Compartir imagen; también se puede marcar o desmarcar a mano. El inicio muestra cuántos hay.
- **Inicio**: mosaicos Pedidos anteriores y Por imprimir, y la lista de los últimos pedidos de hoy en la parte de abajo.
- **Ajustes**:
  - Datos del negocio (dirección y barrio que salen arriba en el ticket).
  - Imprimir ticket de prueba (no se guarda).
  - Copia de seguridad: Guardar copia (se envía a Drive, WhatsApp, etc.) y Recuperar copia (reemplaza los datos del teléfono).

## 0.5.1 – Letra Inter en el ticket y botones más discretos
- **Ticket**: usa la fuente **Inter** incluida en la app (se ve igual en cualquier teléfono y se lee mejor en papel térmico). Si el nombre del producto es largo, el precio queda en la primera línea.
- **Ajustes y tema**: ahora son solo el ícono, sin círculo ni borde, y más pequeños.
- **Medidas del diseño** (márgenes, esquinas, tamaño de íconos) reunidas en `Diseno` (AppTheme.kt) y guía nueva `docs/DISENO.md` con dónde cambiar cada cosa.

## 0.5.0 – Ticket como imagen, datos obligatorios y más
- **Ticket como imagen** (384 puntos, papel de 58 mm): número del pedido y nombre del cliente en letra grande, recuadro con la forma de pago y si está pagado o por cobrar, notas, "Total de artículos", productos con opciones, subtotal, domicilio y total. Botones: Imprimir con RawBT (imagen), Compartir imagen y Compartir texto. El logo lo agrega RawBT o la impresora.
- **Datos del cliente obligatorios**: nombre o usuario de WhatsApp, teléfono (celular de 10 dígitos que empieza por 3, con o sin +57; también fijos 60X) y dirección con formato colombiano (se ordena, por ejemplo "Carrera 24B # 32A-40 Sur"; opción "Usar así" para barrios con manzana y casa). Si el teléfono ya existe, se rellenan el nombre y la dirección.
- **Formas de pago**: Nequi, Bre-B y Efectivo.
- **Disponibles por categorías**: se marcan las categorías que se quieren enviar; el mensaje de WhatsApp trae cada producto con su precio, lo que se puede elegir, y al final las listas de frutas, toppings, salsas o sabores disponibles hoy.
- **Sabores de helado** cargados (Frutos Rojos, Vainilla, Chocolate, Brownie, Maracuyá) en todo lo que lleva helado, sin tocar los datos que ya existen. Se pueden repetir con contador − / +.
- **Precio extra visible** en las opciones (por ejemplo, el helado del Salpicón: +$2.000) y se suma también si el sabor se escribe a mano.
- **Editar una línea del pedido**: tocar el producto en la pantalla Pedido reabre sus opciones.
- **"Total de artículos"** en el ticket, la barra de abajo, el pedido y el cierre.
- **Encabezado del inicio nuevo**: mascota en círculo blanco, fecha, pedidos de hoy y vendido hoy.
- Botón de tema: sol en modo oscuro y luna en modo claro.
- **Modo oscuro**: botones con texto blanco más legibles, bordes y textos apagados más visibles.

## 0.4.0 – Ticket
- Al guardar un pedido se arma el **ticket de 58 mm** (32 caracteres por renglón): local, número, fecha y hora, cliente, productos con opciones, observaciones y descuentos, subtotal, domicilio, total, pago y nota.
- Pantalla "Pedido guardado" con vista previa del ticket y botones **Imprimir con RawBT** y **Compartir ticket** (si RawBT no responde, se abre el menú de compartir de Android).
- Pendiente: probar con la impresora real (tildes, ancho del renglón) y la lista Por imprimir.

## 0.3.3
- Íconos de línea dibujados en la app (menú, disponibles, historial, agotados, copia, vaso) en lugar de emojis; tarjetas del inicio y de productos más compactas, como el boceto.

## 0.3.2
- El botón de **tema** ahora es un círculo mitad lleno y mitad vacío.

## 0.3.1 – Interfaz más moderna
- **Inicio**: tarjeta grande para "Nuevo pedido", mosaicos con icono para Menú y Ver disponibles, y mosaicos apagados para "Próximamente".
- El botón de **Ajustes** ahora es un icono de controles (antes parecía un segundo sol junto al de tema).
- **Productos**: tarjetas con icono de la categoría, precio en rosa y contador − / + dentro de la tarjeta; se corrigió el espacio vacío arriba de la lista.
- **Barra inferior** del pedido: total y botón verde "Ver pedido".

## 0.3.0 – Diseño y comodidad
- Fuente **Nunito** incluida en la app; botones más grandes y redondeados; el botón "Agregar" se rehízo y ahora indica qué falta elegir.
- Opciones elegidas con marca visible (no solo color).
- **Categorías**: cuadrícula con icono en el teléfono y columna lateral en la tablet; se sigue deslizando entre categorías.
- **Disponibles**: lista de lo que hay hoy con buscador y envío por WhatsApp.
- **Buscador** dentro de listas largas (toppings).
- **Ajustes**: tamaño del texto y tema.

## 0.2.0 – Nuevo pedido
- Pantalla de Inicio, datos del cliente (con reconocimiento por teléfono o usuario de WhatsApp), productos por categoría con **deslizamiento entre categorías**, personalización con límites, adiciones, descuentos por producto (pesos o porcentaje), pedido en curso, cierre (domicilio, pago, vuelto, nota) y guardado del pedido.
- Menú con jugos agrupados (un solo Jugo Natural) y botón de tema con iconos.
- Icono de la app.
- Limitaciones conocidas (versión 0.2): todavía no hay ticket ni impresión, ni pedidos anteriores; el pedido en curso se pierde si se cierra la app; no se puede editar una línea (se borra y se vuelve a agregar); los sabores de helado se escriben a mano hasta que exista la pantalla para cargarlos.

## 0.1.0 – Base de datos y menú
- Base de datos local, menú inicial, tema claro y oscuro.

## Próximas versiones
1. Ticket, compartir por WhatsApp e imprimir con RawBT.
2. Pedidos anteriores, reimpresión y lista de clientes.
3. Editar el menú, pantalla de Agotados, sabores de helado y copias de seguridad.

## Lista de cambios pedidos (pendientes de aplicar)
- (ninguno por ahora)
