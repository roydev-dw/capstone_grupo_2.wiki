# Vision General y Stack Tecnologico

![Arquitectura](https://img.shields.io/badge/arquitectura-offline--first-7b8c5b?style=flat-square) ![Tipo](https://img.shields.io/badge/app-PWA%20%7C%20SPA-333?style=flat-square) ![Rendimiento](https://img.shields.io/badge/build-vite-ffb347?style=flat-square)

> Arquitectura pensada para operar sin conectividad estable, con UI rapida y mantenible.

## Radiografia rapida
- Problema: punto de venta movil con conectividad intermitente y alto volumen de pedidos.
- Solucion: app web offline-first con sincronizacion diferida y flujos tactiles.
- Roles: Administrador, Supervisor y Vendedor con rutas protegidas.
- Alcance: ventas, catalogo, caja, turnos y reportes.

## Stack y por que
| Area | Tecnologia | Motivo |
| --- | --- | --- |
| UI | `React 18` + `React Router DOM` | Componentes declarativos, rutas protegidas y nested. |
| Dev/build | `Vite` | Arranque instantaneo y HMR veloz para equipos chicos. |
| Estilos | `Tailwind CSS` | Sistema de diseno consistente sin CSS extenso. |
| Datos locales | `Dexie.js` (IndexedDB) | CRUD rapido y seguro en el navegador. |
| Formularios | `React Hook Form` + `Yup` | Validacion agil sin re-render innecesario. |
| Feedback | `React Hot Toast` | Notificaciones ligeras sin bloquear el flujo. |
| Medios | `React Image File Resizer` | Imagenes WEBP optimizadas antes de guardar. |

## Flujo de arquitectura (alto nivel)
- La UI consulta repositorios que abstraen API y Dexie.
- Las acciones offline se encolan y se sincronizan cuando vuelve la red.
- El router aplica verificacion de sesion y rol antes de montar cada vista.
- Componentes siguen atomic design para reutilizacion y consistencia.

## Comandos base
```bash
npm install
npm run dev
npm run build
npm run lint
```

## Checklist de onboarding
- [ ] Node.js 18+ instalado.
- [ ] `npm install` ejecutado en el proyecto.
- [ ] Variables de entorno configuradas (API base, claves necesarias).
- [ ] `npm run dev` corriendo y accesible en `http://localhost:5173`.
- [ ] Probar modo offline en el navegador y verificar que las ventas persisten.
