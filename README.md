# Proyecto final

Se empiexa buscando una base de datos con columnas (20) y filas (50.000) suficientes como para cumplir los requisitos del trabajo a entregar.
Se decide utilizar una base de datos de Global Retail Sales & Customer Ratings Data, obtenida en https://www.kaggle.com/datasets/hanzalamushtaq/50k-global-retail-sales-and-customer-ratings-data. Esta base de datos es un archivo .csv, cumple con los requisitos de filas pero le faltan 5 columnas y trata sobre ventas e-commerce en 6 países del 2023 al 2026. 
Se decide inluir datos globales obtenidos de WorldBank referentes a PIB per cápita, población total, uso de internet y el gasto de consumo final en los hogares. Estos 4 archivos son en formato excel.
Se realiza un primer filtrado del contenido de los archivos en el excel orginal, para elminar columnas que no serán útiles.

Se procede ahora si a un filtado y transormación de los datos más exaustivo para posteiormente poder realizar un join con los 5 dataframe que poseemos. 