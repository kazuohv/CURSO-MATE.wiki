**Idea intuitiva**

----

Las funciones matemáticas tienen valores definidos o indefinidos.Nos podemos acercar a dicho valor tanto como queramos, tomemos como ejemplo la función y=x^2.
Para entender el concepto de límite vamos a intentar calcular de forma aproximada el valor de la función cuando x=3 mediante la tabulación de datos.

| x  | y |
|----------|------|
| 2    | 4   | 
| 2.5   | 6.25  | 
| 2.9   | 8.41  |
| 2.95   | 8.7025   | 
| 2.99 | 8.9401  | 
| 2.999 | 8.994001   |  


 
Se puede apreciar que el valor va tendiendo a 9, este es la idea de un límite matemático.
Veamos otro ejemplo, sea la función:                                                          

f(x)=sen(x)/x
Calculemos el valor límite de la función cuando x tiende a cero

| x  | y |
|----------|------|
| 1   | 0.841 | 
| 0.5   | 0.958  | 
| 0.25   | 0.989  |
| 0.1   | 0.998   | 
| 0.01 | 0.999  | 

Al acercarnos por la derecha a 0 el valor de la función tiende a 1.
Pero es posible verificar que el valor del límite al acercarnos a la función por la izquierda también es 1.

**Límite lateral**
En el ejemplo anterior el límite fue calculado para valores que tienden a valer cero desde el lado derecho, pero al tomar el **limite lateral izquierdo**
se llega a 
| x  | y |
|----------|------|
| -1   | 0.841 | 
| -0.5   | 0.958  | 
| -0.25   | 0.989  |
| -0.1   | 0.998   | 
| -0.01 | 0.999  | 

Tanto los limites por la **derecha** y por la **izquierda** convergen a un mismo valor, cuando en una función los limites laterales son iguales significa que el límite existe en dicho punto.

**Conclusión**:Para que el límite exista, es necesario que los límites laterales coincidan.
Por lo que se define que el límite cuando la función f(x)=sen(x)/x tiende a cero es 1 o de forma matemática:
 $\lim_{x \to \ 0} \frac{sen(x)}{x}$=1.