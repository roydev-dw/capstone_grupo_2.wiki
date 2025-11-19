# Wiki Frontend – Punto Sabor

## 1. Diseño de interfaz y experiencia de usuario (UX/UI)

### 1.1 Pantallas representativas
- **Inicio de sesión (`src/pages/Login.jsx`)**: formulario de doble columna que combina branding (Logo y tagline) con los campos de autenticación. Soporta feedback inmediato vía `react-hot-toast`.
- **Paneles operativos (`src/pages/Administrador.jsx`, `Supervisor.jsx`, `Vendedor.jsx`)**: cada rol recibe un layout dedicado. `Vendedor.jsx` es la vista más rica: cabecera fija, filtro por categoría, grilla de productos con imágenes, modal de opciones y carrito flotante/panel lateral.
- **Mensajes de acceso restringido (`src/pages/AccesoProhibido.jsx`)**: pantalla minimalista que respeta la identidad visual y evita estados de error en blanco.

### 1.2 Flujo principal del usuario
1. **Autenticación**: el usuario ingresa sus credenciales. La respuesta del backend se normaliza para soportar múltiples formatos y se almacena en `localStorage`.
2. **Selección de sucursal**: `Vendedor.jsx` deriva la sucursal desde el usuario o del caché local (`deriveSucursalIdFromUser`) y sincroniza productos, categorías y carrito con Dexie.
3. **Venta**: el vendedor filtra productos, los selecciona, elige modificadores y arma el pedido. El carrito calcula precios unitarios y totales con IVA.
4. **Cierre / Operaciones**: desde los paneles administrativos se gestionan productos, modificadores y estados.

### 1.3 Principios de diseño aplicados
- **Coherencia visual**: tipografías importadas con `@fontsource`, paleta definida en Tailwind (`bg-primario`, `text-placeholder`, etc.) y componentes reutilizables (TarjetaProducto, BotonTarjeta, Header).
- **Accesibilidad**: se usan etiquetas semánticas (`aria-label`, `role='dialog'`), controles con tamaño adecuado y contrastes fuertes en botones críticos (primario/secundario).
- **Responsive**: Tailwind y CSS grid aseguran adaptabilidad (breakpoints `lg`, `xl`, `2xl`). El carrito muta a modal en mobile para priorizar el contenido principal.
- **Retroalimentación**: loaders (`Cargando productos…`), toasts y estados vacíos guían al usuario sin bloquearlo.

---

## 2. Documentación complementaria

### 2.1 API relevante para el frontend
| Endpoint | Método | Uso en frontend | Descripción resumida |
| --- | --- | --- | --- |
| `POST v1/auth/login/` | POST | `Login.jsx` | Autenticación y obtención de tokens/usuario. |
| `GET v1/productos/?sucursal_id={id}` | GET | `Vendedor.jsx`, `productosRepo.list` | Lista paginada de productos con categoría anidada. |
| `GET v1/productos/{id}/modificadores/?sucursal_id={id}` | GET | `Vendedor.jsx`, `productoModificadoresRepo.list` | Trae modificadores asociados a un producto. |
| `GET v1/categorias/?sucursal_id={id}` | GET | `categoriasRepo.listAll` | Determina las categorías permitidas por sucursal. |
| `POST/PUT/PATCH/DELETE v1/productos/` | CRUD | `PanelProductos`, `productosRepo` | Gestión de productos desde los paneles administrativos. |
| `GET/POST/... v1/modificadores/` | CRUD | `PanelModificadores`, `modificadoresRepo` | Administración de modificadores de empresa. |

Cada repositorio (`src/utils/repo*.js`) normaliza respuestas heterogéneas, maneja cache offline con Dexie y encapsula las llamadas para mantener el resto del UI desacoplado.

### 2.2 Registro de versiones / bitácora
- **Dexie como cache versionado** (`src/utils/db.js`): se migraron tres versiones del esquema incorporando `sucursal_id` y banderas de sincronización.
- **Repositorios**: cada `repo` incluye colas offline (`outbox`) y helpers para “repetir” operaciones pendientes cuando vuelve la conectividad (`productosRepo.syncPending`).
- **Frontend build**: Vite + Tailwind 4 + React 18 (ver `package.json`). Scripts `dev`, `build`, `preview` y `docs` (genera JSDoc para utilidades compartidas).

---

## 3. Aspectos éticos, legales y de seguridad

### 3.1 Consideraciones éticas y legales
- **Protección de datos personales**: se minimiza el almacenamiento local (solo `accessToken`, `currentUser` y el id de sucursal). Toda la información sensible depende del backend, que debe cumplir la Ley 19.628 para tratamiento de datos.
- **Transparencia**: mensajes claros en errores de autenticación y rutas protegidas (`/403`) impiden que un usuario sin rol válido acceda a operaciones administrativas.
- **Uso responsable de IA**: el frontend no incorpora modelos de IA; solo consume APIs disponibles y respeta los datos recibidos.

