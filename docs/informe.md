# SymExpr — Evaluador de expresiones y árboles con tipos recursivos en Haskell

**Informe del proyecto final de Programación Declarativa: SymExpr**

- **Autor:** Adrián Xavier Brioso Jurado ([@AxAvier7](https://github.com/AxAvier7))
- **Grupo:** C311
- **Asignatura:** Programación Declarativa, 2026-27
- **Repositorio:** <https://github.com/AxAvier7/Proyecto-Declarativa>

## Resumen

Este informe describe un evaluador de expresiones aritméticas y simbólicas
implementado en Haskell, sin librerías externas. El núcleo es un tipo algebraico
recursivo, `Expr`, sobre el que se definen evaluación con y sin ambiente,
simplificación, derivación simbólica e impresión con paréntesis mínimos. Como
segundo ejemplo de tipo recursivo se incluye un árbol binario de búsqueda
polimórfico. El proyecto se acompaña de una suite de 75 aserciones y de un menú
interactivo. El informe justifica las decisiones de diseño, sitúa el trabajo en
el paradigma declarativo y compara la solución funcional con un enfoque
imperativo. Los resultados muestran que el enfoque funcional permite
expresar las transformaciones de forma concisa y verificable; las principales
limitaciones son la división entera, la simplificación parcial y la ausencia de
un parser de entrada.

## 1. Introducción

Manipular expresiones matemáticas mediante un programa plantea un problema adecuado para la programación declarativa: la estructura de la expresión se presta a un tipo recursivo, y las operaciones sobre ella se describen mediante funciones puras. Un enfoque imperativo requeriría representar el árbol con estructuras mutables, recorrerlo con bucles y gestionar el estado de la evaluación de forma explícita. El enfoque funcional permite, en cambio, escribir una ecuación por constructor y dejar que el pattern matching seleccione el caso correspondiente.

El objetivo del proyecto es construir un pequeño lenguaje de expresiones con cinco operaciones: evaluar, simplificar, derivar, imprimir de forma legible y recorrer un árbol binario de búsqueda. Las expresiones se construyen con los constructores del tipo `Expr`. Tampoco se usan números racionales ni librerías externas: todo el código depende solo de `base` y del toolchain de GHC.

El informe presenta el marco teórico, el diseño, la implementación, las pruebas,
la evaluación perezosa y la comparación con un enfoque imperativo, y termina con
las conclusiones y las limitaciones del trabajo.

## 2. Marco teórico

### 2.1. Programación declarativa frente a programación imperativa

La programación imperativa describe un cálculo como una secuencia de cambios de
estado: variables mutables, asignaciones, condicionales y bucles. La programación declarativa, en cambio, describe *qué* se quiere obtener y deja en segundo plano el *cómo* se calcula. Haskell pertenece a este segundo grupo: es un lenguaje declarativo y funcional [1, 2, 3].

La diferencia se aprecia al recorrer una estructura recursiva: un programa
imperativo usa índices o una pila explícita, mientras que uno funcional aplica
pattern matching y recursividad sobre los hijos. `evalCon`, por ejemplo, no recorre
una lista de instrucciones: combina los resultados de las subexpresiones.

| Enfoque imperativo | Enfoque declarativo |
|---|---|
| Estado mutable y asignaciones | Valores inmutables y expresiones |
| Bucles `for`/`while` | Recursividad estructural y funciones de orden superior |
| El orden de los pasos es explícito | El orden lo determina el motor de evaluación |
| Los efectos laterales son habituales | Los efectos se aíslan o se evitan |

### 2.2. Programación funcional y estilo imperativo

Haskell es un lenguaje funcional: el programa se compone de funciones puras,
con tipos estáticos y evaluación no estricta [2]. Frente al estilo imperativo,
una función como `evalCon` no modifica variables ni recorre una estructura con
un bucle: recibe un ambiente inmutable y devuelve un valor, posiblemente
envuelto en `Maybe`.

El estilo imperativo suele representar el ambiente como una estructura mutable,
usar bucles y señalar los errores con excepciones. El estilo funcional expresa
el mismo cálculo con recursividad, pattern matching y composición. Esta diferencia
se retoma en la sección 7.

### 2.3. Conceptos aplicados en el proyecto

**Transparencia referencial.** Una función es pura si el mismo argumento produce
siempre el mismo resultado y no tiene efectos laterales. En el proyecto, todas
las funciones de `src/` son puras: `simplificar (Suma (Lit 0) (Var "x"))`
siempre devuelve `Var "x"`, y `eval (Suma (Lit 2) (Lit 3))` siempre devuelve
`Just 5`. La entrada y la salida se concentran en `app/Main.hs`, dentro del tipo
`IO`. Esta transparencia permite razonar ecuacionalmente sobre las definiciones.

**Recursividad estructural.** Las funciones recorren el tipo algebraico y llaman a
sí mismas sobre subexpresiones o subárboles. `evalCon` recurre sobre los hijos de
cada operador; `deriv` aplica las reglas de derivación de forma estructural;
`elems` recorre el árbol en orden. No hay bucles explícitos.

**Tipos algebraicos y clases.** `Expr` es un tipo suma de productos recursivo, y
`Arbol a` es un tipo recursivo polimórfico. Las cláusulas `deriving (Show, Eq)`
generan representaciones textuales e igualdad estructural, necesarias para la
depuración y las pruebas. `insertar` y `contiene` exigen `Ord a` porque el árbol
necesita comparar sus elementos. `Expr` no deriva `Ord`: no hace falta un orden
total de expresiones para las operaciones del proyecto.

**Funciones de orden superior y composición.** `foldr insertar Vacio [...]`
construye el árbol de demostración; `mapM_` imprime el listado del menú;
`filter` y `length` se usan en la suite. La composición permite definir
`variables = nub . vars` y expresar `derivar` como la composición de la regla
estructural `deriv` con `simplificar`.

## 3. Diseño

### 3.1. El tipo `Expr`

El núcleo del proyecto es el siguiente tipo algebraico:

```haskell
data Expr
    = Lit Integer
    | Var String
    | Suma Expr Expr
    | Resta Expr Expr
    | Mult Expr Expr
    | Div Expr Expr
    deriving (Show, Eq)
```

Se trata de un tipo suma de productos: cada constructor representa una forma
sintáctica y contiene los datos necesarios para reconstruirla. `Lit` y `Var` son
las hojas; los otros cuatro constructores son nodos binarios. La definición es
recursiva porque cada operador contiene dos subexpresiones del mismo tipo. Esta
estructura es la que permite escribir una ecuación por constructor y delegar en
la recursividad el recorrido de los hijos.

`deriving (Show, Eq)` aporta dos capacidades. `Show` facilita la depuración y
las sesiones de GHCi, aunque la presentación al usuario se hace con `pretty`.
`Eq` permite comparar expresiones estructuralmente en las pruebas, sin escribir
un comparador manual. No se deriva `Ord` para `Expr` porque el proyecto no
necesita ordenar expresiones; en cambio, el árbol sí exige `Ord a` para sus
elementos.

### 3.2. Organización modular

El proyecto separa representación, transformación, presentación y E/S:

```text
Expr
 ├── Pretty
 ├── Simplificar
 │    └── Derivar
 ├── Arbol
 └── Main (usa Expr, Pretty, Simplificar, Derivar y Arbol)
tests/Pruebas (usa todos los módulos)
```

| Módulo | Responsabilidad |
|---|---|
| `Expr` | Representación del lenguaje, evaluación y variables |
| `Pretty` | Presentación con paréntesis mínimos |
| `Simplificar` | Transformaciones algebraicas y conteo de nodos |
| `Derivar` | Derivación simbólica que reutiliza `Simplificar` |
| `Arbol` | BST polimórfico como segundo tipo recursivo |
| `Main` | Menú, lectura de entrada y salida por consola |
| `Pruebas` | Verificación de todos los módulos |

La dirección de las dependencias es importante: `Expr` no importa ningún otro
módulo del proyecto; `Pretty` y `Simplificar` dependen solo de `Expr`; `Derivar`
depende de `Expr` y `Simplificar`; `Arbol` es independiente; y `Main` actúa como
capa de orquestación. Esta separación permite probar el núcleo sin ejecutar el
menú y mantiene la E/S fuera de las funciones puras.

### 3.3. Decisiones de diseño

**`Maybe` en lugar de excepciones.** Una variable libre o una división por cero
son fallos esperables. `Nothing` los hace explícitos y obliga al consumidor a
decidir; además, `aplicar2` propaga el fallo sin repetir comprobaciones.

**División entera con `div`.** Se mantiene `Integer` y se documenta que `div`
redondea hacia menos infinito: `7 / 2` es `3` y `(-7) / 2` es `-4`.

**Variables antes de evaluar.** `variables` obtiene los nombres distintos en
orden de primera aparición. El menú pregunta solo por los que aparecen: `2 + 3`
no pide datos y `x + y` pide exactamente `x` e `y`.

**Simplificar antes de imprimir la derivada.** `derivar` devuelve
`simplificar (deriv v e)`, así que `x * x` se imprime como `x + x` y no como un
árbol intermedio lleno de productos por uno. `pretty` no simplifica: es un
formateador puro. El menú conserva una opción para mostrar el antes y el después
de `simplificar`.

**`readMaybe` en la entrada.** El menú lee enteros con `readMaybe` y convierte
las entradas inválidas en mensajes controlados. No se usa `read` directamente,
porque una entrada no numérica produciría una excepción.

## 4. Implementación

### 4.1. Evaluación: `eval` y `evalCon`

`eval` evalúa una expresión cerrada y `evalCon` recibe un ambiente con pares
nombre-valor:

```haskell
eval :: Expr -> Maybe Integer
eval = evalCon []

evalCon :: [(String, Integer)] -> Expr -> Maybe Integer
evalCon _   (Lit n)     = Just n
evalCon env (Var x)     = lookup x env
evalCon env (Suma a b)  = aplicar2 (+) (evalCon env a) (evalCon env b)
evalCon env (Resta a b) = aplicar2 (-) (evalCon env a) (evalCon env b)
evalCon env (Mult a b)  = aplicar2 (*) (evalCon env a) (evalCon env b)
evalCon env (Div a b)   =
    case evalCon env b of
        Nothing -> Nothing
        Just 0  -> Nothing
        Just y  -> (`div` y) <$> evalCon env a
```

La evaluación sigue la estructura del tipo: un literal se devuelve tal cual; una
variable se busca con `lookup`; una operación combina las evaluaciones de sus
hijos. `aplicar2` propaga `Nothing` si alguna subexpresión falla. En `Div` se
evalúa primero el divisor: si es cero, se devuelve `Nothing`; en caso contrario
se divide el numerador con `div`. Si el ambiente repite un nombre, `lookup`
devuelve la primera aparición.

Así, `1 / 0` no lanza una excepción: devuelve `Nothing`, y el consumidor
distingue “sin resultado” de “resultado cero”.

### 4.2. Impresión legible: `pretty`

`pretty` convierte una expresión en texto sin usar el `Show` derivado. Para
evitar paréntesis innecesarios, asigna precedencias: los átomos tienen 8, la
suma y la resta 6, y la multiplicación y la división 7. El hijo izquierdo se
imprime con la precedencia del operador y el derecho con una unidad más, salvo
en `Suma` y `Mult`, donde la asociatividad permite omitir paréntesis.

```haskell
prettyPrec :: Int -> Expr -> String
prettyPrec ctx e
  | precedencia e < ctx = "(" ++ prettyPrec 0 e ++ ")"
  | otherwise = case e of
      Lit n     -> if n < 0 && ctx > 0 then "(" ++ show n ++ ")" else show n
      Var x     -> x
      Suma a b  -> prettyPrec 6 a ++ " + " ++ prettyPrec 6 b
      Resta a b -> prettyPrec 6 a ++ " - " ++ prettyPrec 7 b
      Mult a b  -> prettyPrec 7 a ++ " * " ++ prettyPrec 7 b
      Div a b   -> prettyPrec 7 a ++ " / " ++ prettyPrec 8 b
```

El resultado distingue `1 + 2 * 3` de `(1 + 2) * 3` sin añadir paréntesis de
más. Los literales negativos se envuelven cuando aparecen dentro de otra
operación, como en `(-2) * x`.

### 4.3. Simplificación

`simplificar` recorre la expresión de abajo hacia arriba: primero simplifica los
hijos y después aplica las reglas al nodo. Las reglas incluyen el plegado de
constantes, las identidades con 0 y 1, y las cancelaciones `x - x = 0` y
`x / x = 1`. Esta última solo se aplica cuando `x` no es el literal cero, porque
la cancelación no es válida en ese caso.

```haskell
simplificar (Div a b) =
  let a' = simplificar a
      b' = simplificar b
  in case (a', b') of
       (_, Lit 1) -> a'
       (x, y)
         | x == y && x /= Lit 0 -> Lit 1
       (Lit 0, y)
         | y /= Lit 0 -> Lit 0
       (Lit x, Lit y)
         | y /= 0 -> Lit (x `div` y)
       _ -> Div a' b'
```

La función es idempotente, no aumenta el número de nodos y nunca evalúa una
división por cero: `Div e (Lit 0)` se deja tal cual. La limitación principal es
que no combina términos semejantes ni factoriza; por ejemplo, `x + x` no se
transforma en `2 * x`. `contarNodos` permite comprobar en las pruebas que la
simplificación no hace crecer la expresión.

### 4.4. Derivación simbólica

`deriv` aplica las reglas de derivación de forma estructural y `derivar`
simplifica el resultado:

```haskell
deriv :: String -> Expr -> Expr
deriv _ (Lit _) = Lit 0
deriv v (Var y)
  | y == v = Lit 1
  | otherwise = Lit 0
deriv v (Suma a b) = Suma (deriv v a) (deriv v b)
deriv v (Resta a b) = Resta (deriv v a) (deriv v b)
deriv v (Mult a b) =
  Suma (Mult (deriv v a) b) (Mult a (deriv v b))
deriv v (Div a b) =
  Div (Resta (Mult (deriv v a) b) (Mult a (deriv v b)))
      (Mult b b)

derivar :: String -> Expr -> Expr
derivar v e = simplificar (deriv v e)
```

La derivada de un literal es cero; la de una variable es uno si coincide con la
variable de derivación y cero en otro caso. La suma y la resta se derivan
término a término. El producto sigue la regla `(u * v)' = u' * v + u * v'` y el
cociente la regla `(u / v)' = (u' * v - u * v') / (v * v)`.

La simplificación posterior es la que elimina los productos por cero y por uno.
Por eso `derivar "x" (Mult (Var "x") (Var "x"))` produce
`Suma (Var "x") (Var "x")`, que `pretty` muestra como `x + x`. No se combinan
términos semejantes: la convención es simbólica y preserva la estructura de la
regla aplicada.

### 4.5. Árbol binario de búsqueda

El segundo tipo recursivo es un árbol binario de búsqueda polimórfico:

```haskell
data Arbol a
  = Vacio
  | Nodo a (Arbol a) (Arbol a)
  deriving (Show, Eq)

insertar :: Ord a => a -> Arbol a -> Arbol a
insertar x Vacio = Nodo x Vacio Vacio
insertar x (Nodo y izq der)
  | x < y     = Nodo y (insertar x izq) der
  | x > y     = Nodo y izq (insertar x der)
  | otherwise = Nodo y izq der
```

`insertar` respeta el orden del BST e ignora los duplicados. `contiene` baja
por la izquierda o por la derecha según la comparación y no convierte el árbol
en una lista. `elems` realiza un recorrido in-order con un acumulador, de modo
que devuelve los valores en orden creciente sin concatenar listas en cada nodo.
El tipo es polimórfico y funciona igual con `Int` que con `String`, siempre que
el elemento tenga una instancia de `Ord`.

### 4.6. Ejemplos de uso en GHCi

Las siguientes salidas se obtuvieron con GHCi 9.10.3, cargando los módulos con
`ghci -isrc` y ejecutando `:module + Expr Pretty Simplificar Derivar Arbol`.

Evaluación y fallo controlado:

```text
ghci> eval (Suma (Lit 2) (Lit 3))
Just 5
ghci> evalCon [("x", 4)] (Mult (Var "x") (Lit 3))
Just 12
ghci> eval (Div (Lit 1) (Lit 0))
Nothing
ghci> eval (Var "x")
Nothing
```

Impresión legible, simplificación y derivación:

```text
ghci> pretty (Suma (Lit 1) (Mult (Lit 2) (Lit 3)))
"1 + 2 * 3"
ghci> pretty (Mult (Suma (Lit 1) (Lit 2)) (Lit 3))
"(1 + 2) * 3"
ghci> simplificar (Suma (Lit 0) (Mult (Lit 1) (Var "x")))
Var "x"
ghci> pretty (derivar "x" (Mult (Var "x") (Var "x")))
"x + x"
ghci> pretty (derivar "x" (Div (Lit 1) (Var "x")))
"(-1) / (x * x)"
```

Árbol binario de búsqueda y evaluación perezosa:

```text
ghci> let a = foldr insertar Vacio [5, 3, 7, 1, 4 :: Int]
ghci> elems a
[1,3,4,5,7]
ghci> contiene 4 a
True
ghci> contiene 9 a
False
ghci> take 2 (elems a)
[1,3]
```

## 5. Pruebas

La suite no usa frameworks externos. Define un helper `verifica` que imprime
`OK` o `FALLO`, devuelve un `Bool` y permite ejecutar todas las aserciones
aunque alguna falle. Al final se cuentan las aprobadas y las fallidas; si hay
algún fallo, `exitFailure` termina con código distinto de cero.

| Grupo | Aserciones |
|---|---:|
| `eval` | 10 |
| `evalCon` | 7 |
| `variables` | 6 |
| `pretty` | 6 |
| `simplificar` | 17 |
| `derivar` | 14 |
| `Arbol` | 15 |
| **Total** | **75** |

Los casos incluyen división por cero, variable ausente, árbol vacío, duplicados,
literales negativos, idempotencia de `simplificar` y conservación del tamaño.
La suite se puede ejecutar sin generar un ejecutable:

```powershell
runghc -isrc tests/Pruebas.hs
```

La salida final real es:

```text
Total: 75
OK: 75
Fallos: 0
Resultado: todas las pruebas pasaron.
```

El código de salida es `0`. La sesión de GHCi documentada en
`docs/pruebas-ghci.md` complementa la suite con consultas de tipos y ejemplos
interactivos.

## 6. Evaluación perezosa

Haskell evalúa por demanda: un argumento no se calcula hasta que su valor es
necesario. Esta estrategia, conocida como *call-by-need* o evaluación perezosa,
permite componer funciones sin materializar resultados intermedios y posibilita
estructuras potencialmente infinitas [2].

En este proyecto no se usan listas infinitas, porque el dominio son expresiones
y árboles finitos. Sin embargo, la pereza sí aparece en varios puntos:

- `elems` devuelve los valores del árbol como una lista; `take 2 (elems a)`
  produce `[1,3]` sin recorrer el árbol completo.
- `lookup` se detiene en la primera aparición de la variable.
- En `Div`, si el divisor falla, el numerador no se evalúa; el pattern matching
  sobre `Maybe` evita trabajo innecesario.

## 7. Comparación con un enfoque imperativo

### 7.1. Estado, iteración y efectos

Un evaluador imperativo representaría el árbol con nodos mutables y usaría una
pila o un bucle para recorrerlo. El ambiente sería un mapa mutable, y la división
por cero se manejaría con una excepción o con un código de error. El programa
describiría paso a paso cómo actualizar esas estructuras.

El enfoque funcional describe el resultado de cada constructor. `evalCon` recibe
un ambiente inmutable y devuelve `Maybe Integer`; no hay asignaciones ni bucles.
La recursividad estructural sustituye al recorrido explícito y `Maybe` sustituye a
la excepción. Podría escribirse un evaluador imperativo equivalente con una pila
explícita y un diccionario mutable, pero razonar sobre él exigiría considerar el
estado intermedio de la pila y del diccionario.

### 7.2. Tabla comparativa

| Aspecto | Haskell (proyecto) | Enfoque imperativo |
|---|---|---|
| Representación | ADT `Expr` inmutable | Nodos mutables o estructuras con punteros |
| Ambiente | Lista inmutable de pares | Diccionario mutable |
| Recorrido | Recursividad estructural | Bucles y pila explícita |
| Fallo | `Maybe Integer` | Excepción o código de error |
| Control | Pattern matching y HOFs | Condicionales y asignaciones |
| Efectos | Aislados en `IO` | Presentes en todo el cálculo |
| Razonamiento | Sustitución ecuacional | Estado intermedio y trazas |
| División | `div` entera con `Nothing` | `div` con comprobación o excepción |

### 7.3. Valoración

Ambos enfoques pueden producir el mismo resultado. La diferencia está en cómo se
organiza el conocimiento: el funcional expresa transformaciones puras y permite
razonar por sustitución; el imperativo hace explícito el estado y el orden de
los pasos. Para este proyecto, la inmutabilidad y el tipado facilitan las pruebas
y evitan efectos laterales accidentales; el coste es una mayor dependencia de la
recursividad y de estructuras persistentes.

## 8. Conclusiones, limitaciones y trabajo futuro

El proyecto consigue un núcleo funcional pequeño pero completo: expresiones con
evaluación total basada en `Maybe`, impresión con paréntesis mínimos,
simplificación, derivación simbólica y un árbol binario de búsqueda
polimórfico. La separación en módulos mantiene la E/S fuera del núcleo y permite
verificar cada pieza con 75 aserciones, ejecutables con GHC o `runghc`.

Como trabajo futuro se pueden añadir un parser, la agrupación de términos semejantes, un tipo racional y un árbol balanceado. 

En conjunto, el proyecto aplica los conceptos del curso y muestra la diferencia entre describir transformaciones puras y modificar estado paso a paso.

## Referencias

1. Banas, D. “Haskell Tutorial”. YouTube, 2015.
   <https://youtu.be/02_H3LjqMr8>
2. Lipovača, M. *Learn You a Haskell for Great Good!*
   <https://learnyouahaskell.github.io/chapters.html>
3. Material del curso. *Conferencias 1–9*, Programación Declarativa, 2026.
