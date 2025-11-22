# Wiki de FoodTruckApp

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-ffb347?style=flat-square) ![Modo](https://img.shields.io/badge/offline--first-habilitado-7b8c5b?style=flat-square) ![Stack](https://img.shields.io/badge/stack-react%20%7C%20vite%20%7C%20tailwind-333?style=flat-square&logoColor=white)

> Guia unica del proyecto: arquitectura, diseno, flujos y practica de desarrollo.

## Como usar esta wiki
- Empieza por [Vision general](./General.md) para entender el por que y el stack.
- Revisa [Roles](./Roles.md) para permisos y flujos segun perfil.
- Usa [UX/UI](./Ux_Ui.md) cuando disenes vistas o componentes.
- Consulta [Datos y seguridad](./Datos_Seguridad.md) para trabajar sin conexion y cumplir normativa.
- Sigue [Guia tecnica](./EspeTecnicas.md) para levantar el entorno y desplegar.

## Mapa rapido de modulos
| Modulo | Que encuentras | Acceso |
| --- | --- | --- |
| Vision general y stack | Objetivos, arquitectura high-level y librerias clave | [General.md](./General.md) |
| Roles y flujos | Perfiles, responsabilidades y matriz de permisos | [Roles.md](./Roles.md) |
| Diseno UX/UI | Principios touch-first, paleta, tipografias y componentes | [Ux_Ui.md](./Ux_Ui.md) |
| Datos y seguridad | Offline-first, sincronizacion, aislamiento y legal | [Datos_Seguridad.md](./Datos_Seguridad.md) |
| Guia tecnica | Estructura de carpetas, patrones, scripts y despliegue | [EspeTecnicas.md](./EspeTecnicas.md) |

## Decisiones clave del producto
- Arquitectura **offline-first** con Dexie y cola de sincronizacion para operar sin red.
- Rutas protegidas y permisos por rol (Administrador, Supervisor, Vendedor).
- Diseno **touch-first**: componentes grandes, feedback inmediato, contraste alto.
- Frontend modular: componentes reutilizables + hooks + repositorios de datos.

## Comandos esenciales
```bash
npm install
npm run dev
npm run build
npm run lint
```

## Donde aportar
- Mejoras de flujo: propone en [Roles.md](./Roles.md) antes de cambiar permisos.
- Diseno: actualiza patrones en [Ux_Ui.md](./Ux_Ui.md) y comparte capturas en PRs.
- Tecnicos: documenta nuevas utilidades o scripts en [EspeTecnicas.md](./EspeTecnicas.md).
