# Visualización y corrección de tono en señales de voz: Autotuning básico en MATLAB

## Descripción del proyecto
Este proyecto implementa un sistema sencillo de análisis y corrección de tono en grabaciones de voz utilizando MATLAB. El objetivo principal es detectar la frecuencia fundamental de una señal acústica, aplicar una modificación controlada de su tonalidad mediante un algoritmo de **pitch‑shift**, y visualizar los resultados con gráficas y espectrogramas.

## Justificación
El autotuning es una técnica de procesamiento digital que ajusta la voz a notas musicales específicas, permitiendo correcciones de tono automáticas. Este proyecto busca comprender los fundamentos detrás de esa técnica, mostrando cómo una señal puede ser analizada, modificada y reconstruida sin necesidad de bases de datos externas.

## Desarrollo
El código completo se encuentra en el archivo [Maldonado_ProyectoFinal.mlx](./Maldonado_ProyectoFinal.mlx).  
El proyecto se divide en los siguientes bloques:
- Configuración inicial  
- Carga de audio  
- Análisis de pitch  
- Pitch‑shift  
- Visualización  
- Interfaz gráfica  

## Resultados
El sistema permite modificar la tonalidad de una grabación y comparar visualmente el audio original y el corregido.  
Video de presentación del proyecto:  
[Ver en YouTube](https://youtu.be/kEYAS5mYA8E)

## Conclusiones
Este proyecto implementa un **pitcher básico**, más que un autotune profesional. El cambio de tono se aplica globalmente, mientras que un autotune real segmenta el audio y ajusta cada nota de forma independiente.  
Aun así, el pitch‑shift es una herramienta utilizada en producción musical para ajustar el tono de *samples*, pistas y grabaciones, logrando que encajen mejor dentro de una mezcla. Esto demuestra que incluso una versión básica tiene aplicaciones prácticas en la creación y edición de música.

## Consideraciones adicionales
Algunos archivos `.wav` muy cortos no permiten calcular el pitch con precisión, pero la interfaz gráfica sigue siendo útil para aplicar la corrección y reproducir el resultado.  
La visualización de gráficas y espectrogramas se realiza fuera de la interfaz, en las secciones anteriores del código.  

### Audios de prueba
Los archivos de ejemplo utilizados en este proyecto están disponibles en la siguiente carpeta de Google Drive:  
[Carpeta con samples](https://drive.google.com/drive/folders/1Cb8ripqZRmnVgL6UNRdpqTVlTt2tseMp?usp=sharing)

## Autor
**Andrés Maldonado**  
Proyecto final del curso de MATLAB – Ingeniería Mecatrónica, 2026‑1  
Licencia: [MIT License](./LICENSE)
