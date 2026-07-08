
# Inteligencia de Negocio en E-Commerce: Optimización Operativa, Logística y Financiera (Olist Brasil)

**Desarrollado por:** Juan Manuel Agudo Cruz

##  1. Resumen Ejecutivo y Caso de Negocio
Este proyecto se diseñó como un caso real de consultoría analítica y Business Intelligence aplicado sobre el ecosistema de **Olist**, el marketplace integrador de tiendas independientes más grande de Brasil. La plataforma gestiona operaciones complejas donde confluyen miles de vendedores y una base de clientes con alta distribución geográfica.

### El Reto Estratégico
A pesar de experimentar una tracción comercial sólida en volumen bruto de mercancías (GMV), la dirección general identificó tres fricciones operativas críticas que amenazan la rentabilidad y la retención del consumidor:
1. **Ineficiencia Logística:** Cuellos de botella en la distribución y una desconexión crítica entre los plazos de entrega reales frente a las promesas mostradas en la web para "asegurar" tasas bajas de retraso.
2. **Dependencia Financiera:** Falta de visibilidad sobre cómo impactan las opciones de fraccionamiento de pagos en el ticket medio y el costo financiero de los canales offline.
3. **Concentración del Catálogo (Regla de Pareto):** Falta de visibilidad sobre la diversificación de ingresos de sus 71 categorías de productos y sus pasarelas de pago preferidas.

**Objetivo General:** Construir una solución integral de datos *End-to-End* (Pipeline de ETL, Modelado de Datos Relacional, Análisis Inferencial y Dashboarding Corporativo) para transformar datos transaccionales crudos en decisiones estratégicas que reduzcan costes, optimicen el flete e incluwen el ticket medio[cite: 3].

---

## 📂 2. Estructura del Repositorio y Directorios
El proyecto se ha organizado siguiendo los estándares de la industria para garantizar la modularidad, la limpieza del repositorio y la fácil reproducción del entorno de análisis:

```text
Inteligencia de Negocio en E-Commerce/
├── data/
│   ├── processed/            # Datasets finales optimizados y limpios en formato CSV
│   └── raw/                  # Datasets originales transaccionales crudos (fuente Olist)
├── notebooks/
│   ├── 01_limpieza_y_transformacion..ipynb   # Pipeline de ETL, limpieza y feature engineering
│   └── 02_analisis_descriptivo_estadistico.ipynb # Motor estadístico e inferencial (Pruebas de hipótesis)
├── Dashboard_proyecto_Olist.pbix             # Dashboard interactivo final en Power BI
└── INFORME EJECUTIVO DE CONSULTORÍA_...pdf    # Informe ejecutivo de consultoría estratégica

```

---

##  3. Stack Tecnológico & Arquitectura de la Solución

* **Fase de ETL, Limpieza y Feature Engineering:** Python 3.x (Pandas, NumPy, Pathlib) ejecutado en VS Code de forma limpia con rutas relativas blindadas.


* **Análisis Inferencial y Validación Estadísticas:** Python (SciPy.stats), Matplotlib y Seaborn.


* **Almacenamiento y Carga de Datos:** Estructuras relacionales normalizadas exportadas en formato CSV (omitiendo índices para optimizar la ingesta en BI).


* **Modelado de Datos y Business Intelligence:** Power BI Desktop, utilizando el motor VertiPaQ para compresión en memoria, establecimiento de un Modelo en Estrella y lógica analítica avanzada mediante lenguaje DAX.



---

##  4. Data Pipeline & Linaje del Dato (ETL)

El set de datos original presentaba una estructura relacional fragmentada en múltiples tablas transaccionales. El proceso de ingeniería de datos unificó y estructuró las fuentes primarias en el notebook `notebooks/01_limpieza_y_transformacion..ipynb`:

* **Tabla de Hechos Central (`fact_orders`):** Construida a través de la fusión de pedidos (`olist_orders_dataset`), líneas de artículos (`olist_order_items_dataset`) y métodos de pago (`olist_order_payments_dataset`).


* **Tablas de Dimensiones (`dim_products`, `dim_customers`, `dim_sellers`):** Limpiadas de forma independiente mediante la traducción y mapeo de categorías físicas.



### Hitos de Limpieza y Feature Engineering en Pandas:

1. **Tratamiento del Ciclo de Pedidos:** Se detectó un 0.16% de registros sin fecha de aprobación (`order_approved_at`). Se aplicó una lógica de contingencia empresarial, imputando estos valores con la marca temporal de compra (`order_purchase_timestamp`).


2. **Aseguramiento de Métricas Logísticas:** Se descartaron registros sin fecha de entrega efectiva para garantizar que los promedios de tiempo real y desviaciones logísticas fueran 100% exactos y consistentes. El dataset definitivo consolidó **115,034 filas** estables y libres de nulos en variables críticas.


3. **Feature Engineering de Negocio:** Se calcularon variables métricas clave en días flotantes:


* `tiempo_entrega_real` = $(\text{fecha\_entrega\_cliente} - \text{fecha\_compra})$.


* `tiempo_entrega_estimado` = $(\text{fecha\_estimada\_entrega} - \text{fecha\_compra})$.


* `desviacion_entrega` = $(\text{fecha\_entrega\_cliente} - \text{fecha\_estimada\_entrega})$ donde valores positivos indican retraso directo.





---

##  5. Modelado Relacional (Modelo en Estrella)

Para garantizar la integridad y la velocidad del procesamiento analítico, se evitó la importación de una sola tabla plana desnormalizada. En su lugar, se configuró un **Modelo en Estrella** robusto dentro de Power BI Desktop (`Dashboard_proyecto_Olist.pbix`):

* **Centro:** `fact_orders` (Tabla de hechos transaccional optimizada).


