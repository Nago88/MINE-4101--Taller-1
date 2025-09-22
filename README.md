# MINE-4101--Taller-1

Nicolas Gonzalez Ochoa

Desarrollo del taller 1 de la materia ciencia de datos de MINE uniandes

# OBJETIVO

Realizar el análisis de un dataset que contiene información de la demanda hotelera, permitiendo entender el negocio y generar insights.

# 1. ENTENDIMIENTO INCIAL DE LOS DATOS:

El dataset analizado “hotel_bookings_modified.csv” contiene un total de **58,895 registros y 33 variables**.

<img width="186" height="266" alt="image" src="https://github.com/user-attachments/assets/a8d92650-afac-460f-8e76-9efee3f7f590" />

Cada fila corresponde a una reserva, mientras que las columnas representan atributos relacionados con el tipo de hotel, fechasde llegada, duración de la estadía, número de huéspedes, canal de reserva, estado de la reserva, entre otros. Para el entendimiento inicial se seleccionaron cinco atributos clave, por su relevancia en la identificación de patrones de cancelación y ocupación:

- is_canceled: variable objetivo que indica si la reserva fue cancelada (0 = no, 1 = sí).
- lead_time: número de días entre la reserva y la fecha de llegada; útil para analizar la relación entre anticipación y cancelación.
- hotel: distingue entre City Hotel y Resort Hotel, lo que permitecomparar patrones de ocupación según el tipo de hotel.
- stays_in_week_nights: número de noches entre semana, relacionado con la duración de la estadía y su impacto en cancelaciones.
- reservation_status_date: fecha de actualización del estado de la reserva, clave para identificar estacionalidad y posibles asociaciones con periodos de alta demanda o fechas especiales.

# 2. ESTRATEGIA DE ANÁLISIS:

La estrategia de análisis se desarrollará en 2 etapas. En primer lugar, se realizará un proceso de limpieza y preparación de los datos, que incluirá la detección y tratamiento de valores nulos, la conversión de tipos de datos (por ejemplo, fechas y variables categóricas) y la verificación de consistencia en las variables seleccionadas. Este paso garantizará la calidad y fiabilidad del análisis.

En segundo lugar, se llevará a cabo un análisis exploratorio de datos (EDA), aplicando tanto estadísticos descriptivos como visualizaciones univariadas y bivariadas. El objetivo será identificar patrones y relaciones entre las variables seleccionadas y la cancelación de reservas. Por ejemplo, se evaluará cómo el `lead_time` y el `hotel` influyen en la tasa de cancelación, cómo se comporta la duración de la estadía (`stays_in_week_nights`) y si existen tendencias de cancelación ligadas a estacionalidad o fechas específicas (`reservation_status_date`).

# 3. Desarrollo de la estrategia

## 3.1 Preprocesamiento de datos
Se aplicaron transformaciones iniciales para garantizar la consistencia del dataset:  

- **Manejo de valores nulos**:  
  - Se imputaron en `children`, `babies` y `required_car_parking_spaces` con valor 0.  
  - Se imputaron en `agent` y `company` con valor 0 (reservas sin asignación identificada).  
  - Los valores faltantes en `country` se reemplazaron por la etiqueta `"UNK"` (unknown).  

- **Conversión de tipos**:  
  - `arrival_date_year` se transformó a tipo entero `Int64` (entero que admite valores nulos).  
  - `reservation_status_date` se convirtió a tipo `datetime` para facilitar el análisis temporal.  
  - Variables categóricas como `hotel`, `meal`, `market_segment`, `distribution_channel`, entre otras, se transformaron al tipo `category`.  

Estas acciones mejoraron la calidad del dataset y permitieron realizar análisis descriptivos y visualizaciones sin pérdida de información.

---

## 3.2 Análisis exploratorio (EDA)

A continuación, se presentan los principales resultados gráficos obtenidos en la etapa exploratoria:  

**Distribución de _lead_time_ según cancelación**  
Las reservas con mayor anticipación presentan una mayor proporción de cancelaciones, mientras que las reservas de último minuto tienden a concretarse.  
![Distribución de lead_time por cancelación](figs/lead_time_por_cancelacion.png)

