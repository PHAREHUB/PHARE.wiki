
## Définition of a pattern

For a given number of refined particles, the splitting procedure will involve a given set of patterns. The patterns will be identified by a COLOR (which choice is absolutely random). There is thus a bijective relation between color-pattern. Some of these patterns are defined for all dimensions, and some others are not.

For a given pattern, all refined particles are sharing the same weight. They all have a different position (relative to the one of their parent) but this position relies on a given value(s) of delta(s). This position can be provided by a singleton/couple/triplet, depending on the dimension. Here is the nomenclature :

* RED
    - dimension = 1 : (0)
    - dimension = 2 : (0, 0)
    - dimension = 3 : (0, 0, 0)

* GREEN
    - dimension = 1 : (1)
    - dimension = 2 : (1, 0)
    - dimension = 3 : (1, 0, 0)

* BLUE
    - dimension = 2 : (1, 1)
    - dimension = 3 : (1, 1, 0)

* YELLOW
    - dimension = 3 : (1, 1, 1)

* MAGENTA
    - dimension = 2 : (2, 1)
    - dimension = 3 : (2, 1, 0)

* CYAN
    - dimension = 3 : (2, 2, 1)


## 2 examples

* BLUE pattern
    - dimension = 2. The pattern is (1, 1), so there are 4 refined particles, defined for a single delta value that we call `a`. These refined particles are located at
`(-a, -a) (-a, +a) (+a, -a) (+a, +a)`

    - dimension = 3. The pattern is (1, 1, 0) so there are 12 refined particles, also defined for a single delta value that we also call `a`, located at
`(-a, -a, 0) (-a, 0, -a) (0, -a, -a) (-a, 0, +a) (-a, +a, 0) (0, -a, +a) (+a, 0, -a) (+a, -a, 0) (0, +a, -a) (+a, +a, 0) (+a, 0, +a) (0, +a, +a)`

* MAGENTA pattern
    - dimension 2. The pattern is (2, 1) so there are 8 refined particles, defined for two delta values that we call `a` and `b`. These refined particles are located at
`(-a, -b) (-a, +b) (+a, -b) (+a, +b) (-b, -a) (-b, +a) (+b, -a) (+b, +a)`
