# Proyecto final

BUSQUEDA BBDD
    Se empieza buscando una base de datos con columnas (20) y filas (50.000) suficientes como para cumplir los requisitos del trabajo a entregar.
    Se decide utilizar una base de datos de Global Retail Sales & Customer Ratings Data, obtenida en https://www.kaggle.com/datasets/hanzalamushtaq/50k-global-retail-sales-and-customer-ratings-data. Esta base de datos es un archivo .csv, cumple con los requisitos de filas pero le faltan 5 columnas y trata sobre ventas e-commerce en 6 países del 2023 al 2026. 
    Se decide inluir datos globales obtenidos de WorldBank referentes a PIB per cápita, población total, uso de internet y el gasto de consumo final en los hogares. Estos 4 archivos son en formato excel.
    Se realiza un primer filtrado del contenido de los archivos en el excel orginal, para visualizar si los datos serán útiles.

FASE LIMPIEZA Y TRANSFORMACIÓN
    Se procede ahora si a un filtado y transormación de los datos más exaustivo para posteiormente poder realizar un join con los 5 dataframe que poseemos. 
        1. Los 4 archivos .xls del Banco Mundial, contenían 3  filas iniciales de encabezados informativos y metadatos antes de la tabla real. Se aplico skiprows= 3 y se seleccionó exclusivamente la primera hoja para leer directamente los registros limpios.
        2. Se verificó la integridad de los datos  comrpobando la ausencia de valores nulos y registros duplicados.
        3. Se transformo la columna Date al formato estándar y y se crearon dos variables derivadas para facilitar el análisis de estacionalidad mensual.
        4. Se creó la columna "Country Code" mapeando los nombres de los 6 países del registro comercial hacia sus códigos internacionales para permitir el cruve relacional.
        5. Se redujeron los más de 260 territorios y agregados regionales de cada Excel a los 6 países objetivo del estudio.
        6. Como los años venían distribuidos horizontalmente en columnas, se utilizo la función .melt() para apilarlos verticalemnte en dos columnas.
        7. Se convirtieron los años a formato entero, se eliminaron las filas sin dato reportado y se extrajo el último registro válido disponible por país para alinear los indicadores con el periodo de ventas.
        8. Merging: se combinaron primero los 4 indicadores del Banco Mundial en una única tabla macroeconómica por país y posteriormente se cruzaron (left join) mediante "Country Code" con el historial transaccional, generando el dataset maestro definitivo de 22 columnas.
        
FASE DE ANÁLISIS
    El presente estudio tiene como objetivo analizar el comportamiento transaccional de una plataforma de comercio electrónico durante el año 2023 a través de 6 mercados internacionales y evaluar si existe relación entre el rendimiento comercial y los indicadores socioeconómicos de cada país obtenidos del Banco Mundial.

    Para el análsis se integraron 5 BBDD heterogéneas:
        · Dataset transaccional con operaciones de venta, demogragía del cliente, detalle de producto, logística, metodo de pago y satisfación.
        · Indicadores Macroeconómicos:
            ·Gasto de consumo final de los hogares
            ·PIB per cápita
            ·Población total
            ·Porcentaje de individuos que usan internet
    
    Hallazgos principales:
        · Concentración del Revenue: La categoria de ELECTRONICS lidera ampliamente la facturación frente a otras categorias con más ventas pero menos margen unitario como BEAUTY.
        · Estacionalidad y Estrategia Promocional: Durante el último trimestre del año se oberva un incremento significativo de los descuentos aplicados (de 0%-15% a 15%-30%), acompañado de un aumento en las cantides adquiridas por pedido.
        ·Impacto en tiempos de entrega: Los tiempos de entrega varian entre 1 y 15 días. Los pedidos entregados en menos de 5 días concentran valoraciones más altas (4,5-5), mientras que los superiores a 12 días penalizan la puntuación media.
        ·Métodos de pago: Tarjetas de crédito y Paypal dominan el volumen en todos los mercados, seguidos de transferencias bancarias y por último los pagos con criptomonedas.
        ·Poder adquisitivo vs. tiquet promedio: aunque países como USA, Alemania o EAU presentan un PIB per cápita y un gasto de consumo por hogar notablemente superior a otros mercados como India o Pakistan, la plataforma mantiene un volumen de transacciones muy competitivo en estos últimos gracias a una alta demanda en tecnología y artículos del hogar.
        ·Penetración de internet y Escala poblacional: La combinación de alta población total y creciente adopción digital en mercados asiaticos compensa el menor PIB per cápita y los posiciona como motores clabe de volumen transaccional.

CONCLUSIONES

Optimización logística: Priorizar acuerdos con operadores locales en los países con mayor tasa de entregas >10 mdáis, ya que reducir el tiempo de tránsito es la palanca más directa para elevar el COSTUMER RATING global.

Política de descuentos segmentada: Dado que los descuentos altos impulsan el volumen de unidades en el Q4, se recomienda aplicar promociones dinámicas en categorías de alta frecuencia (Beauty y Sports) para incentivar la venta cruzada junto con productos de Electronics.

Expansión focalizada: Mantener estrategias de captación masica en mercados de alto volumen poblacional (India y Pakistán) y estrategias  de fidelización y productos premium en mercados de alto PIB per cápita.