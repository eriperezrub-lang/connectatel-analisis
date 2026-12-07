# connectatel-analisis

# ConnectaTel: análisis de uso y segmentación de clientes (2024)

## Objetivo

Analizar el comportamiento de uso de los clientes de ConnectaTel durante 2024 (mensajes, llamadas y minutos de llamada), segmentarlos por nivel de uso y edad, detectar valores extremos y evaluar si la oferta actual de planes (Básico y Premium) se ajusta al consumo real. El resultado es un informe con hallazgos y recomendaciones para el negocio.

## Datasets

Los datos provienen de tres archivos CSV:

| Archivo | Contenido |
|---|---|
| `plans.csv` | Catálogo de planes: precio mensual, mensajes, minutos y GB incluidos, y tarifas por excedente. |
| `users_latam.csv` | Un registro por cliente: datos personales, ciudad, plan, fecha de registro y fecha de baja (churn). |
| `usage.csv` | Un registro por actividad: tipo (`call` o `text`), fecha, duración (solo llamadas) y longitud (solo mensajes). |

Las tablas se relacionan por `user_id`. El análisis usa 4,000 clientes y 40,000 registros de uso.

## Etapas del análisis

1. **Carga e inspección:** lectura de los tres archivos, revisión de tipos de datos, valores nulos y categorías únicas.
2. **Limpieza:** conversión de fechas, reemplazo del valor centinela `-999` en `age` por la mediana, tratamiento de `"?"` en `city` como nulo y marcado de fechas futuras en `reg_date` como nulas.
3. **Diagnóstico de nulos:** comprobación de si los nulos de `duration` y `length` dependen del tipo de registro.
4. **Agregación por cliente:** conteo de mensajes y llamadas, y suma de minutos de llamada por `user_id`, unido a `users` con left join.
5. **Estadística descriptiva:** resumen de medias, medianas, cuartiles y máximos por variable.
6. **Segmentación:** clasificación por nivel de uso (Bajo, Medio y Alto uso) y por grupo de edad.
7. **Valores extremos:** boxplots y cálculo de límites con el método IQR para mensajes, llamadas y minutos.
8. **Análisis ejecutivo:** síntesis de problemas de datos, segmentos, oferta de planes y recomendaciones.

## Cómo ejecutar el notebook

### Opción A: Google Colab (recomendada)

1. Abre el notebook en Colab: [ConnectaTel en Google Colab](https://colab.research.google.com/drive/1xpubuGoTyBJVsVBpTia3GQM6Ii6-9I6R)
2. Sube los tres archivos CSV al panel de archivos de Colab (icono de carpeta a la izquierda), o móntalos desde Google Drive:

   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```

3. Ajusta las rutas de lectura en la celda de carga si los archivos no están en la raíz. Por ejemplo:

   ```python
   plans = pd.read_csv('/content/plans.csv')
   users = pd.read_csv('/content/users_latam.csv')
   usage = pd.read_csv('/content/usage.csv')
   ```

4. Ejecuta las celdas en orden de arriba hacia abajo: Colab conserva el estado entre celdas, y varias variables dependen de pasos anteriores.

### Opción B: Jupyter local

1. Clona el repositorio y entra a la carpeta del proyecto:

   ```bash
   git clone https://github.com/eriperezrub-lang/connectatel-analisis.git
   cd connectatel-analisis
   ```

2. Instala las dependencias:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Coloca los CSV en la carpeta `data/` del repositorio, o ajusta las rutas en el notebook.
4. Abre Jupyter y ejecuta el notebook `S7 Version-Estudiante-Project-ConnectaTel.ipynb` en orden.

## Guía de reproducción

1. Verifica que los tres CSV tengan los nombres exactos: `plans.csv`, `users_latam.csv` y `usage.csv`.
2. Ejecuta las celdas en orden, sin saltar ninguna.
3. Confirma estos valores de control:
   - `users` tiene 4,000 filas y `usage` tiene 40,000.
   - Tras la imputación, la media de `age` es 48.14 y la mediana es 48.
   - `usage_agg` tiene 3,999 usuarios con actividad.
4. Si los valores no coinciden, revisa primero la carga de archivos y el orden de ejecución.

## Notas

- El valor -999 de `age` se estimó en unos 55 clientes a partir del cambio en la media. Para confirmar el conteo exacto, ejecuta `(users["age"] == -999).sum()` antes de la imputación.
- Los conteos de segmentos del informe son aproximados, leídos de los gráficos. Se pueden reemplazar por los valores exactos de `value_counts()`.
- No hay datos de facturación, por lo que el valor económico de cada segmento es una hipótesis.
- Los CSV originales se descargan desde los enlaces de la página del proyecto. Si no están en el repositorio, descárgalos desde ahí antes de ejecutar el notebook.