* **Periferia (Dimensiones con relación de 1 a N):** Conexión directa mediante llaves subrogadas limpias hacia `dim_products`, `dim_customers` y `dim_sellers`.



Esta arquitectura permite que las interacciones y filtros por región, año o categoría propaguen sus efectos instantáneamente y de forma unidireccional en las visualizaciones sin generar ambigüedades.

---

##  6. Análisis Descriptivo & Validación Estadística de Hipótesis

A través del notebook `notebooks/02_analisis_descriptivo_estadistico.ipynb` se corrió un motor inferencial en Python para validar estadísticamente las hipótesis clave de negocio:

###  KPIs Macro de Operaciones

* **Facturación Total Comercial (Pasarela):** $19.80M BRL (Monto total incluyendo fletes e intereses)
* **Volumen Total de Pedidos:** 96,475 transacciones
* **Ticket Medio Global:** $171.91 BRL.
* **Plazo Medio de Entrega Real:** 12.48 días.

>  **Insight Macro Crítico:** Al contrastar el volumen de pedidos (96,475) con la base de clientes únicos (96,096), se descubrió que **la tasa de recurrencia en Olist es prácticamente nula (< 1%)**. El modelo actual opera bajo un esquema agresivo de captación constante pero con nula fidelización. El Coste de Adquisición de Cliente (CAC) no se está logrando amortizar debido a un Ciclo de Vida del Cliente (LTV) plano.
> 
> 

### 🚛 Hipótesis Logística 1: ¿La ubicación geográfica del cliente condiciona los tiempos reales de entrega?

* **Metodología:** Prueba ANOVA de una vía tras filtrado de *outliers* logísticos (Top 95% de la muestra).


* **Resultados:** Estadístico $F = 932.50$, $p\text{-valor} < 0.05$.
* **Conclusión:** Se rechaza la hipótesis nula. La geografía del cliente altera drásticamente los tiempos de envío. Existe una polarización severa entre el "Hub eficiente" del Sudeste (São Paulo) con entregas veloces, frente al norte del país (Roraima, Amapá, Amazonas) que sufre plazos promedio de hasta 28 días, actuando como un agujero negro logístico.



### 💳 Hipótesis Financiera 2: ¿El incremento en las cuotas de pago actúa como un motor del ticket medio?

* **Metodología:** Coeficiente de Correlación de Pearson.


* **Resultados:** Coeficiente $r = 0.2741$, $p\text{-valor} < 0.05$.
* **Conclusión:** Existe una correlación positiva estadísticamente significativa. A mayor número de cuotas (*installments*), el valor de la transacción se incrementa. El cliente utiliza el financiamiento como palanca para adquirir productos de mayor valor de ticket.



### 🏷️ Hipótesis Comercial 3: ¿La preferencia del método de pago está condicionada por la categoría del producto?

* **Metodología:** Prueba de Chi-Cuadrado de Independencia.


* **Resultados:** Estadístico $\chi^2 = 668.81$, $p\text{-valor} < 0.05$.
* **Conclusión:** Existe una relación de dependencia estadística absoluta entre la categoría del artículo y la pasarela de pago elegida. Productos tecnológicos de alto ticket dependen masivamente de tarjetas de crédito extendidas, mientras que categorías de consumo cotidiano abren el camino a métodos directos.



---

##  7. Dashboard Ejecutivo y Decisiones Estratégicas
<img width="1348" height="757" alt="Captura de pantalla 2026-07-08 191733" src="https://github.com/user-attachments/assets/06c26511-234c-4cbf-9e27-1e3650e4b483" />




El Dashboard interactivo de Power BI se construyó con un enfoque de alto impacto corporativo, estructurado en tres bloques de control accionable:

### 1. Control de Eficiencia Logística y "Colchón Temporal"

* **Diagnóstico:** Olist infla artificialmente sus expectativas de entrega de cara al cliente prometiendo casi 24 días de espera promedio para asegurar una tasa de retraso baja (7.84%):Esto destruye la conversión en el carrito de compras, ya que los plazos conservadores ahuyentan al cliente.


* **Acción Estratégica:** Sustituir la estimación global fija por promesas de entrega dinámicas basadas en el histórico regional del BI. Reducir la promesa a plazos competitivos en regiones eficientes incrementará de inmediato las ventas por impulso.



### 2. Comportamiento y Optimización de Pasarela de Pagos

* **Diagnóstico:** El uso de tarjeta de crédito domina de forma masiva con un **76.81%** de la facturación, pero el uso del *Boleto Bancario* representa un **19.94%**. El Boleto es un cuello de botella financiero: retrasa la aprobación del pedido entre 24 y 72 horas, congelando stock del vendedor y ralentizando el inicio de la cadena logística.


* **Acción Estratégica:** Incentivar el uso de métodos digitales directos (tarjeta de débito o crédito en 1 cuota) ofreciendo incentivos o pequeños descuentos (ej. 3%), financiados con el ahorro en las costosas pasarelas de intermediación crediticia extendida.



### 3. Desempeño Comercial y Gestión de Catálogo (Ley de Pareto)

* **Diagnóstico:** Validación matemática exacta de la regla del 80/20. Solo **16 categorías de las 71 activas (22.5%) sostienen el 80% de los ingresos totales** de la compañía, lideradas por artículos de Hogar (`bed_bath_table`), Salud/Belleza (`health_beauty`) e Informática (`computers_accessories`).


* **Acción Estratégica:** Detener la dilución homogénea del presupuesto de marketing. Concentrar el 80% del presupuesto de pauta digital y optimización SEO en el "Core" de las 16 categorías reinas. Implementar estrategias de almacenamiento satélite regional para estas categorías principales en los estados críticos del norte para forzar la reducción de los plazos de entrega.



