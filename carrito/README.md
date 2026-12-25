# Carta web del carrito · Café Dos Castillos

Dirección fija (el QR del carrito apunta aquí, no cambia nunca):
https://sergio-lopez-am.github.io/DOSCASTILLOSCAFE/carrito/

## Cómo cambiar el menú: editar `carta.json`

Todo lo que se ve en la carta sale de `carta.json`. No hay que tocar `index.html` ni el QR.

- **Cambiar un precio:** edita `"precio": 8000` (sin puntos ni signo `$`). Si pones `null`, se muestra `$ —`.
- **Cambiar nombre o descripción:** edita `"nombre"` y `"desc"`.
- **Agregar un producto:** copia un bloque `{ ... }` dentro de `"productos"` de la sección y cambia sus datos (cada `"id"` debe ser único).
- **Quitar un producto:** borra su bloque (cuida las comas entre bloques).
- `"destacado": true` + `"etiqueta"` lo resalta; `"licor": true` agrega la marca +18 y el aviso legal.
- Sabores del granizado: `"sabores" > "opciones"`.
- Fotos de los acompañantes: van en `img/` y se referencian como `"foto": "img/archivo.jpg"`.

Después de guardar el cambio en la rama `main`, GitHub Pages lo publica en 1–2 minutos.
Tip: valida el JSON (por ejemplo en jsonlint.com) antes de guardar; si el archivo queda mal escrito, la página muestra un aviso en lugar de la carta.

## Diseño (dic 2026)
La web usa el mismo diseño de la carta impresa v4: Fraunces + Poppins, fondo papel marfil, tazas vistas desde arriba (`img/t_*.webp`).
`carta.pdf` es la carta impresa liviana para descargar; si cambian precios, hay que regenerarla junto con la carta impresa.
