# Datos, Seguridad y Aspectos Legales

![Offline](https://img.shields.io/badge/datos-offline--first-7b8c5b?style=flat-square) ![Seguridad](https://img.shields.io/badge/canal-HTTPS-333?style=flat-square)

> Estrategia para operar sin red, sincronizar de forma segura y cumplir normativa.

## Flujo Offline-First
1) Datos se guardan en IndexedDB via `Dexie.js`.
2) Acciones sin red se encolan en `offlineQueue`.
3) Un monitor de red dispara `syncManager` al volver la conectividad.
4) La cola se procesa secuencialmente para evitar colisiones y asegurar integridad.

## Seguridad de la informacion
- Rutas protegidas verifican sesion y rol antes de renderizar contenido sensible.
- IndexedDB aislado por Same-Origin Policy; cada dominio mantiene sus datos privados.
- Todo trafico con el backend via HTTPS para proteger datos en transito.
- Sesiones y tokens gestionados localmente con expiracion y revocacion al cerrar sesion.

## Checklist de proteccion
- [ ] Validar permisos en cliente y servidor antes de ejecutar acciones criticas.
- [ ] Encriptar claves y secretos en variables de entorno, nunca en el codigo.
- [ ] Manejar errores de red mostrando estado de sincronizacion al usuario.
- [ ] Registrar eventos sensibles (apertura de caja, anulaciones) para auditoria.

## Aspectos eticos y legales
- Cumplimiento de Ley 19.628 (Chile) y principios de finalidad y consentimiento.
- Herramientas para ejercer derechos ARCO: acceso, rectificacion y eliminacion.
- Transparencia: estado de conexion visible y sin "cajas negras" en procesos de sync.
