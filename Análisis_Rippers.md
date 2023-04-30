# Pruebas de Exploración Sistemática (Rippers)

De acuerdo con la investigación presentada en el artículo "GUI Ripping: Reverse Engineering of Graphical User Interfaces for Testing" por Atif Memon, Ishan Banerjee y Adithya Nagarajan (2003), se define el término "ripper" como un método de ingeniería inversa utilizado para extraer información y estructuras de una interfaz gráfica de usuario (GUI). El objetivo principal del ripper es facilitar el proceso de pruebas de software al permitir que los testers creen casos de prueba de manera automatizada a partir de la información extraída de la GUI.

Los rippers son herramientas muy útiles en el proceso de pruebas de software ya que permiten la automatización de la exploración de interfaces gráficas de usuario (GUI), lo que puede ahorrar tiempo y recursos. 
Al utilizar un ripper, se pueden descubrir características y comportamientos inesperados o no deseados en una GUI, lo que permite a los probadores de software encontrar y corregir errores más rápidamente. Además, los rippers pueden utilizarse para generar conjuntos de datos de prueba para la evaluación de la calidad de la GUI, lo que puede ayudar a identificar problemas en el rendimiento y la usabilidad de la aplicación. 

Para nuestro caso de estudio se utilizo la herramienta RIPuppet, propiedad de TheSoftwareDesignLab y disponible en https://github.com/TheSoftwareDesignLab/RIPuppetCoursera.

Se presentaron algunas dificultades al momento de la instalación, por temas de versiones de las dependencias. Sin embargo, una vez superados, la aplicación es fácil de utilizar y la información que se puede extraer de ella es muy útil.

La herramienta hace una exploración en profundidad de cada una de las opciones presentes en la interfaz gráfica.
La herramienta permite la generación de datos de prueba, y debido a que la pantalla inicial es un login, fue necesario crear una función que realizará el registro antes de iniciar con la exploración. Si no existiese esta posibilidad de ingresar datos específicos (no aleatorios), la exploración se limitaría a la pagina inicial de login. 
La exploración de funcionalidades con el ripper es significativamente mas sencilla respecto a la que se puede hacer con un Monkey, los eventos son mas controlados, y se obtienen informes mas completos sobre el desempeño general de la aplicación, sin contar ademas con que es posible generar un modelo con las diferentes vistas y transiciones. 

Debido a su carácter automatizado, permite cubrir mayor cantidad de codigo, que con pruebas de exploración manual, y con un esfuerzo menor para el ingeniero encargado de las pruebas.

A pesar de que en la teoría se dice que uno de los problemas que se pueden tener con los rippers se relaciona con grandes tiempos de ejecución, en el ejercicio realizado, se logro una exploración completa de la pagina en tiempos muy razonables.

En resumen, el equipo considera que los rippers son herramientas muy útiles y fáciles de utilizar en diversos contextos, que agregan valor al proceso de pruebas, y por tanto a la calidad del software con el que se trabaja.

## Pruebas realizadas
A continuación, se muestran algunas capturas de pantalla resultado de la ejecución del Ripper

![0](https://user-images.githubusercontent.com/124268392/235365000-7b5db401-a042-41b8-a8b7-a1fae4fbff1d.png)
![3](https://user-images.githubusercontent.com/124268392/235365018-12c00a35-1b8a-4f8d-89ee-a2d11d983738.png)
![7](https://user-images.githubusercontent.com/124268392/235365021-6ff1320d-c6c7-457b-9e9b-e42497fc97a6.png)
![12](https://user-images.githubusercontent.com/124268392/235365025-342af0f1-2eaf-43ff-a612-7ee0a611b304.png)

### Reportes
La ejecución del Ripper genera reportes en formatos html que integra todas las pruebas ejecutas con el Ripper. A continuación, un ejemplo de un reporte generado con la herramienta:
![imagen](https://user-images.githubusercontent.com/124268392/235365218-94f24ae0-0f7a-4058-988a-633187fc5972.png)
Cada uno de los puntos en la imagen anterior permite obtener información con referencia a la prueba y su respectivo estado.
El siguiente es un ejemplo del estado 16
![imagen](https://user-images.githubusercontent.com/124268392/235365276-297c1ca9-cbf4-4b16-80ba-077957e09d35.png)
![imagen](https://user-images.githubusercontent.com/124268392/235365325-7a9f1ad7-88aa-4838-b1f9-3aac85ebba6d.png)



