# Guia Tecnica y de Desarrollo

![Entorno](https://img.shields.io/badge/node-18%2B-333?style=flat-square) ![Build](https://img.shields.io/badge/build-vite-ffb347?style=flat-square) ![CI](https://img.shields.io/badge/lint-eslint-7b8c5b?style=flat-square)

> Referencia rapida para estructura, patrones y comandos de desarrollo.

## Arquitectura del proyecto
```text
src/
  components/        # UI reutilizable (atomic design)
  pages/             # Vistas por rol y ruta
  hooks/             # Estado y efectos compartidos
  utils/             # Repositorios, clientes API y helpers
    syncManager.js
    offlineQueue.js
  assets/            # Imagenes y estilos globales
```

## Patrones de diseno
- **Repositorio**: los componentes piden datos a repos y no tocan Dexie ni fetch directo.
- **Custom hooks**: encapsulan sesion, formularios y efectos de red.
- **Rutas protegidas**: middleware de UI que valida rol antes de renderizar.

## Comandos de desarrollo
```bash
npm install
npm run dev         # servidor con HMR
npm run build       # build optimizado en dist/
npm run lint        # reglas de estilo y calidad
```

## Checklist antes de desplegar
- [ ] `npm run build` sin errores y artefactos en `dist/`.
- [ ] Variables de entorno para produccion definidas.
- [ ] Redireccion de rutas al `index.html` configurada en el servidor.
- [ ] Verificado modo offline y reintento de sincronizacion en entorno de staging.
