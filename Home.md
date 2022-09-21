# Área de Ingeniería en Computadores 
Algoritmos y Estructuras de Datos II
Proyecto 1 
Prof. Leonardo Araya Martínez

Estudiantes:
José Julián González Aguilar 2021579467
Alessandro Hidalgo 2020099003 
Grupo 02
II ciclo lectivo 2022

## Introducción
Se plantea implementar una aplicación desarrollada bajo la programación orientada objetos en el lenguaje C++ aplicando patrones de diseño en la solución del problema implementando una arquitectura cliente servidor en dónde está arquitectura sea capaz de aplicar filtros imágenes introducidas por el usuario y el cliente se encargará de recibir las imágenes y mostrar el procesamiento al usuario el servidor maneja el proceso de la imagen y retornar al resultado al cliente en donde se deben también de tomar ciertas consideraciones como lo es el ancho de banda la capacidad para transmitir imágenes completas entre el cliente y el servidor transmisión de imágenes por segmentos y la implementación de application Programming interfaces. La implementación de filtros debe de ser a través de Open Shop para manejar los controles de brillo corrección gama y así poder a través del servidor establecer una función que se encarga de procesar las imágenes

## Descripción del problema
Este proyecto consiste en crear una arquitectura cliente servidor capaz de aplicar filtros a imágenes introducidas por el usuario. El cliente simplemente interactúa con el usuario; se encargará de recibir las imágenes y mostrar el resultado del procesamiento al usuario. El servidor llevará a cabo el procesamiento de la imagen y retornará el resultado al cliente. El cliente no necesariamente tiene que tener una GUI formal definida; podría funcionar desde la terminal de Ubuntu directamente. Suponga que el sistema tiene serias limitaciones en el ancho de banda, y es incapaz de transmitir la imagen completa entre el cliente y el servidor en un único paquete sin errores. Por esta razón, se requiere transmitir la imagen por segmentos, tanto desde el cliente hacia el servidor como del servidor hacia el cliente. El emisor debe enviar la imagen segmento a segmento, y el receptor se debe encargar de reconstruir la imagen. Por otra parte, y con el fin de desacoplar y generalizar la interacción entre el cliente y el servidor, toda comunicación entre ambos módulos se hará a través de APIs (Application Programming Interfaces, por sus siglas en inglés) de bajo nivel. Un API puede verse como un módulo de software con una firma definida, que se encarga de llevar a cabo una tarea muy específica. Finalmente, con el objetivo de garantizar la calidad de los APIs programados, el estudiante deberá generar una serie de pruebas unitarias que ejerciten todos los APIs y comparen sus valores retornados con los valores esperados.

## Algoritmo de paginación
Dicho algoritmo en sistemas operativos se utiliza paginación para el manejo de memoria, los algoritmos de reemplazo de páginas , usualmente son usados para decidir qué páginas pueden ser sacadas de memoria cuando se necesita cargar una nueva y ya no hay marcos de páginas libres.
