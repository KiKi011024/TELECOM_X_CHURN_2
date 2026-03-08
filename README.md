# Telecom X - Modelado Predictivo e Insights Estratégicos

## 🔹 Evaluación y Rendimiento de Modelos
Para esta fase predictiva, se entrenaron y evaluaron dos modelos de clasificación: **Regresión Logística** (con datos normalizados) y **Random Forest**.

* **El Modelo Ganador: Regresión Logística**
  Aunque ambos modelos alcanzaron una Exactitud (Accuracy) general similar (~79% vs ~78%), la Regresión Logística demostró ser el modelo superior para nuestro caso de negocio. Logró un **Recall (51.8%)** y un **F1-Score (57.0%)** más altos para la clase minoritaria (Cancelación/Churn), identificando correctamente a 194 clientes en riesgo en comparación con los 174 del Random Forest. 
* **Ajuste y Comportamiento del Modelo:**
  El Random Forest mostró ligeros signos de bajo rendimiento (underfitting) en la predicción de la clase minoritaria, probablemente debido a la naturaleza desbalanceada del conjunto de datos. El modelo de Regresión Logística manejó mucho mejor las relaciones lineales, proporcionando coeficientes claros e interpretables.

## 🔹 Importancia de las Variables: ¿Qué impulsa la cancelación?
Al extraer los coeficientes de la Regresión Logística y las métricas de reducción de impureza del Random Forest, identificamos los factores matemáticos exactos que impulsan la cancelación de los clientes:

**🔴 Factores de Alto Riesgo (Impulsores de Churn):**
1. **Internet de Fibra Óptica (Fiber Optic):** Los clientes con servicio de fibra óptica tienen una altísima probabilidad de cancelar. Esto sugiere una desconexión importante entre el precio premium del servicio y la calidad o experiencia del cliente que se está brindando.
2. **Cheques Electrónicos (Electronic Check):** Los clientes que pagan con cheque electrónico son significativamente más propensos a abandonar la empresa que aquellos que utilizan pagos automáticos con tarjeta de crédito o transferencias bancarias.
3. **Altos Cargos Mensuales/Totales:** El Random Forest penalizó fuertemente los altos cargos diarios y mensuales, confirmando que la carga financiera es un desencadenante principal para la cancelación del servicio.

**🟢 Factores de Retención (Redes de Seguridad):**
1. **Permanencia y Contratos:** `Permanencia_Meses` y los contratos de 1 o 2 años fueron los coeficientes negativos más fuertes en nuestro modelo. Asegurar un compromiso a largo plazo prácticamente inmuniza a un cliente contra la cancelación.
2. **Servicios de Valor Añadido:** Características como `Soporte_Tecnico` y `Seguridad_Online` reducen activamente la evasión, haciendo que el ecosistema de servicios sea mucho más atractivo y difícil de abandonar.

## 🔹 Recomendaciones Estratégicas de Negocio
Basado en los modelos predictivos, Telecom X debería implementar de inmediato las siguientes estrategias de retención:

1. **Investigar la Infraestructura de Fibra Óptica:** El modelo predictivo señaló la fibra óptica como el indicador #1 de cancelación. Telecom X debe auditar este servicio para comprobar si la red es inestable o si la estructura de precios está muy desalineada con la competencia.
2. **Impulsar Conversiones a Contratos de 1 y 2 Años:** Lanzar una campaña de marketing agresiva para convertir a los usuarios de mes a mes en contratos anuales o bianuales, ofreciendo fuertes descuentos en los primeros 3 meses. El modelo demuestra que, una vez que se comprometen, se quedan.
3. **Automatizar el Proceso de Pago:** Eliminar gradualmente los pagos con "Cheque Electrónico" u ofrecer un descuento permanente de $5 al mes para los usuarios que cambien a facturación automática con tarjeta de crédito.
4. **Incluir Soporte Técnico:** Dado que el Soporte Técnico reduce drásticamente la cancelación, se debe ofrecer de forma gratuita durante los primeros 6 meses del ciclo de vida de un nuevo cliente para integrarlo profundamente en el ecosistema de Telecom X.