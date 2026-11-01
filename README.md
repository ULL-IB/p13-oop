# Práctica 13. Programación Orientada a Objetos

# Factor de ponderación: 10

### Objetivos
Los objetivos de esta práctica son que el alumnado:
- Desarrolle programas sencillos en C++ utilizando programación orientada a objetos, así como todas las características del lenguaje estudiadas anteriormente
- Aprenda a sobrecargar operadores en C++
- Ponga en práctica diferentes formas de relacionar clases en C++

### Rúbrica de evaluación de esta práctica
Se señalan a continuación los aspectos más relevantes (la lista no es exhaustiva) que se tendrán en cuenta a la hora de evaluar esta práctica. Se comprobará que el alumnado:
- Conoce los conceptos expuestos en el material de referencia de esta práctica
- Ha realizado todos los ejercicios propuestos en este enunciado
- Es capaz de escribir programas simples en C++ que resuelvan problemas de complejidad similar a los que se proponen en este documento
- Hace que sus programas se estructuren en torno a diferentes funciones (sean modulares)
- Todos sus programas se estructuran en directorios diferentes, cada uno con un fichero `Makefile` que automatice su compilación
- Utiliza en todos sus programas comentarios adecuados en el formato requerido por [Doxygen](https://www.doxygen.nl/index.html)
- Acredita que es capaz de subir programas a la plataforma [Jutge](https://jutge.org/) para su evaluación
- Ha incluido un comentario prólogo en todos los ficheros (`*.cc`, `*.h`) de sus ejercicios
- Que todos los programas que desarrolla imprimen en pantalla un mensaje indicando la finalidad del programa, así como la información que precisará del usuario para su correcta ejecución
- Hace que todos los programas que se presentan para su evaluación cumplan con los estándares definidos en la [Guía de estilo de Google para C++](https://google.github.io/styleguide/cppguide.html)
- Utiliza siempre identificadores significativos en su programa (para constantes, variables, etc.) y no utiliza nunca identificadores de una única letra, excepto tal vez para las variables que utilice para iterar en un bucle
- Acredita que es capaz de editar ficheros remotos en su VM usando Vi
- Ha realizado todos sus ejercicios en la máquina virtual Ubuntu de la asignatura
- Demuestra que es capaz de ejecutar comandos Linux en su VM

### Ejercicios

- Al realizar los ejercicios cree dentro de su repositorio de esta práctica un directorio diferente para cada uno de los ejercicios. Asigne a cada uno de esos directorios nombres significativos.
- Automatice la compilación del programa correspondiente a cada ejercicio con un fichero `Makefile` independiente para cada programa e inclúyalo en el correspondiente directorio
- Haga que todos los programas tomen su entrada por la línea de comandos y en caso de que se ejecuten sin pasarles el número adecuado de parámetros impriman en pantalla un mensaje indicando el modo correcto de ejecutar el programa.
- El código de cada uno de los programas deberá organizarse de forma modular, es decir haciendo uso de funciones
- Cada función deberá realizar una única tarea y hacerlo correctamente
- El identificador de una función debe reflejar claramente la finalidad de la función

1. Desarrolle una clase `ComputeInt` que permita la realización de diferentes cálculos con números enteros. Incluya al menos los siguientes métodos en la clase:
    
    - `Factorial` que permita calcular el factorial de un número (Problema [Factorial](https://jutge.org/problems/P57474_en) de Jutge)
    - `SumSerie` que calcule la suma de los primeros $n$ términos de la serie: $1 + 2 + 3 + \cdots + n$
    - `IsPrime` que permita determinar si un determinado número es primo (Problema [Primality](https://jutge.org/problems/P48713_en) de Jutge)
    - `IsPerfectPrime` que permita determinar si un determinado número es un primo perfecto (Problema [Perfect primes](https://jutge.org/problems/P90664_en) de Jutge)
    - `AreRelativePrimes` que permita determinar si dos números son mutuamente primos, es decir, si su único divisor común es el 1
      
    La función `main` del programa que usará esta clase podría contener, entre otras, sentencias similares a las siguientes:
    
    ```cpp
    main() {
      ComputeInt compute_integer{10}; 
      std::cout << compute_integer.Factorial() << std::endl; 
      std::cout << compute_integer.SumSerie() << std::endl; 
      std::cout << compute_integer.IsPrime() << std::endl; 
      std::cout << compute_integer.AreRelativePrimes(7) << std::endl; 
    }
    ```

2. Un número racional tiene un numerador y un denominador de la forma $p/q$ donde $p$ es el numerador y $q$ el denominador. Por ejemplo, $1/3$, $3/4$ y $10/4$ son números racionales.
  
    Un número racional no puede tener denominador 0, pero sí puede ser cero el numerador. Todo número entero $n$ es equivalente al racional $n/1.$ Los números racionales se utilizan en cálculos precisos que involucran fracciones. Por ejemplo, $1/3 = 0.33333\cdots$ no puede ser representado de forma precisa en formato de punto flotante utilizando los tipos `float` o `double`. Para obtener resultados precisos es conveniente usar números racionales.
    
    C++ dispone de tipos de datos para enteros y números en punto flotante, pero no para racionales. En este ejercicio se propone el diseño de una clase para representar números racionales. Desarrolle un programa cliente `racionales.cc` que permita operar con números racionales y haga uso de la clase `Racional` que ha de diseñarse. Las siguientes deben tomarse como especificaciones del programa a desarrollar:
    
    Separe el diseño de su clase Racional en dos ficheros, `racional.h` y `racional.cc`, conteniendo respectivamente la declaración y la definición de la clase. La clase `Racional` incluirá al menos métodos para:
    
    - Crear objetos de tipo `Racional` mediante un constructor por defecto y uno parametrizado
    - Escribir (a fichero o por pantalla) un objeto de tipo `Racional`
    - Leer (por teclado o desde fichero) un objeto de tipo `Racional`
    - Sumar dos objetos de tipo `Racional`
    - Restar dos objetos de tipo `Racional`
    - Multiplicar dos objetos de tipo `Racional`
    - Dividir dos objetos de tipo `Racional`
    - Comparar objetos de tipo `Racional`
  
    El programa ha de permitir leer un fichero de texto en el que figuran pares de números racionales separados por espacios de la forma:
    
    ```
    1/3 5/7
    2/4 6/8
    ...
    ```
  
    El programa ha de imprimir en otro fichero de salida todas las operaciones posibles con cada uno de los pares de números del fichero de entrada, de la forma:
    
    ```
    1/3 + 5/7 = 22/21
    1/3 - 5/7 = -8/21
    ...
    2/4 + 6/8 = 40/32
    ...
    ```
  
    Si el programa se ejecuta sin pasar parámetros en la línea de comandos, debemos obtener el siguiente mensaje:
    
    ```
    ./racionales -- Números Racionales
    Modo de uso: ./racionales fichero_entrada fichero_salida
    Pruebe ./racionales --help para más información
    ```
  
    Si el programa se ejecuta pasando como parámetro la opción `--help` se ha de obtener:
    
    ```
    ./racionales -- Números Racionales
    Modo de uso: ./racionales fichero_entrada fichero_salida 
    fichero_entrada: Fichero de texto conteniendo líneas con un par de números racionales: a/b c/d separados por un espacio
    fichero_salida:  Fichero de texto que contendrá líneas con las operaciones realizadas: a/b + c/d = n/m
    ```

3. Diseñe una solución orientada a objetos para el problema [Movements on the ground de Jutge](https://jutge.org/problems/P79784_en) y suba el problema a Jutge para su evaluación.
  
    Su programa deberá basarse en una clase `Robot` a la que dotará de la funcionalidad necesaria para resolver el problema de Jutge. Para que Jutge evalúe su solución tendrá que (contrariamente a lo habitual) escribir todo su código en un único fichero. Incluya en un fichero `robot_simulator_jutge.cc` tanto el código de la clase `Robot` como la función `main()` que instancia un objeto `Robot`. El código de la función `main()` podría ser similar a este:
    
    ```cpp
    /** @brief Robot Client main function */
    int main() {
      const std::pair<int, int> kPosition{0, 0};
      const Bearing kBearing{kNorth};
      Robot robot{kPosition, kBearing};
      std::string sequence;
      getline(std::cin, sequence);
      for (const auto& movement: sequence) {
        ...
      }
      std::pair<int, int> final_position = robot.get_position();
      std::cout << '(' << final_position.first << ", " << final_position.second  << ")\n";
      return 0;
    }
    ```
    
    En la función `main()` se declara un objeto `robot` que se inicializa con una posición (`position`) y una orientación (`bearing`). Para trabajar con las posiciones se utiliza un objeto `position`, que se define usando la clase [`std::pair`](https://en.cppreference.com/w/cpp/utility/pair) de la STL y que, en este caso, se utiliza para almacenar un par de números enteros que define la posición del robot. Las orientaciones que utiliza el robot (*norte, sur, este, oeste*) se definen en el programa con una enumeración `Bearing` cuya definición es la siguiente:
    
    ```cpp
    enum Bearing {kNorth, kEast, kSouth, kWest};
    ```
    
    La función `main()` anterior lee una secuencia de movimientos y, en el bucle `for`, hace que el robot ejecute cada uno de los movimientos de la secuencia. Al final del bucle se imprime la posición final del robot.
    