# Tablero de seguimiento · Política Pública de Primera Infancia, Infancia y Adolescencia · Tenjo 2026

Tablero interactivo con el avance, los logros y la población beneficiada de la Política Pública de Primera Infancia, Infancia y Adolescencia del municipio de Tenjo (Cundinamarca), vigencia 2026.

**Alcaldía de Tenjo · Secretaría de Planeación y Desarrollo Territorial**

## Páginas del tablero
- **Resumen ejecutivo:** indicadores clave, medidor de cumplimiento, mapa interactivo de ejes y líneas, estado de las actividades, ejecución por semestre y logros destacados.
- **Avance por eje y línea:** tarjetas por eje, gráfico de líneas estratégicas con detalle de acciones y actividades al hacer clic, comparación por eje y perfil de líneas.
- **Logros:** galería con buscador, filtro por categoría y ficha de detalle.
- **Población beneficiada:** pictograma de cobertura, simulador del supuesto de población, cobertura por curso de vida y atenciones por programa.
- **Explorador de actividades:** tabla con búsqueda, filtros, orden por columna, paginación y ficha de cada actividad.
- **Dependencias y PDT:** gestión por dependencia y metas del Plan de Desarrollo Territorial.

El filtro por eje de la barra superior se aplica a todas las páginas.

## Estructura
- `index.html` · `css/app.css` · `js/app.js`
- `data/actividades.js`: actividades 2026 extraídas de la matriz de seguimiento.

## Fuente
Matriz de seguimiento de la política y su relación con el Plan de Desarrollo Territorial. Corte: noviembre de 2026.

## Créditos
Escudo de Tenjo: SajoR, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Escudo_de_Tenjo.svg), licencia [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/).

## Asistente JUAICO

El tablero incluye a **JUAICO**, un asistente que responde preguntas sobre la política (avance por curso de vida, línea y acción, población beneficiada, logros, dependencias y metas del Plan de Desarrollo). Calcula las respuestas en el navegador con los mismos datos del tablero y no envía información a servidores. Código en `js/juaico.js`.

## Tema oscuro e informes PDF

- **Tema claro u oscuro:** botón en el encabezado; la preferencia se recuerda en el navegador.
- **Informes PDF:** página *Informes PDF* para descargar el informe de avance 2026 de toda la política o de un curso de vida, en versión ejecutiva o completa. El PDF se genera en el navegador (`js/informe.js`, jsPDF).
