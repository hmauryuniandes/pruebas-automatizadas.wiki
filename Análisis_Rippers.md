# Pruebas de Exploración Sistemática (Rippers)

De acuerdo con la investigación presentada en el artículo "GUI Ripping: Reverse Engineering of Graphical User Interfaces for Testing" por Atif Memon, Ishan Banerjee y Adithya Nagarajan (2003), se define el término "ripper" como un método de ingeniería inversa utilizado para extraer información y estructuras de una interfaz gráfica de usuario (GUI). El objetivo principal del ripper es facilitar el proceso de pruebas de software al permitir que los testers creen casos de prueba de manera automatizada a partir de la información extraída de la GUI.

Los rippers son herramientas muy útiles en el proceso de pruebas de software ya que permiten la automatización de la exploración de interfaces gráficas de usuario (GUI), lo que puede ahorrar tiempo y recursos. 
Al utilizar un ripper, se pueden descubrir características y comportamientos inesperados o no deseados en una GUI, lo que permite a los probadores de software encontrar y corregir errores más rápidamente. Además, los rippers pueden utilizarse para generar conjuntos de datos de prueba para la evaluación de la calidad de la GUI, lo que puede ayudar a identificar problemas en el rendimiento y la usabilidad de la aplicación. 

Para nuestro caso de estudio se utilizo la herramienta RIPuppet, propiedad de TheSoftwareDesignLab y disponible en https://github.com/TheSoftwareDesignLab/RIPuppetCoursera.

Se presentaron algunas dificultades al momento de la instalacion, por temas de versiones de las dependencias. Sin embargo, una vez superados, la aplicacion es facil de utilizar y la información que se puede extraer de ella es muy útil.

La herramienta hace una exploracion en profundidad de cada una de las opciones presentes en la interfaz grafica.
La herramiente permite la generación de datos de prueba, y debido a que la pantalla inicial es un login, fue necesario crear una función que realizará el registro antes de iniciar con la exploración. Si no existiese esta posiblidad de ingresar datos especificos (no aleatorios), la exploracion se limitaria a la pagina inicial de login. 
La exploracion de funcionalidades con el ripper es significativamente mas sencilla respecto a la que se puede hacer con un Monkey, los eventos son mas controlados, y se obtienen informes mas completos sobre el desempeño general de la aplicación, sin contar ademas con que es posible generar un modelo con las diferentes vistas y transiciones. 

Debido a su caracter automatizado, permite cubrir mayor cantidad de codigo, que con pruebas de exploración manual, y con un esfuerzo menor para el ingeniero encargado de las pruebas.

A pesar de que en la teoria se dice que uno de los problemas que se pueden tener con los rippers se relaciona con grandes tiempos de ejecucion, en el ejercicio realizado, se logro una exploracion completa de la pagina en tiempos muy razonables.

En resumen, el equipo considera que los rippers son hermientas muy utiles y faciles de utilizar en diversos contextos, que agregan valor al proceso de pruebas, y por tanto a la calidad del software con el que se trabaja.

## Pruebas realizadas

## Pruebas realizadas

