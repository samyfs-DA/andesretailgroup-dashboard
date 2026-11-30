# **Dashboard de desempeño comercial**

Andes Retail Group empresa de retail con operaciones en Perú, Chile y Colombia.

La empresa comercializa productos en cuatro categorías:

* 🖥️ Electrónica
* 👕 Ropa
* ⚽ Deportes
* 🏠 Hogar

## Dashboard de desempeño comercial 2024–2025

<img width="48" height="48" alt="powerbi" title="Power BI" src="https://github.com/user-attachments/assets/74d90ceb-dba4-44ab-a5b4-4d687216252b" /> <img width="48" height="48" alt="tableau" title="Tableau" src="https://github.com/user-attachments/assets/81adb73b-2739-4d1c-a0c9-e6eaadcf45de" />

## **Objetivo**

Brindar a la dirección ejecutiva un dashboard interactivo que permita entender el desempeño comercial de los años 2024–2025.

## **🔄 Flujo general del proyecto**

| Paso |	Acción |	Resultado para el negocio |
| --- | --- | --- |
|1. Conexión y exploración |	Importar el dataset y revisar tipos de datos, columnas y métricas clave. |	Comprensión inicial del negocio y estructura del dataset. |
|2. Preparación de datos |	Validar tipos, crear columnas necesarias, revisar consistencia. |	Dataset limpio y listo para análisis. |
| 3. Aplicar principios de diseño visual |	Definir layout, jerarquía visual, colores y estructura antes de crear visualizaciones. |	Dashboard claro y profesional. |
| 4. Crear visualizaciones efectivas | Diseñar dos vistas: Vista General (overview) y Vista Detalle (análisis específico). |	Visión ejecutiva + análisis profundo. |
| 5. Filtros e interacciones |	Implementar filtros y configurar interacciones entre gráficos. |	Exploración dinámica del negocio. |
| 6. Narrativa con modelo SCQA |	Construir historia dentro del dashboard y comunicar hallazgos vía Slack. |	Insight estratégico claro y accionable. |
<br>

## **📊 Estructura esperada del Dashboard**

### **🖥️ Vista 1: Overview ejecutivo**

En esta vista se busca ofrecer una lectura rápida del desempeño global.

📌 Un directivo debería entender la situación en pocos segundos.

👉 Prioriza síntesis y claridad.
<br>
&nbsp;
<br>

### **🔎 Vista 2: Análisis detallado**

Análisis más profundo que permite **explorar causas y detectar insights.**

👉 Esta vista debe facilitar la exploración y el diagnóstico, no solo mostrar totales.

Objetivo: profundidad analítica y soporte a decisiones.
<br>
&nbsp;
<br>

# **Narrativa con Modelo SCQA + mensaje asincrónico**

## **Narrativa del Dashboard (Modelo SCQA**

### **🖥️ Vista General (Overview)**

**S (Situación):**
* Andes Retail Group nos comparte las ventas durante el año 2024 y 2025.

**C (Complicación):**
* Los ingresos en 2024 y 2025 han crecido o se han mantenido.

**Q (Pregunta):**
* ¿Qué año tiene el mejor desempeño en ingresos?

**A (Respuesta):**
* Al revisar los datos en 2024, se observa que el segmento de cliente Premium tiene un mayor ingreso ($1.40 mill). Sin embargo, no se tiene el mayor margen; el segmento que tiene el mayor margen es del 35.35%. Las categorías de Deporte y Electrónica tienen el mismo ingreso (0.75 mill). La evolución durante el 2024 muestra que enero y diciembre son los meses con mayores ventas.
* Durante el 2025 se observa que el segmento de cliente Estándar tiene mayor ingreso ($1.20 mill) pero con el margen más bajo (35.02%), aun cuando el margen en el segmento Económico es el más alto 35.23% pero bajo en comparación al año anterior; la categoría de Deporte se mantiene como una de mayor ingreso, sin embargo, otro que tiene el mismo ingreso es Hogar (0.69 mill), la evolución durante el 2025 los meses enero y diciembre siguen siendo los meses de mayor venta.

  En resumen, durante el 2024 se observa un mejor desempeño en ingresos vs 2025.

<img width="1426" height="804" alt="image" src="https://github.com/user-attachments/assets/04025d3a-8262-40c3-9008-900259dd784a" />

<img width="1274" height="697" alt="AndesRG_overview" src="https://github.com/user-attachments/assets/01d0d8dd-7741-45d7-a39b-7e91d52050e3" />


<br>

### **🔎 Vista Detalle**

**S (Situación):**
* Se encuentra en el overview que hay un bajo desempeño durante el 2025 y se requiere encontrar qué es lo que está pasando, si es un tema de cantidad de pedidos o si hay un cambio en la compra por categorías.

**C (Complicación):**
* Existe una menor cantidad de pedidos o se está comprando la categoría de menor ingreso.

**Q (Pregunta):**
* ¿Qué comportamiento hay entre la cantidad de pedidos y categorías?

**A (Respuesta):**
* El bajo desempeño en los ingresos durante 2025 se ve impactado por una baja en la cantidad de pedidos que hubo durante 2025 y que, al caer la cantidad de pedidos, también se ven impactadas las categorías adquiridas, y que el usuario realizó un cambio en sus hábitos de consumo de adquirir electrónica a enfocarse en el hogar.

<img width="1429" height="805" alt="image" src="https://github.com/user-attachments/assets/d42c0ea3-e6cc-4b32-a507-73bffe51dbc9" />

<img width="1284" height="702" alt="AndesRG_details" src="https://github.com/user-attachments/assets/714452f9-7c1a-4946-9589-e49aac4ec57a" />


<br>

## **Mensaje asincrónico para Slack (Modelo SCQA)**

>**📊 Actualización desempeño comercial**
>
>*Dashboard de Desempeño Comercial — Andes Retail (2024-2025)*
>
>*2025 cerró por debajo de 2024: ingresos -6.6%, unidades -4.2%, utilidad -7.3%. Margen estable (~35%). La caída se concentra en el primer semestre.*
>
>*Hogar pasó de último lugar en 2024 a liderar en 2025, pero su margen está en la parte baja del rango normal en la mayoría de las regiones — antes de invertir más ahí, conviene mejorar su rentabilidad. Electrónica tuvo la mayor caída entre categorías, pendiente de diagnosticar si es por volumen o margen.*
>
>*👉 La tabla "Oportunidad de Mejora" (página Detalle) ya señala las combinaciones región/segmento/categoría a priorizar.*
>
>*Les comparto el link del dashboard, ¿Lo revisamos juntos esta semana?*

Se adjuntan archivos en caso de que se desee replicar el escenario en su equipo de cómputo con Power BI:
 - Andes_Retail_Group_dashboard.pbix
 - Andes_Retail_Group_2024_2025.xls
