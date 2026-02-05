

# Análisis Causal del Dataset de Lalonde

Este repositorio contiene el análisis causal del efecto de programas de formación laboral sobre los ingresos, utilizando los datos de **Lalonde (1986)** y la replicación de **Dehejia & Wahba (1999)**. El proyecto se centra en evaluar la plausibilidad de los supuestos de identificación causal y aplicar técnicas de ajuste como **trimming** y **regresión lineal ajustada**.

## Objetivos del Proyecto

- Analizar el efecto del tratamiento `train` sobre los ingresos `re78`.
- Evaluar la plausibilidad de los supuestos de identificación causal:
  - CIA (Independencia condicional)
  - SUTVA (Stable Unit Treatment Value Assumption)
  - Solapamiento (*overlap*)
- Comparar grupos tratados y de control antes y después del **trimming**.
- Estimar efectos causales utilizando:
  - Diferencias de medias (DIM)
  - Ajuste lineal
  - Trimming basado en Propensity Score (PS)
  
## Datos

Los datos utilizados provienen de:

- **Lalonde (1986)**: Estudio sobre programas de formación laboral en Estados Unidos.
- **Dehejia & Wahba (1999)**: Replicación y limpieza de los datos de Lalonde para análisis de matching y PS.

Las principales variables son:

- `train`: variable de tratamiento (participación en el programa)
- `re78`: ingreso post-tratamiento (1978)
- `age`, `educ`, `black`, `hisp`, `married`, `re74`, `re75`: covariables de control

## Análisis Realizado

1. **Exploración descriptiva**  
   - Comparación de medias y proporciones entre grupos.
   - Identificación de desbalances iniciales.
   
2. **Estimación de Propensity Score (PS)**  
   - Modelo logit para calcular la probabilidad de recibir el tratamiento.
   - Visualización de distribuciones de PS para detectar regiones de solapamiento.
   
3. **Trimming**  
   - Eliminación de unidades del grupo de control que no tienen comparables plausibles en el grupo tratado.
   - Mejora del balance en covariables y del solapamiento.

4. **Ajuste lineal**  
   - Regresión de `re78` sobre `train` y covariables pre-tratamiento.
   - Evaluación del efecto estimado del programa y del sesgo inicial.
   
5. **Evaluación de supuestos**  
   - CIA: aproximación plausible tras trimming.
   - SUTVA: plausible dado que el tratamiento es individual y no hay interferencia.
   - Solapamiento: se cumple en la submuestra seleccionada.

## Resultados Principales

- El **DIM** inicial evidencia un sesgo fuerte debido a desbalances en edad, educación y raza.
- Tras **trimming**, los grupos muestran un mejor balance y tamaños comparables, aumentando la validez del análisis causal.
- La regresión ajustada indica un efecto positivo del programa sobre los ingresos, especialmente para individuos con ingresos bajos previos.




