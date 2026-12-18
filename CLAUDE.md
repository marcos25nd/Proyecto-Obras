# Gestor de obra

Programa de presupuestos y control de obra, similar a Presto. Usuario: gestor de obras con empresas españolas y alemanas. Idiomas de la interfaz: español y alemán.

## Arquitectura
- Un único archivo: `index.html` (HTML, CSS y JavaScript, sin compilar). Pensado para GitHub Pages y para abrirlo desde un archivo local.
- Librerías externas, solo por CDN (cdnjs): jsPDF 2.5.1 y jspdf-autotable 3.8.2.
- Datos en el objeto `S`, guardado en `localStorage` con la clave `obra`. El idioma, con la clave `lang`.
- La interfaz se redibuja entera con `draw()`. Los campos usan `data-p="ruta.al.dato"` y un único manejador `change` los escribe en `S`.
- Los botones usan `data-a="accion arg1 arg2"` y un único manejador `click`.
- **Idiomas:** `index.html` contiene dos bloques `<script type="text/plain">` (`es` y `de`). El de alemán se generó traduciendo el de español con una lista de sustituciones. Un cambio de código debe hacerse en los dos bloques. Conviene sustituir esto por un único código con un diccionario de textos (i18n).
- Si existe `window.claude` (versión alojada en claude.ai) se usa su API de descargas. Si no, se descarga con un enlace `<a download>`.

## Modelo de datos (resumen)
- `S`: nombre, txt, gg, bi, iva, logo (PNG en base64), doc (emisor, receptor, número y fecha, certificación), caps, fac, of, col.
- Capítulo: `{c, t, txt, ini, dur, p:[partidas]}`.
- Partida: `{id, c, u, t, txt, pr, cert, cm, x, med, des}`. `med` y `cm` son líneas `[comentario, uds, largo, ancho, alto, descripción]`. `des` son recursos `[tipo, nombre, ud, rendimiento, precio, descripción]`.
- Facturas `S.fac` (con líneas por partida), ofertas `S.of` (precios por id de partida, descuento general y por partida) y columnas propias `S.col`.

## Funciones existentes
Presupuesto, Certificación (a origen, con mediciones propias), Facturas con reparto por partidas, Comparativo de ofertas con baja, Planificación, Recursos, Resumen, Documento (datos fiscales, logo, cuatro PDF con numeración de páginas), exportación BC3 y CSV, copia de seguridad en JSON.

## Pendiente o ideas
- Importar BC3 (FIEBDC-3). Intercambio en formato GAEB para Alemania.
- Certificaciones mensuales numeradas (anterior, actual y a origen).
- Adjuntar PDF o fotos a las facturas.
- Exportar a CSV las facturas, el comparativo y las columnas propias.
- Revisión de la traducción alemana por una persona nativa.
- Versión con servidor y usuarios, para trabajar en equipo.

## Avisos
- No se ha probado en navegador de forma automática. Antes de dar nada por bueno, abrir `index.html` y recorrer todas las pestañas.
- El IVA se guarda en cada obra (21 % por defecto). En Alemania suele ser 19 %.
