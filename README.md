# Visualización y corrección de tono en señales de voz: Autotuning básico en MATLAB

## Descripción del proyecto
Este proyecto implementa un sistema sencillo de análisis y corrección de tono en grabaciones de voz utilizando MATLAB. El objetivo principal es detectar la frecuencia fundamental de una señal acústica, aplicar una modificación controlada de su tonalidad mediante un algoritmo de **pitch‑shift**, y visualizar los resultados con gráficas y espectrogramas.  
El trabajo combina técnicas de procesamiento digital de señales con herramientas de programación y visualización científica, demostrando cómo MATLAB puede analizar y transformar audio de manera práctica.

## Justificación
El autotuning es una técnica de procesamiento digital que ajusta la voz a notas musicales específicas, permitiendo correcciones de tono automáticas. Este proyecto busca comprender los fundamentos detrás de esa técnica, mostrando cómo una señal puede ser analizada, modificada y reconstruida sin necesidad de bases de datos externas.  
Se trabaja con grabaciones propias o muestras simples en formato `.wav`, lo que facilita la implementación y asegura que el proyecto cumpla con los objetivos del curso.

## Desarrollo
El código completo se encuentra en el archivo [Maldonado_ProyectoFinal.mlx](./Maldonado_ProyectoFinal.mlx).  
El proyecto se divide en los siguientes bloques:

- **Configuración inicial:** limpieza del entorno y definición de parámetros generales.  
- **Carga de audio:** selección de archivo `.wav` y recorte de duración máxima.  
- **Análisis de pitch:** detección de la frecuencia fundamental mediante la función `pitch`.  
- **Pitch‑shift:** aplicación de un factor de corrección para subir o bajar el tono.  
- **Visualización:** comparación de forma de onda, pitch y espectrogramas.  
- **Interfaz gráfica:** ventana interactiva con botones para cargar, corregir y reproducir audio.

## Resultados
El sistema permite modificar la tonalidad de una grabación y comparar visualmente el audio original y el corregido.  
Se obtuvieron espectrogramas y gráficas de frecuencia fundamental que evidencian el cambio de tono aplicado.  
Video de presentación del proyecto (3–5 minutos):  
[Video de presentación](https://youtu.be/tu_link_aqui)

## Conclusiones
El proyecto permitió implementar un sistema de **pitch‑shift** más que un autotune completo. La herramienta desarrollada logra cambiar la tonalidad de una grabación, permitiendo subir o bajar el tono de manera controlada mediante un factor ajustable.  
Esto demuestra que, con técnicas simples de interpolación y análisis de pitch, es posible manipular la frecuencia fundamental de una señal de audio.  
Sin embargo, el resultado corresponde a un **pitcher básico**, ya que aplica el cambio de tono globalmente. Un autotuning profesional requeriría segmentar el audio en partes, detectar las notas musicales de cada segmento y ajustar cada una de manera independiente. Con ese refinamiento, se podría evolucionar hacia un sistema de autotuning casi profesional, capaz de corregir interpretaciones vocales o instrumentales con naturalidad y precisión.

## Consideraciones adicionales
Durante las pruebas se observó que algunos archivos `.wav` —especialmente los muy cortos o con baja calidad de grabación— no pueden ser procesados correctamente por la función `pitch` de MATLAB, ya que su duración no permite determinar con precisión la frecuencia fundamental.  
Sin embargo, mediante la **interfaz gráfica** desarrollada, es posible cargar y aplicar la corrección de tono incluso en estos casos, lo que demuestra la flexibilidad del sistema.  

La visualización de las gráficas y espectrogramas se realiza fuera de la interfaz, en las secciones anteriores del código, y depende de disponer de un audio que cumpla con los requisitos mínimos de duración y calidad.  

Por motivos de privacidad y tamaño de archivo, el audio de prueba no se incluye directamente en el repositorio. Para reproducir los resultados, se recomienda usar cualquier grabación corta en formato `.wav` (voz o instrumento) de al menos **2 segundos** de duración.  
Si se desea compartir el audio de ejemplo, puede subirse a una plataforma externa (como Google Drive o OneDrive) y enlazarse aquí:  
[Audio de prueba](https://onedrive.live.com/tu_link_aqui)

## Autor
**Andrés Maldonado**  
Proyecto final del curso de MATLAB – Ingeniería Mecatrónica, 2026‑1  
Licencia: [MIT License](./LICENSE)
