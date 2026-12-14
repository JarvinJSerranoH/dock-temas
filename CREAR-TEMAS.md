# Crear y compartir temas del dock

Un tema es una carpeta con un `theme.toml` (y, si quieres, sus imágenes). Se empaqueta como **`.docktema`** (un ZIP) para
instalarlo con doble clic o desde *Ajustes > Apariencia > Instalar tema desde archivo…*.

## 1. La carpeta del tema

```
mi-tema/
  theme.toml      (obligatorio)
  vista.png       (opcional: la vista previa de la galería, hasta ~360 px de ancho)
  fondo.png       (las imágenes que nombre theme.toml)
  README.md       (opcional)
  LICENSE.txt     (opcional)
```

Para probarlo sin empaquetar: copia la carpeta a `%APPDATA%\Dock\temas\<nombre>\` y pon `tema = "<nombre>"` en
`config.toml` (o elígelo en Ajustes). El dock recarga solo.

## 2. `theme.toml`

Todo es opcional: lo que falte sale del tema oscuro. Un valor no válido hace que el tema no se aplique (el dock usa el de
Windows y anota el motivo). Los colores son `#RRGGBB` o `#RRGGBBAA`.

| Clave | Tipo / rango | Qué hace |
|---|---|---|
| `tinte` | color | Color de la barra |
| `transparencia` (o `alfa_tinte`) | 0–1 | Opacidad del tinte |
| `transparencia_rango` | `[mín, máx]` 0–1 | Rango de opacidad en el que se reparte el deslizador del usuario |
| `desenfoque`, `sin_desenfoque` | bool | Pide el fondo desenfocado / no admite el desenfoque |
| `alfa_sobre_desenfoque` | 0–1 | Opacidad del tinte cuando hay desenfoque |
| `radio` | 0–64 | Esquinas de la barra (DIP) |
| `sombra` | 0–1 | Opacidad de la sombra |
| `sombra_color`, `sombra_centrada` | color, bool | Color y si rodea la barra por igual |
| `sombra_difusion` | 1–24 | Difusión de la sombra |
| `sombra_contacto` | 0–1 | Sombra corta de contacto |
| `marco_borde` | lista de 1–4 colores | Borde de la barra (varios = degradado) |
| `marco_grosor`, `marco_brillo`, `marco_brillo_alto` | 0–8, 0–1, 0–64 | Grosor del borde, brillo blanco de arriba y su alto |
| `indicador`, `indicador_normal`, `indicador_atencion` | color | Punto de la app activa, de las abiertas y de «pide atención» |
| `indicador_activo_acento` | bool | El punto activo usa el color de énfasis de Windows |
| `indicador_degradado` | lista de 2–4 colores | Degradado de los puntos a lo largo de la barra |
| `indicador_tamano`, `indicador_activo_tamano` | `[ancho, alto]` | Tamaño de los puntos (a 48 DIP) |
| `indicador_halo` | 0–16 | Resplandor de los puntos |
| `indicador_interior` | bool | Puntos dentro de la barra |
| `base_activa`, `base_activa_margen` | color, 0–16 | Placa bajo el icono de la app activa |
| `etiqueta_fondo`, `etiqueta_texto` | color | Etiquetas de los iconos |
| `separador`, `separador_brillo`, `separador_grosor` | color, color, 0,5–6 | Separadores |
| `resplandor_hover`, `resplandor_tamano` | color, 1–3 | Resplandor del icono bajo el ratón |
| `launchpad_tinte` | color | Cristal del Launchpad y de Spotlight |
| `reflejos`, `reflejos_arriba`, `reflejo_alto`, `reflejo_opacidad` | bool, bool, 0,05–1, 0–1 | Reflejo de los iconos |
| `[fondo_imagen]`, `[fondo_plano]`, `[fondo_arriba]` | tabla | Imagen de fondo en nueve trozos (abajo / laterales / arriba) |

Una imagen de fondo lleva `archivo` (un PNG de la misma carpeta, sin rutas), `margen = [izq, arriba, der, abajo]` (px de la
imagen), `fuera = [...]` (lo que sobresale; se recorta) y `resolucion` (1–4, p. ej. 2 si está dibujada al doble). Ejemplos
completos: `crates/dock-config/skins/estante/` y `galeria/temas/aero/`.

### Metadatos: `[info]`

Opcional, al final del archivo. Todas las claves son texto; las desconocidas se ignoran.

```toml
[info]
nombre = "Mi tema"
autor = "Tu nombre"
version = "1.0"
descripcion = "Una línea sobre cómo se ve."
sitio = "https://ejemplo.com"
```

`nombre` da el identificador de la carpeta de instalación (minúsculas, sin acentos, solo letras, cifras y guiones; si choca
con un tema integrado se añade `-2`). Sin `[info]` se usa el nombre del archivo.

### Vista previa: `vista.png`

Una captura de la barra con tu tema, recortada y de **hasta 360 px de ancho** (PNG). La enseñan la tarjeta de instalación
y la galería. Sin ella se dibuja un mini-dock con los colores del tema.

## 3. Empaquetar

```
python tools/empaquetar-tema.py galeria/temas/mi-tema galeria/paquetes/mi-tema.docktema
python tools/empaquetar-tema.py --comprobar galeria/paquetes/mi-tema.docktema
```

El script valida las mismas reglas que el instalador de dock-settings:

- `theme.toml` en la raíz y TOML válido; las imágenes que nombra, dentro del paquete.
- Solo `.toml`, `.png`, `.txt` y `.md`; **sin carpetas ni rutas** en los nombres.
- Como mucho 64 archivos, 8 MB cada uno y 20 MB en total; todo PNG empieza por la firma PNG.

## 4. Probar la instalación

Doble clic en el `.docktema` (o *Instalar tema desde archivo…*): sale una tarjeta con la vista previa, el nombre, el autor,
la versión y la descripción. *Instalar* lo copia a `%APPDATA%\Dock\temas\<id>\`; si ya existía, pide confirmar el reemplazo.
Después, *Usar ahora*.

## 5. Enviarlo a la galería

Haz un *pull request* a https://github.com/JarvinJSerranoH/dock-temas con la carpeta del tema en `temas/<id>/` (con `[info]` y `vista.png`), su paquete en `paquetes/<id>.docktema` (generado con `tools/empaquetar-tema.py`) y su entrada en `temas.json`. Al aceptarse, aparece en la galería: https://jarvinjserranoh.github.io/dock-temas/
