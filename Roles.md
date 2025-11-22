# Roles y Flujos de Usuario

![Control](https://img.shields.io/badge/permisos-rutas%20protegidas-7b8c5b?style=flat-square) ![POS](https://img.shields.io/badge/POS-touch%20first-ffb347?style=flat-square)

> Tres perfiles con alcance claro para reducir riesgo operativo y fraudes.

## Resumen rapido
| Rol | Proposito | Vista inicial | Autoridad |
| --- | --- | --- | --- |
| Administrador | Define estrategia, catalogo y usuarios | Dashboard de administracion | Maxima, acceso global y reportes historicos |
| Supervisor | Garantiza operacion del turno y caja | Panel de operaciones | Media, autoriza acciones sensibles |
| Vendedor | Procesa pedidos y pagos | Punto de venta | Operativa, sin acciones criticas |

## Administrador (Dueno)
**Funcionalidades clave**
- Crear/editar/eliminar usuarios y asignar roles.
- Gestionar catalogo, precios, categorias e imagenes.
- Acceder a reportes globales e historicos.

**Flujo tipico**
1) Inicia en el dashboard.
2) Ajusta menu y precios.
3) Revisa reportes semanales y gestiona personal.

## Supervisor (Jefe de turno)
**Funcionalidades clave**
- Apertura y cierre de caja.
- Iniciar/finalizar turnos y autorizar anulaciones o descuentos.
- Monitorear ventas en tiempo real durante el turno.

**Flujo tipico**
1) Abre caja y registra fondo.
2) Asiste a vendedores con autorizaciones.
3) Ejecuta cierre, cuadra montos y genera reporte diario.

## Vendedor (Cajero)
**Funcionalidades clave**
- Toma de pedidos rapida con personalizaciones.
- Registro de metodos de pago y emision de comprobante.
- Solicitar apoyo de supervisor para anulaciones o descuentos.

**Flujo tipico**
1) Ingresa y llega al POS.
2) Selecciona productos, agrega notas y cobra.
3) Escala al supervisor si requiere anular o aplicar descuento.

## Matriz de permisos
| Funcionalidad | Administrador | Supervisor | Vendedor |
| :--- | :---: | :---: | :---: |
| Configuracion global | Si | No | No |
| Gestion de usuarios | Si | No | No |
| Editar productos | Si | No | No |
| Apertura y cierre de caja | Si | Si | No |
| Anular pedidos | Si | Si | No |
| Tomar pedidos | Si | Si | Si |
| Ver reportes | Si | Si | No |
