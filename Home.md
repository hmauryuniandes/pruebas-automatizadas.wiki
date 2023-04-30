# Análisis Monkeys vs Rippers
A partir del análisis con el uso de los Monkeys se puede concluir que si bien este es un tipo de pruebas rápidas, económicas y fáciles de utilizar a la vez presentan varias desventajas, debido a su naturaleza aleatoria se generan muchos eventos inválidos y la ejecución de pruebas puede quedarse atascada en una parte de la aplicación sin generar algún resultado, por lo tanto nosotros le encontramos valor en el caso de que deseemos identificar errores poco comunes que a una persona normalmente no se le ocurriría. Sin embargo, al detectar un error con pruebas aleatorias no siempre es fácil replicar los pasos para reproducir nuevamente el mismo.

En contra parte, los Rippers nos ofrecen una amplia cobertura de la aplicación, utilizando heurísticas de búsqueda que garantizan una amplia gama de los casos de prueba. Al igual que los Monkeys son fáciles de configurar e implementar pero requieren un conocimiento previo de la aplicación. Otra de las grandes ventajas que ofrecen los Rippers es la generación de datos de prueba manuales, que evitan que la aplicación se quede atascada en un punto. 
Los Rippers permiten almacenar toda la traza de las pruebas realizadas con ellos, por lo que los errores encontrados aquí son fácilmente replicables.

A continuación, encontraremos enlaces donde se detallaran las estrategias realizadas.
### [Análisis Monkeys](Análisis_Monkeys)

### [Análisis Rippers](Análisis_Rippers)