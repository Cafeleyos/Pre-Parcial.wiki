A continuación se muestran todos los diagramas y respuestas requeridas en el pre-parcial

### Diagrama de clases 


![POOB-TEST-FIRST-MASTER-TRAINING](https://user-images.githubusercontent.com/72894018/109751485-8f145d80-7bac-11eb-82d4-0c79ff6622cf.png)


***

### Link para ver Diagrama de memoria: https://miro.com/app/board/o9J_lRooleY=/

***

### Diagrama de secuencia:


![Diagrama de secuencia pre-parcial](https://user-images.githubusercontent.com/72894018/109750978-7b1c2c00-7bab-11eb-851e-f41ff5929324.png)


***

### Conceptos

## ¿Qué es la sobrecarga de métodos?, ¿Cuándo es útil o apropiado realizar una sobrecarga de un método y cuáles son sus beneficios?



La sobrecarga de métodos es la creación de varios de estos con el mismo nombre pero con diferentes parámetros. Esto es útil debido a que me permite realizar acciones diferentes que pueden estar relacionadas sin necesidad de crear diferentes nombres.
Por ejemplo. Deseo crear un método para imprimir un valor:


public void println()

public void println(boolean x)


public void println(char x)


public void println(char[] x)


public void println(double x)


Si no se pudiera sobrecargar, tendríamos algo como esto. 

public void println_lineaVacia()


public void println_boolean(boolean x)


public void println_character(char x)

Esto, saturaría el Código y podría generar confusiones. Es por esto que es beneficioso.

### ¿Cuáles son las 5 etapas del proceso de desarrollo de software vistas en clase? ¿Cuál es el propósito de cada una de ellas?
**Fases para el desarrollo de una aplicación software:**

1. **Requisitos**: En esta etapa es donde se conoce que es lo que necesita el cliente, que espera del programa, en cuanto tiempo lo necesita, etc.

1. **Análisis**: se procede a considerar que es lo que se necesita construir para cumplir con los requerimientos brindados.

1. **Diseño**: en este apartado se comienza a diagramar el programa para llegar al punto que considera cómo se va a realizar. 

1. **Construcción**: en este se genera el programa teniendo en cuenta el diseño planteado.

1. **Pruebas**: finalmente, esta fase tiene como objetivo inspeccionar el programa realizado para mejorar y corregir con ánimos de cumplir con los requerimientos propuestos de manera eficiente y eficaz. 
