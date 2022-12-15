La prueba de hipótesis es un procedimiento que nos permite evaluar hasta qué punto un conjunto de datos observados son consistentes con una hipótesis particular, conocida como hipótesis de trabajo o nula. La hipótesis nula es la que deseamos probar.

El siguiente paso es formular un estadístico, medida que se extiende de la data observad a partir de la hipótesis nula. En general, los estadísticos se construyen de tal manera que, a medida que el valor del estadístico es más grande más nos alejamos de la hipótesis nula. Por lo tanto, si la hipótesis nula es que no hay diferencia entre dos grupos, los valores relativamente grandes del estadístico de prueba se interpretarán como evidencia en contra de esta hipótesis nula.

Una vez se ha obtenido el valor del estadístico, podemos calcular la probabilidad de obtener un valor extremo o más extremo de los datos observado, cuando la hipótesis nula es verdadera. Esta cantidad resume la fuerza de la evidencia en los datos de la muestra contra la hipótesis nula, y se conoce como valor de probabilidad o valor P para abreviar.

Si el p-valor es grande podremos concluir que es bastante probable que los datos observados se hubieran obtenido cuando la hipótesis nula era cierta, y no hay evidencia para rechazar la hipótesis nula. Por otro lado, si el p-valor es pequeño, esto podría ser evidencia para rechazar la hipótesis nula, mientras más pequeño es el p-valor, más fuerte es la evidencia.

# Log-rank test

Para la construcción del log-rank test, debemos separar la data de supervivencia en dos grupos, grupo I y II.

Supongamos que $r$ son los distintos tiempos de muertes, denotado como $t_{(1)} < t_{(2)} < ... < t_{(r)}$.

Denotamos el número de muertes del grupo I como $d_{1j}$ y $d_{2j}$ para grupo II. 

Denotamos el número de individuos en riesgo de morir como $n_{1j}$ del grupo I justo al instante de tiempo $t_j$ y $n_{2j}$ para el grupo II.

Consideremos que la hipótesis nula de que no hay diferencia en la experiencia de supervivencia de los individuos en los dos grupos.

| Grupo | Número de muertes  al tiempo $t_j$ | Número de supervivientes posterior al $t_j$ | Número de individuos en riesgo al tiempo $t_j$ |
|:-----:|:----------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
|   I   |              $d_{1j}$              |              $n_{1j} - d_{1j}$              |                    $n_{1j}$                    |
|   II  |              $d_{2j}$              |              $n_{2j} - d_{2j}$              |                    $n_{2j}$                    |
| Total |               $d_{j}$              |               $n_{j} - d_{j}$               |                     $n_{j}$                    |

Una forma de evaluar la validez de esta hipótesis es considerar el alcance de la diferencia entre el número observado de individuos en los dos grupos que mueren en cada uno de los tiempos de muerte y los números esperados bajo la hipótesis nula. 

La información sobre el alcance de estas diferencias se puede combinar en cada uno de los tiempos de muerte.

Por tanto, podemos considerar $d_{1j}$ como una variable aleatoria, que puede tomar cualquier valor en el rango de 0 al mínimo de $d_j$ y $n_{1j}$. La variable aleatoria $d_{1j}$ se distribuye como Hipergeométrica, según la cual la probabilidad de que la variable aleatoria asociada al número de muertes en el primer grupo es : 

$$
d_{1j} \sim HG( n_{j} ; d_{j} ; n_{1j} )
$$

La media de la v.a. distribuida hipergeométrica es dada por: 

$$
e_{ij} = n_{1j} d_j / n_j
$$

$e_{ij}$ es el número esperado de individuos que mueren al tiempo $t_j$ en grupo I.

Este valor es intuitivamente atractivo, debido que bajo la hipótesis nula que la probabilidad del número de muertes en el instate $t_j$ no depende del grupo, la probabilidad de muerte al instante $t_j$ es $d_j / n_j$. Multiplicando por $n_1j$ obtenemos la $e_{1j}.

El siguiente paso es obtener una medida de la desviación de los valores observados y sus valores esperados. Esta medida esta dada por la suma de las diferencias de dichos valores para cada instante de tiempo $t_j$. El estadístico resultante es:

$$
U_L = \sum_{j=1}^r (d_{1j} - e_{1j})
$$

Debido que los tiempos de muertes son independientes unos entre otros, se puede denotar la varianza de $U_L$ es la suma de las varianzas de $d_{1j}$. Dado que $d_{1j} es una hipergeométrica, se denota la varianza como:

$$
v_{1j} = \frac{ n_{1j} n_{2j} d_j (n_j - d_j) }{ n_j^2 (n_j - 1) }
$$

Por lo tanto, la varianza de $U_L$ es:

$$
var(U_L) = \sum_{j=1}^r v_{1j} = V_L
$$

Se puede demostrar que $U_L$ se aproxima a una distribución normal, cuando el número de tiempos $t_j$ es grande. 

Entonces, $U_L / \sqrt{V_L}$ se distribuye normal con media cero y media uno.

$$
U_L / \sqrt{V_L} \sim N(0;1)
$$

El cuadrado de una distribución normal estándar es una chi-cuadrado con un grado de libertad.

$$
U_L^2 / V_L \sim \chi_1^2
$$

El estadístico $W_L = U^2_L / V_L$ resume la medida en que los tiempos de supervivencia observados en los dos grupos de datos se desvían de los esperados bajo la hipótesis nula de que no hay diferencias entre los grupos. Cuanto mayor sea el valor de esta estadística, mayor será la evidencia en contra de la hipótesis nula.
