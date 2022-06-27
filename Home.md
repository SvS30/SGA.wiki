Welcome to the SGA wiki!

Es necesario tomar en cuenta los siguientes conceptos para un mejor entendimiento.
- Población: Conjunto de individuos.
- Individuo: Solución a la problemática planteada.
- Bits: Genotipo del individuo.
- Fitness: Valor de la función para cada individuo.
- Abscisa: Coordenada horizontal en un plano cartesiano.
- Ordenada: Coordenada vertical en un plano cartesiano.

<details> <summary>Introducción</summary>
Un algoritmo genético es una técnica de inteligencia artificial inspirada en la idea de que el que sobrevive es el que está mejor adaptado al medio, es decir la misma que subyace a la teoría de la evolución que formuló Charles Darwin y que combina esa idea de la evolución con la genética.

**¿Cómo se implementa esto con fórmulas matemáticas?** Pues lo que haces es transformar la resolución de cualquier problema en un conjunto de soluciones en el que cada una de ellas funciona como si fuera un individuo. Abordas los problemas de manera que puedas decir, este conjunto de soluciones es como una población, una población de soluciones.
</details>

<details> <summary>Explicación de Métodos</summary>
Para poder llevar a cabo estos algoritmos, y saber la solución o el conjunto de soluciones, es necesario que la población (individuos) pase por acciones semejantes a las que actúan en la evolución biológica (selección, cruza, mutación). En este caso, nuestra población pasó por estos métodos:

- Selección (Competencia): aleatorizar parejas
  - Dado el conjunto de individuos, estos se desordenaran.
  - Una vez desordenados, se escogerán parejas secuencialmente, con ello aseguramos que la "genética" o "descendencia" sea más diversa y genere mejores individuos.

- Cruza: punto de cruza aleatorio.
  - Generando un valor aleatorio <code>[1 y m-1]</code> `(m = número de bits en los individuos)`, esto se le conocerá como `punto de cruza`.
  - Seleccionar parejas en los individuos `desordenados`.
  - Intercambiar sus valores desde el `punto de cruza` hasta `m`.

- Mutación: en una etapa.
  - Luego de solicitar la <code>P<sub>mi</sub></code> (probabilidad de mutación de un individuo).
  - Luego de solicitar la <code>P<sub>mb</sub></code> (probabilidad de mutación de un bit).
  - Calculamos la `probabilidad de mutación total`.
    - P<sub>m</sub> = P<sub>mi</sub> &bull; P<sub>mb</sub>
  - Generar números aleatorios para cada individuo.
  - Evaluar si el número aleatorio es menor que <code>P<sub>m</sub></code>.
  - Alteración aleatoria del genotipo de un individuo (si vale 1, cambia a 0).

- Poda: Estrategia 1
  - Eliminar las peores soluciones (individuos con peor fitness), comparando con los demás individuos.

- Clonación
  - En caso de una población impar, se clonaría el ultimo individuo a sí mismo.
</details>