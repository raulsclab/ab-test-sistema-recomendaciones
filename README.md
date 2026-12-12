# Prueba A/B de un sistema de recomendaciones – tienda en línea

Proyecto final del bootcamp de **Data Analyst de TripleTen**.

## Problema
Una tienda en línea internacional lanzó la prueba A/B `recommender_system_test` para un **nuevo sistema de recomendaciones** y nadie terminó de analizarla. La hipótesis de negocio era que el cambio aumentaría **al menos un 10 % la conversión** en cada etapa del embudo: página de producto → carrito → compra.

## Datos
Cuatro tablas: calendario de campañas de marketing, nuevos usuarios, eventos de los usuarios y participantes de las pruebas.

## Qué hice
1. **Revisión de la calidad de la prueba:** audiencia, tamaño de la muestra, balance de los grupos, fechas y cruce con otras pruebas o campañas.
2. **Análisis exploratorio del embudo:** eventos por usuario, eventos por día y conversión por etapa en cada grupo.
3. **Pruebas z de dos proporciones** por etapa con **corrección de Bonferroni** (α ajustado ≈ 0.0167).

## Resultados
- **La prueba no se realizó correctamente:** 3,675 participantes en lugar de 6,000; grupos muy desbalanceados (2,279 frente a 771 tras los filtros); solo el 8.82 % de los nuevos usuarios de la UE en lugar del 15 %; participantes de otras regiones y 887 usuarios cruzados con otra prueba simultánea.
- **Página de producto:** diferencia significativa, pero **a favor del grupo de control** (64.8 % frente a 55.6 %).
- **Carrito y compra:** sin diferencias significativas con el nivel ajustado.
- **Conclusión:** la hipótesis de +10 % de conversión **no se confirma**. Recomendé no tomar decisiones con esta prueba y repetirla con un diseño correcto.

## Entregables
- 📓 Notebook: [`prueba_ab_recomendaciones.ipynb`](prueba_ab_recomendaciones.ipynb)

## Herramientas
Python · pandas · NumPy · SciPy (pruebas z) · Matplotlib · Seaborn

---
**Raúl Serapio Campos** · Data Analyst · [LinkedIn](https://www.linkedin.com/in/raul-serapio-campos-6250ba24a/) · raul.serapio.campos@gmail.com
