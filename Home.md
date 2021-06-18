La lógica para solucionar el problema fue la siguiente:

1. Considerando que por cada letra, se hace una multiplicación por 23 y se suma el valor correspondiente a la posición de dicha letra dentro del diccionario, creé una función recursiva(la llamé UnHash(int hash, string cadena)) que recibe un número (que representa el valor hash de la cadena) y una cadena (que almacena las letras conforme son desencriptadas).

2. Cada vez que entra a la función UnHash, obtengo una array de 13 posiciones (el número de caracteres del diccionario). En cada posición se agrega el valor del hash - la posición del 0 al 12.

3. Teniendo dicho arreglo, lo recorro y obtengo el módulo (%), en el momento que detecto un módulo == 0, obtengo la diferencia entre el parámetro hash y el valor del array en la posición actual, así como también divido el valor en esa posición entre 23 y asigno el resultado al parámetro hash; en este punto, interrumpo el ciclo y me salgo.

4. Teniendo ya la diferencia, obtengo el caracter del diccionario en la posición equivalente a la diferencia; en este punto he obtenido el caracter y lo concateno al parámetro cadena.

5. Valido si el valor de hash > 11, en cuyo caso invoco de nuevo (de manera recursiva) al método UnHash. Si el valor de hash <= 11, retorno la cadena, el cual en dicho punto, ya debe estar completa.
