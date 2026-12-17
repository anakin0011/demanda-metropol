# Demanda de pasajeros — La Nueva Metropol S.A.

Proyecto final del curso *Data Analysis con Python*.

## Rol y objetivo

**Rol:** Analista interna de La Nueva Metropol S.A. (empresa de colectivos del AMBA: líneas 65, 151, 194, 195, 228A y 365), presentando a la Gerencia de Operaciones.

**Objetivo:** Ajustar la oferta de colectivos a la demanda real, evitando unidades vacías y pasajeros sin servicio.

**Pregunta:** ¿Cómo varía la demanda de pasajeros de nuestras líneas según el día y el mes, qué líneas necesitan refuerzo, y cómo evolucionó entre 2025 y 2026 frente al resto de los colectivos del AMBA?

## Datos utilizados

**Fuente:** "SUBE – Cantidad de transacciones (usos) por fecha", Secretaría de Transporte de la Nación.
https://datos.gob.ar/dataset/sube-cantidad-de-transacciones-usos-por-fecha
Licencia: CC BY 4.0

- **Período:** 1/1/2025 al 13/12/2026
- **Registros:** 1.118.306 filas de todo el país → 3.880 de La Nueva Metropol (cada fila = una línea de colectivo en un día)
- **Variables principales:** fecha, empresa, línea, tipo de transporte, zona (AMBA), cantidad de usos

## Metodología

1. **Obtención de datos:** bajé los usos de SUBE de 2025 y 2026 de datos.gob.ar.
2. **Limpieza** (notebook 01):
   - Me quedé solo con las 6 líneas de La Nueva Metropol.
   - Junté la línea 65, que aparecía con dos nombres distintos.
   - Revisé los días que faltaban.
   - Saqué 2 días en los que los datos venían con errores.
3. **Análisis** (notebook 02): miré los pasajeros por línea, por día de la semana y por mes.
4. **Comparación:** comparé 2025 con 2026, contra el resto de los colectivos del AMBA. Usé las mismas líneas y las mismas fechas en los dos años.

## KPIs

| KPI | Valor | Qué mide | Por qué importa |
|---|---|---|---|
| Participación de la 365 | 49% (67,6% con la 151) | Qué parte de los pasajeros lleva cada línea | Muestra qué líneas no pueden quedarse sin colectivos |
| Variación 2026 vs 2025 | −9,7% (resto del AMBA: −12,7%) | Cuánto cambiaron los pasajeros de un año al otro | Indica si la baja es nuestra o de todos los colectivos |
| Fin de semana vs día de semana | Sábado 65%, domingo 38% | Cuántos pasajeros viajan el fin de semana comparado con un día hábil | Ayuda a decidir cuántos colectivos poner cada día |

## Hallazgos

1. **La demanda está concentrada en 2 líneas.** La 365 lleva el 49% de los pasajeros y, con la 151, suman el 67,6%. Son las líneas que no pueden quedarse sin colectivos.
2. **El fin de semana viaja mucha menos gente.** El sábado viaja el 65% de un día de semana y el domingo, el 38%. Los lunes más bajos fueron feriados. La demanda depende del trabajo y del estudio.
3. **En 2026 viajó menos gente en todo el AMBA, y nosotros caímos menos.** La Nueva Metropol bajó 9,7% y el resto de los colectivos, 12,7%. La baja no es un problema de nuestras líneas.

## Conclusiones y recomendaciones

1. Proteger la 365 y la 151, con unidades y choferes de reserva.
2. Poner menos colectivos los fines de semana y feriados, sobre todo el domingo.
3. Planificar 2027 con la demanda real de 2026, que es más baja, y seguirla mes a mes.
4. Revisar la línea 228A, que perdió más de la mitad de sus pasajeros desde mayo de 2025.

## Limitaciones

- Los datos cuentan usos de SUBE, no pasajeros a bordo: no muestran cuán lleno va cada colectivo ni en qué horario.
- No hay datos de la oferta (cuántos colectivos salen por línea).
- La 151 no está en todo 2025, por eso quedó afuera de la comparación entre años.
- Faltan algunos días (líneas 195 y 228A) y se excluyeron 2 días con errores. 2026 llega hasta el 13/12.
- Los datos muestran qué pasó, pero no por qué (tarifas, economía, clima).

## Cómo correr el proyecto

1. Cloná el repositorio:
   ```
   git clone https://github.com/anakin0011/demanda-metropol.git
   cd demanda-metropol
   ```
2. Instalá las librerías:
   ```
   pip install pandas numpy matplotlib jupyter
   ```
3. Descargá los datos (los CSV no se suben al repo por su tamaño) y guardalos en `data/raw/` con estos nombres:
   - `dat-ab-usos-2025.csv` y `dat-ab-usos-2026.csv` (usos SUBE por fecha, de la fuente de arriba)
   - `usuarios_amba.csv` (total de usuarios SUBE por día en el AMBA, para el notebook 03)
4. Corré los notebooks en orden: `01_limpieza.ipynb` → `02_analisis.ipynb` → `03_cruce_usuarios.ipynb`.
