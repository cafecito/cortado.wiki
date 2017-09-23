# cortado
Enhanced operators for list of strings and numerics


##Suported Operators

```
+++ add or concatenate`

*** multiply

--- substract

||| divide

@@@ implode list to string

\#\#\# concatenate imploded list```


##Performing Basic Arithmetic Operators
To get started we will perform operation 1000/(X+2) on each element of a list.
```scala
import com.cafecito.cortado.core.Cortado._

val numbers = List(1,40,6)
1000|||(numbers+++2)
avaluated to numbers: List[Int] = List(1, 40, 6)```
