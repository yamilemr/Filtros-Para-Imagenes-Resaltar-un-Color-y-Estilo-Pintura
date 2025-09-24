# **Filtros Para Imágenes: Resaltar un Color y Estilo Pintura**

Este es el proyecto final de la materia "Procesamiento Digital de Imágenes" del cuarto semestre de la Licenciatura en Inteligencia Artificial. El objetivo original era aplicar un filtro a una imagen para resaltar un único color mientras el resto quedaba en escala de grises.

Durante el desarrollo, se exploraron varias estrategias y finalmente se implementaron dos filtros principales:
1. **Filtro de resaltar un color:** Permite seleccionar un color específico de la imagen y mantenerlo en su tonalidad original, mientras el resto de la imagen se transforma a escala de grises.  
2. **Filtro tipo pintura:** Sustituye todos los colores de la imagen por los centroides obtenidos con K-means, creando un efecto de pintura con una paleta reducida de colores.

Ambos filtros utilizan K-means para extraer los colores más representativos de la imagen y manipular los píxeles según el clúster al que pertenecen.

## Archivos Disponibles
- `desarrollo_de_filtros.ipynb`: Contiene todo el desarrollo para crear los filtros (carga de imagen, extracción de paleta, varios intentos de filtro, visualización de resultados y pruebas).
- `filtros_finales.ipynb`: Contiene únicamente las funciones finales para extraer la paleta de colores, aplicar el filtro que resalta un color y para aplicar el filtro tipo pintura.
- `imágenes/`: Carpeta con imágenes utilizadas para probar los filtros, aquí también se guardaron algunas imágenes que ya contienen los filtros.

## Uso del Programa
- Para el filtro de resaltar un color:
    - Definir la ruta de la imagen a la que se le aplicará el filtro
    - Definir la ruta donde se guardará la imagen con el filtro
    - Elegir cuántos colores representativos se van a extraer de la imagen (tamaño de la paleta de colores)
    - Llamar a la función `extraer_paleta()`
    - Cada color de la paleta tiene un índice correspondiente, por lo que se debe elegir uno de ellos (será el color que se va a resaltar)
    - Llamar a la función `filtro_resaltar_color()`
- Para el filtro tipo pintura:
    - Definir la ruta de la imagen a la que se le aplicará el filtro
    - Definir la ruta donde se guardará la imagen con el filtro
    - Elegir cuántos colores representativos se van a extraer de la imagen (tamaño de la paleta de colores)
    - Llamar a la función `filtro_pintura()`

## Conclusiones
- K-means ayuda a segmentar los colores de una imagen de forma efectiva, lo que permite extraer una paleta de colores.
- El filtro de resaltar un color específico mantiene la tonalidad original del color seleccionado y pone el resto en gris, creando un efecto visual llamativo.
- El filtro tipo pintura genera un efecto atractivo al reducir el número de colores.
- Ajustar el tamaño de la paleta permite controlar el nivel de simplificación de los colores y el efecto final.

## Contacto
LinkedIn: [@yamilemontecinos](https://www.linkedin.com/in/yamilemontecinos/)  
Correo electrónico: yamile.montecinos@uaem.edu.mx  