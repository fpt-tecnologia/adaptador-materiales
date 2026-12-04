# Adaptador de materiales de campaña

Página web (un solo `index.html`, sin servidor) para adaptar un arte de campaña a todas las medidas que pide el Excel de especificaciones de medios (OOH, DOOH, columnas, pantallas).

## Cómo se usa
1. Abre la página y sube el Excel de especificaciones (`.xlsx`).
2. Sube las capas del arte maestro por separado (fondo, imagen principal, logo) y escribe los textos (titular, promoción, legal).
3. Revisa las pruebas: cada una respeta la proporción real del sitio. Haz clic en una para mover o redimensionar sus elementos.
4. Genera el ZIP: una carpeta por hoja del Excel, cada archivo nombrado por sitio, más un `reporte.csv`.

Todo se procesa en el navegador; ningún archivo sale de la computadora.

## Excel
- `excel-demo-adaptador-materiales.xlsx` es un ejemplo listo para probar.
- Columnas: ID, Medio, Formato, **Ancho**, **Alto**, **Unidad** (px, m o cm), DPI, Tipo de archivo, Peso máx (MB), Club, Plaza, Ubicación, Vigencia, Nombre de archivo, Observaciones.
- También lee el formato actual de Initiative (No. Sitio, base/altura, PIXELES).

## Reglas de exportación
- Medidas en metros: 30 dpi tamaño real por defecto; si un lado pasa de 16,000 px se reduce la resolución y queda anotado en el reporte.
- Si hay peso máximo (columna o texto "2MB" en specs), el JPG baja de calidad hasta cumplirlo.

Creado por Jair Betancourt.
