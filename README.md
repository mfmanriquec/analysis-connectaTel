# ConnectaTel: Análisis de uso de servicios móviles

## Objetivo del proyecto

ConnectaTel es una empresa de telecomunicaciones con operaciones en México y Colombia. Este proyecto analiza cómo los clientes usan realmente los servicios móviles (llamadas y mensajes) para:

- Identificar patrones de uso y segmentos de clientes con necesidades diferenciadas.
- Detectar comportamientos atípicos (posible fraude o errores de registro).
- Entender cómo varía el uso según la edad y el tipo de plan.
- Generar insights para optimizar la oferta comercial y mejorar la experiencia del usuario.

### Preguntas del negocio

- ¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
- ¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro?
- ¿Cómo varía el uso según la edad y el tipo de plan contratado?
- ¿Qué patrones pueden ayudar a diseñar mejores planes y mejorar la satisfacción del cliente?

## Datasets utilizados

| Archivo | Descripción |
|---------|-------------|
| `plans.csv` | Planes actuales: precio, minutos incluidos, GB incluidos y costo por extra. |
| `users_latam.csv` | Información de clientes: edad, ciudad, fecha de registro y plan contratado. |
| `usage.csv` | Detalle de uso real: llamadas (duración) y mensajes (longitud). |

> Los archivos de datos deben estar en la carpeta `datasets/` (o en la ruta que use el notebook).

## Etapas del análisis

1. **Carga y exploración inicial** de las tres fuentes de datos.
2. **Limpieza y validación:**
   - Conversión de fechas con `pd.to_datetime(errors="coerce")`.
   - Reemplazo de valores sentinel (`-999` en `age`, `"?"` en `city`) por valores faltantes.
   - Detección de fechas fuera de rango (año 2026, cuando el análisis llega hasta 2024) y conversión a `NaT`.
   - Revisión de nulos en `duration` y `length`: dependen de `type` (MAR), por lo que se dejan como nulos.
3. **Integración de datos:** agregación de `usage` por usuario (`cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`) y unión con `users`; los usuarios sin registros de uso se rellenan con 0.
4. **Resumen estadístico** de variables numéricas y distribución porcentual de `plan`.
5. **Visualización:** histogramas por plan y boxplots de cada variable numérica.
6. **Detección de outliers** con el método IQR y decisión de mantenerlos por ser valores plausibles.
7. **Segmentación:** creación de `grupo_uso` (Bajo uso, Uso medio, Alto uso) y `grupo_edad`, con gráficos de cada segmento.
8. **Insights ejecutivos y recomendaciones** para el negocio.

## Cómo ejecutar el notebook

1. Abre el notebook en [Google Colab](https://colab.research.google.com) (`File > Upload notebook` o desde GitHub).
2. Sube `plans.csv`, `users_latam.csv` y `usage.csv` al entorno y ajusta las rutas si es necesario.
3. Ejecuta todas las celdas en orden: `Runtime > Run all`.

## Guía de reproducción

1. Clona o descarga el repositorio.
2. Coloca los tres CSV en la carpeta `datasets/`.
3. Instala las dependencias: `pip install pandas numpy matplotlib seaborn jupyter`.
4. Ejecuta el notebook de principio a fin.

## Estructura del repositorio

```
├── README.md
├── notebook.ipynb
└── datasets/
```

## Tecnologías

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook.
