# Diseno de Interfaz y Experiencia de Usuario

![UI](https://img.shields.io/badge/guia-touch--first-ffb347?style=flat-square) ![Accesibilidad](https://img.shields.io/badge/contraste-AA%20target-7b8c5b?style=flat-square)

> Diseno para operar rapido bajo presion: claridad, tamano tactil y feedback inmediato.

## Identidad visual
### Paleta
| Uso | Color | Hex |
| --- | --- | --- |
| Primario (CTA) | Caramelo | `#c1904d` |
| Exito/Estados | Verde oliva | `#7b8c5b` |
| Fondo | Blanco hueso | `#faf9f6` |
| Texto | Gris oscuro | `#333333` |

### Tipografia
- Titulos: **Luckiest Guy** para dar caracter.
- Texto y UI: **Poppins** para legibilidad en tamanos pequenos.

## Principios de diseno UX
- **Touch-first**: objetivos tactiles >= 44px y espaciados amplios para evitar toques accidentales.
- **Feedback inmediato**: cambios de estado al click y toasts con `react-hot-toast` en procesos largos.
- **Claridad**: alto contraste, jerarquia visual simple y estados de carga visibles.
- **Consistencia**: biblioteca de componentes reutilizables (tarjetas, modales, botones con variantes).

## Accesibilidad y errores comunes
- No dependas solo del color para comunicar estados; refuerza con texto.
- Asegura enfoque visible y orden logico de tabulacion.
- En modo offline, muestra estado y tiempo de ultima sincronizacion.

## Checklist visual rapida
- [ ] Botones primarios usan `#c1904d` y contraste AA sobre el fondo.
- [ ] Tipografias cargadas y fallbacks definidos.
- [ ] Areas tactiles y espaciados cumplen 44px minimos.
- [ ] Toasts informan exito/error/sync sin bloquear la vista.
