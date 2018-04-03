Estimando la probabilidad con el enfoque frecuentista (casos favorables sobre totales) calcular:

1. Dados

 - La probabilidad de sumar 8 tirando dos dados balanceados.
 - La probabilidad de sumar más de 8 tirando dos dados balanceados.

2. Ascensor

Si el peso de una persona adulta distribuye como una normal de media 72 y varianza 15, estimar:
 - La esperanza y varianza del peso de 8 personas.
 - Si un ascensor tiene una carga máxima de 650Kg, la probabilidad de que puedan entrar más de 8 personas.

3. Caminante

Un borracho está dentro un circulo centrado en el origen, de radio 10.
Cada intervalo de tiempo, da un paso de modulo 1 en una dirección arbitraria (distribuida uniformemente entre 0 y 360º). Calcular la media (esperanza) de la cantidad de intervalos de tiempo necesarios para que se escape.

4. Gotta catch 'em all

Un entrenador dispone de 4 pokebolas libres; en una ruta dada, aparecen 3 pokémon de tipo volador, 2 tipo fuego y 4 tipo agua.
Si en cada pokebola entra solo un pokémon, halle la probabilidad de atrapar:
  - 2 tipo fuego y 1 tipo volador
  - 4 tipo agua
  - más voladores que fuego
  - al menos uno de cada tipo

*Ayuda:* Calcule todas las combinaciones posibles, y filtre los casos favorables, luego calcule la probabilidad como casos favorables sobre totales. Puede usar perms(1:N) y filtrar.
Otra opción es simular muchas tiradas distintas. Para esto use un for con randperm(N,4)
