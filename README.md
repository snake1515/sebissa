# MotoControl — POS, inventario, preventa y tienda online para almacenes de repuestos de moto (multiempresa)

Producto **SoftGest** hecho a partir de Moto Speed. **Una sola app para varios almacenes**: cada empresa entra con sus usuarios y ve **solo sus datos** (repuestos, caja, ventas, clientes, rutas, nómina…), con **su logo, sus colores y su propia tienda online** en `/t/<empresa>/`. SoftGest crea las empresas, les da demo de 15 días con contador y bloqueo al vencer, y puede entrar a cada una como soporte.

Flask + PostgreSQL (Supabase) + Render. Las tablas usan el prefijo `mc_`, así que puede compartir la base de Supabase de Moto Speed (`ts_`) sin mezclar nada.

## Multiempresa en 1 minuto

| Quién | Entra por | Qué ve |
|---|---|---|
| SoftGest (superadmin) | `/login` con `SUPERADMIN_USER` | Panel **Empresas** (`/softgest`): crear empresa/demo con logo y colores, extender +15/+30/+365 días, activar, suspender, cambiar claves, «Entrar como soporte» |
| Usuarios de cada almacén | `/login?a=<empresa>` (sale con su logo) o `/login` | Solo su almacén. Si la demo venció o está suspendida, ven la pantalla de activación (los datos se conservan) |
| Clientes | `https://TU-APP.onrender.com/t/<empresa>/` | La tienda online de ese almacén |

Los nombres de usuario son únicos en toda la app (ej. `sebissa.admin`, `sebissa.caja1`). Los recibos por WhatsApp, el enlace de socios y los pedidos web siguen funcionando con su enlace secreto.

## Módulos

| Módulo | Qué hace |
|---|---|
| **POS** | Busca por código, código de barras (lector USB), nombre, marca o moto. Precio detal, por mayor o taller (se aplica solo al elegir el cliente). Descuento, pago en **efectivo, transferencia (Nequi, Daviplata, Bancolombia, Bre-B…) o mixto**, cálculo de cambio, venta a crédito. Ticket de 58/80 mm y recibo por WhatsApp con enlace. Atajos: F1 buscar, F2 cobrar |
| **Caja y cuadre** | Apertura con base, entradas y salidas de dinero (domicilio, almuerzo…), cierre con **arqueo por billetes y monedas**: el sistema dice cuánto efectivo debe haber y cuánto entró por cada transferencia, y registra sobrante/faltante con observación. Historial de cierres imprimible |
| **Inventario** | Ficha del repuesto con compatibilidad de motos, ubicación en bodega, stock mínimo y foto. Cada **compra suma** y recalcula el **costo promedio ponderado**; cada **venta resta** y guarda el costo de ese momento (la ganancia es real). Ajustes (conteo, daño, garantía, uso interno), **kardex** por repuesto y general. **Carga masiva por CSV o Excel** por lotes (como Stocka): consecutivo CSV-0001, lotes CSV-0001-A…, filas rechazadas con su motivo y comprobante |
| **Compras y proveedores** | Varias líneas por compra, de contado (opcionalmente desde la caja) o a crédito con plazo; pagos parciales y cuentas por pagar |
| **Ventas, devoluciones y cartera** | Detalle de cada venta, abonos, **devolución parcial** (el repuesto vuelve al inventario a su costo y el dinero sale de la caja o se descuenta de la deuda), anulación con reembolso. Cartera por cliente con recordatorio por WhatsApp |
| **Cotizaciones** | Se arman en el POS y se convierten en venta con un clic. Imprimibles y por WhatsApp |
| **Tienda online** | Catálogo público de cada almacén en `/t/<empresa>/` con buscador por repuesto o moto, categorías, carrito y pedido. **Precios y stock salen del mismo inventario**. Los pedidos **apartan** el stock (48 h configurables) y llegan a «Pedidos web»; al confirmarlos se cobran en el POS y ahí se descuentan |
| **Nómina** | Sueldo fijo, comisión sobre ventas del usuario del POS, o mixto; aportes, prestaciones, auxilio de transporte; desprendible imprimible; pago opcional desde la caja |
| **Gastos y reportes** | Estado de resultados (ventas − costo − gastos − nómina − pérdidas = ganancia neta), más vendidos, «plata quieta» (stock sin rotación), ventas por vendedor y por medio de pago, Excel |
| **Preventa en ruta** | Rol **Preventista** que trabaja desde el celular: «Mi ruta de hoy» con los locales en orden, botón para abrir la ruta completa en **Google Maps** (sale desde el local, con las paradas que faltan), cómo llegar a cada local, llamar o escribir por WhatsApp, guardar la ubicación GPS del local, **tomar pedidos** con el precio de ese cliente (mayor/taller) o registrar por qué no hubo pedido. Los pedidos apartan el stock y se cobran al despachar en el POS. El administrador arma las rutas (día, preventista, orden de visita, «ordenar por cercanía»), y ve el reporte de visitas, efectividad, ventas por preventista y por ruta, y clientes dormidos. La comisión del preventista sale de sus pedidos despachados |
| **Usuarios** | Administrador (todo), Cajero/vendedor (POS, caja, ventas, clientes; no ve costos ni puede vender por debajo del costo), Bodega (repuestos, compras, ajustes, kardex) y Preventista (su ruta y sus pedidos) |

> Los recibos son soporte de venta; **no reemplazan la factura electrónica DIAN**. La nómina es una ayuda de control; valida la planilla PILA con tu contador.

## Desplegar (todo desde la web)

### 1. Supabase
Usa el mismo proyecto de Moto Speed: **Connect → Session pooler** (puerto 5432), copia la cadena con la contraseña real. Las tablas `mc_` se crean solas.

### 2. Render
1. **New → Web Service** → conecta el repo `snake1515/motocontrol`.
2. Build: `pip install -r requirements.txt` · Start: `gunicorn app:app --workers 2 --threads 4 --timeout 60`
3. Environment:
   - `DATABASE_URL` → la cadena de Supabase
   - `SECRET_KEY` → un texto largo cualquiera
   - `SUPERADMIN_USER` → `softgest` · `SUPERADMIN_PASSWORD` → tu clave de SoftGest
   - `SOFTGEST_WHATSAPP` → tu número con 57 (botón «Activar por WhatsApp» cuando vence una demo)
   - `PYTHON_VERSION` → `3.12.4`
4. Deploy.

### 3. Crear una empresa (ej. SEBISSA)
1. Entra a `/login` con el usuario SoftGest → **＋ Nueva empresa / demo**.
2. Nombre, dirección corta (`sebissa`), logo, color principal y color del menú, días de demo (15) y el usuario/clave del administrador del almacén.
3. Pásale al cliente: `https://TU-APP.onrender.com/login?a=sebissa` y su tienda `https://TU-APP.onrender.com/t/sebissa/`.
4. El administrador del almacén completa **Configuración** (NIT, dirección, WhatsApp, medios de pago, impresora), crea sus **Usuarios**, carga los **Repuestos** y abre la **Caja**.

## Cómo se calcula la ganancia
1. Cada compra o entrada recalcula el costo promedio: `(stock × costo actual + cantidad × costo nuevo) ÷ (stock + cantidad)`.
2. Cada venta guarda ese costo en la línea → utilidad bruta = venta sin IVA − costo.
3. Ganancia neta = utilidad bruta − gastos − nómina (costo empresa) − pérdidas por ajustes.