### 3.2 Seguridad técnica
- **Autenticación**: tokens guardados en `localStorage` y utilizados por `apiFoodTrucks` mediante interceptores (ver `src/utils/api.js`). Se verifica el rol antes de cargar cada vista (`perteneceAEmpresa`, `useCurrentUser`).
- **Cifrado/Canales seguros**: las llamadas se asumen sobre HTTPS (requisito del backend). El frontend valida URLs de imágenes (`resolveImg`) para evitar `mixed-content`.
- **Protección offline**: Dexie almacena solo lo necesario y elimina productos viejos al sincronizar (`bulkDelete`), reduciendo datos residuales.

---

## 4. Conclusiones técnicas y aprendizajes

### 4.1 Principales logros
- **Soporte offline real**: carrito, productos y categorías funcionan aun sin conexión gracias a Dexie y a las colas `outbox`.
- **Modularidad**: componentes pequeños (FiltroCategoria, OpcionesModal, PedidoActual) permiten reusar estilos y lógica.
- **Normalización robusta**: el código maneja múltiples variantes de las respuestas del backend (nombres de campos, estructuras anidadas) para evitar caídas.

### 4.2 Dificultades y soluciones
- **Inconsistencia de datos de API**: se resolvió con helpers (`pickList`, `mapProductFromApi`) que unifican formatos antes de llegar a la UI.
- **Sincronización sucursal/productos**: se añadió `deriveSucursalIdFromUser` y filtros cruzados con `categoriasRepo` para evitar mostrar productos indebidos.
- **Reutilización de opciones/modificadores**: se introdujo un cache en `Vendedor.jsx` que evita llamadas repetidas y persiste los modificadores en IndexedDB.

### 4.3 Posibles mejoras
1. **Internacionalización**: extraer textos a archivos de idioma.
2. **Testing automatizado**: añadir pruebas unitarias (React Testing Library) para componentes críticos y flujos offline.
3. **Medidas de seguridad adicionales**: rotar tokens por `httpOnly cookies` o implementar renovación silenciosa.
4. **Accesibilidad avanzada**: incorporar validadores automáticos (axe) y atajos de teclado en el flujo del vendedor.

---

## 5. Decisiones técnicas y tecnologías aplicadas

### 5.1 Stack y justificación
- **React 18 + Vite**: arranque rápido, HMR y soporte moderno para `hooks`.
- **Tailwind CSS 4**: utilidad responsive declarativa que facilita mantener la identidad visual.
- **Dexie + dexie-react-hooks**: facilita IndexedDB con transacciones declarativas y hooks `useLiveQuery`.
- **React Hook Form + Yup**: formularios performantes y validación declarativa en paneles administrativos.
- **React Hot Toast / React Icons**: feedback inmediato y consistencia visual en iconografía.

### 5.2 Patrones y decisiones clave
- **Patrón Repositorio**: `repoProductos`, `repoModificadores`, `repoCategorias` encapsulan fetch, normalización y cache, aislando la UI de detalles de red.
- **Outbox Pattern**: las operaciones CRUD se guardan en `db.outbox` para reintentos automáticos.
- **Componentes Presentacionales vs. Contenedores**: TarjetaProducto y BotonTarjeta son puramente visuales; páginas como `Vendedor.jsx` manejan estado y efectos.
- **Cálculo derivado con `useMemo`/`useCallback`**: reduce renders y asegura coherencia en totales del carrito.

### 5.3 Buenas prácticas adoptadas
- **Seguridad**: verificación de rol antes de navegar, limpieza de datos cuando falla la sincronización, logs controlados.
- **Mantenibilidad**: nomenclatura consistente en hooks y repos, separación clara entre utilidades y componentes, uso de comentarios breves para secciones complejas.
- **Escalabilidad**: arquitectura basada en sucursales y empresas, filtros reutilizables y normalizadores que permiten soportar nuevos campos sin reescribir el UI.
- **Estilo y linting**: ESLint + hooks plugin; scripts `lint` y `docs` fomentan calidad y documentación.

---

## 6. Referencias de componentes clave

- `src/pages/Vendedor.jsx`: flujo de venta, sincronización Dexie, modal de modificadores, carrito.
- `src/components/vendedor/*`: piezas visuales del módulo de ventas.
- `src/utils/db.js`: definición de IndexedDB y migraciones.
- `src/utils/api.js`: configuración de Axios y manejo de tokens.
- `src/utils/repo*.js`: repositorios para productos, categorías y modificadores.

---

## 7. Próximos pasos sugeridos

1. Integrar esta wiki al repositorio (`/wiki/Frontend.md`) y enlazarla desde el README principal.
2. Añadir diagramas simples (por ejemplo en Excalidraw) para ilustrar el flujo de `Vendedor`.
3. Complementar con capturas de pantalla o embeds de prototipos si están disponibles externamente.