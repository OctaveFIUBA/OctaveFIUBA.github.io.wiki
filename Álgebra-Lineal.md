Para este ejercicio se requieren conocimientos de Álgebra Lineal, como mínimo, la del CBC.

## Independencia lineal
Verifique si los siguientes conjuntos de vectores en R^n son linealmente independientes. Extraiga bases del subespacio generado:

  - {[1 0 1], [0 3 1], [2 3 3]}
  - {[4 2 1 0], [1 3 2 -1], [2 -1 2 3]}
  - {[3 1], [2 0], [1 1]}

Extra, lo mismo pero en P_n:
  - {t^2, t+1, t+t^2, t^3-7}

### Ideas
**Antes de continuar leyendo, intente llegar a la solución por su cuenta. Si no es así, _pregúntele a su compañere más cercano_.**
Si lo anterior no funcionó, siga leyendo.

El conjunto {v1, v2, ..., vn} es Linealmente Independiente si la ecuación a1*v1+a2*v2+...+an*vn = 0 posee como única solución a: a1=a2=...=an=0. Básicamente, habría que llegar a dicha ecuación vectorial, plantear la igualdad de vectores (componente a componente en R^n, y coeficiente a coeficiente en caso de P_n) y resolver el sistema de ecuaciones lineales. Octave puede resolver dicho sistema de ecuaciones.
En realidad, no importa la solución exacta, simplemente basta con saber si es única o no. Esto se puede hacer calculando el rango de la matriz A (hay una función para ello).
Otra opción es, si A es cuadrada, tomar el determinante.

En el CBC, se ponían los vectores como fila y se triangulaba, y si no moria ninguna fila, eran LI. Puede armar una matriz M con los vectores como columnas, y tomar el rango de M.
Claro esta, eso solo sirve para vectores de R^n. Para cualquier otro espacio finito, puede verificar que las coordenadas en una base cualquiera sean LI (la base canónica, por ejemplo).

## Autovalores en función de k
Agarrar una matriz cuadrada, con k en alguna componente. Graficar |eig(A)| en función de k. Ver que queda una función continua.
Ahora graficar real(eig(A)) vs imag(eig(A)) y ver cómo se van moviendo los autovalores en el plano complejo con k.

Opcional: Para algunas A particulares, graficar las componentes de X' = AX, con X(0) = [1 1 1 1... 1].

## Diagonalización
Diagonalizar una matriz A. Verificar que si A es simétrica, inv(A) = A'
Ver qué pasa cuando A no es diagonalizable. Dar aves en ese caso.
Ojo cuando aparecen números complejos. Recordar que A' es A transpuesto-conjungada. A transpuesta es A.'

## Polinomio matricial
Dada una matriz A, y un polinomio a coeficientes reales p(t):
  - Hallar p(A) usando el resultado p(A) = P p(D) P^-1.
  - Resolver p(A) con un for y comparar.

## Formas cuadráticas
Graficar curvas de nivel de Q(x) = x' A x. Hallar y graficar ejes principales.

## DVS
  - Encontrar una DVS y una DVSr de una matriz A. Hallar otra DVS de A.
  - Comparar la pseudoinversa de A obtenida desde la DVS, y el resultado dado por pinv(A).

## Compresión de datos
Tomar la DVS reducida, y eliminar los n elementos más pequeños de la matriz diagonal, y también los vectores correspondientes de Ur y Vr. Graficar ||error|| en función de n. 

## Reducción dimensional (PCA)
Dada una tabla de datos (CSV), normalizar (quitar valor medio y escalar de ser necesario) y armar la matriz de covarianza X*X' (X tiene los datos como columnas). Hacer un cambio de variable para dejar la matriz diagonal. Obtener los ejes principales.
Graficar las componentes principales. Ver si se forman clusters.

