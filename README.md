# Clasificador de Comandos de Voz con Deep Learning


📱 ## Objetivo

- Desarrollar un modelo de clasificación de comandos de voz utilizando técnicas de Deep Learning, entrenando redes neuronales con datos de audio representados como espectrogramas y coeficientes MFCC.
Esta solución facilita la automatización de tareas mediante comandos sencillos como "Sí", "No", "Abrir", "Cerrar", "Encender" y "Apagar", permitiendo su implementación en asistentes virtuales, dispositivos inteligentes y sistemas de control por voz.

- Evaluar la precisión y rendimiento de cada modelo.
- Aplicar el modelo entrenado en escenarios reales de control por voz.

---

## Planteamiento de la solución

Este proyecto implementa dos enfoques para la clasificación de comandos de voz:

• Modelo 1: CNN con espectrogramas
- Se transforman los audios .wav en espectrogramas que se procesan como imágenes.
- Se alimenta una red CNN compuesta por capas convolucionales, pooling y densas.

• Modelo 2: DNN con MFCC
- Se extraen características MFCC de cada audio y se utilizan como vectores de entrada.
- La red DNN utiliza capas densas para clasificar los comandos.

Ambos modelos fueron entrenados con una partición del conjunto de datos, validando la precisión en un conjunto de prueba.

---

## 📊 Resultados

- El modelo CNN basado en espectrogramas obtuvo una alta precisión de clasificación visualizando patrones espaciales en los audios.
- El modelo DNN con MFCC tuvo un rendimiento ligeramente inferior pero adecuado.
- Se observó mejor desempeño del modelo CNN, posiblemente por la riqueza visual de los espectrogramas frente a los vectores MFCC.
- Se graficaron curvas de pérdida y precisión, mostrando convergencia adecuada durante el entrenamiento.
- Es posible implementar clasificadores de comandos de voz utilizando redes neuronales profundas con resultados efectivos.
- Las CNN aplicadas a espectrogramas son más robustas al capturar patrones complejos del audio.
- Los MFCC, aunque eficientes y menos costosos computacionalmente, pueden perder información relevante comparados con espectrogramas.
- Este tipo de soluciones es aplicable a dispositivos inteligentes, asistentes virtuales y sistemas de automatización mediante voz.
- Para implementaciones futuras se podrían integrar técnicas de aumento de datos, regularización, e incluso modelos más complejos como redes recurrentes (RNN/LSTM).