**Tasa de cancelación por tipo de hotel**  
Se observa que el *City Hotel* presenta una mayor tasa de cancelación en comparación con el *Resort Hotel*.  

**Tasa de cancelación según noches entre semana**  
Las estadías muy cortas (1–2 noches) muestran menor proporción de cancelaciones, mientras que estadías más largas tienden a ser menos estables.  

**Tasa de cancelación por mes (estacionalidad)**  
Se identifican picos de cancelación en determinados meses, lo cual sugiere la presencia de patrones estacionales vinculados a periodos de vacaciones o alta demanda.  

**Tasa de cancelación por tipo de habitación** 
El tipo de habitación E, F, C tienen tasas de cancelacion muy bajas

---

## 3.3 Insights principales

- Las reservas realizadas con mucha antelación (lead_time alto) tienen una mayor probabilidad de cancelarse.  
- El City Hotel concentra más cancelaciones que el Resort Hotel, posiblemente asociado a clientes de negocios con agendas más cambiantes.  
- La duración de la estadía influye: estadías más largas tienden a ser más susceptibles de cancelación.  
- Existen patrones de estacionalidad, con meses de mayor riesgo de cancelación, lo cual abre la puerta a estrategias diferenciadas según temporada.
- El tipo de habitación influye en la probabilidad de cancelación.  

# 4. Resultados y conclusiones

El análisis exploratorio del dataset de reservas hoteleras permitió identificar patrones relevantes asociados a la cancelación de reservas y a la optimización de la ocupación. Los principales resultados se resumen a continuación:

- Lead time y cancelación: se comprobó que las reservas realizadas con mayor anticipación tienen una probabilidad significativamente más alta de ser canceladas. Esto indica que las políticas de cancelación y la gestión de reservas deben diferenciarse según la anticipación con la que se realizan.  

- Tipo de hotel: el City Hotel presenta una tasa de cancelación superior al Resort Hotel. Esto puede deberse a la naturaleza de los clientes: en hoteles urbanos predominan viajes de negocios y agendas más cambiantes, mientras que en los resorts predominan viajes de ocio con mayor planificación.  

- Duración de la estadía: las estadías cortas (1–2 noches) tienden a concretarse con mayor frecuencia, mientras que las estadías largas presentan mayor tasa de cancelación. Este hallazgo es relevante para definir políticas diferenciadas de precios y penalizaciones.  

- Estacionalidad: existen meses con picos de cancelación, lo que sugiere una fuerte influencia de la estacionalidad. Identificar estos periodos permite implementar estrategias de mitigación específicas, como incentivos de permanencia o ajustes de política de cancelación en temporada alta.

- Tipo de habitación: Las habitaciones B, A, G, H y P tienen un porcentaje de cancelacion mayor al 40% lo que indica que son mas inestables. 

---

## Conclusiones generales

- Las cancelaciones no son aleatorias: están asociadas a factores de anticipación, duración, tipo de hotel, tipo de habitación y estacionalidad.  
- Un enfoque de gestión segmentado es clave: aplicar las mismas políticas a todos los clientes no es eficiente.  
- La analítica de datos ofrece un soporte objetivo para la toma de decisiones en el sector hotelero, ayudando a mejorar la ocupación y a reducir las pérdidas económicas por cancelaciones.  

---

## Recomendaciones

1. Políticas diferenciadas de cancelación:  
   - Más estrictas para reservas con lead time muy alto, tipo de habitacion P, B, A, G, H.  
   - Más flexibles para reservas de último minuto y tipos de habitacion E, F, C, D.  

2. Gestión por tipo de hotel:  
   - En *City Hotel*, implementar estrategias de fidelización para viajeros frecuentes y corporativos.  
   - En *Resort Hotel*, mantener beneficios por planificación anticipada.  

3. Incentivos según duración de estadía:  
   - Bonificaciones o descuentos en estadías largas para reducir cancelaciones.  

4. Planificación estacional:  
   - Refuerzo de estrategias comerciales y de marketing en los meses con picos de cancelación detectados.  



