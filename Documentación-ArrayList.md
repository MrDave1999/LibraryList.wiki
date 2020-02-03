## <a name="indice"></a> Índice

- [ArrayList](#arraylist)

  - [freeObjectAL](#freeobjectal)
  - [newArrayList](#newarray)
  - [getAL](#getal)
  - [setAL](#setal)
  - [clearAL](#clearal)
  - [setCapacity](#setcapacity)
  - [addAL](#addal)
  - [removeAL](#removeal)
  - [iremoveAL](#iremoveal)
  - [findAL](#findal)
  - [forAL](#foral)

### <a name="arraylist"></a> Funciones(ArrayList):
La forma como se implementó esta estructura de datos, fue a través de un arreglo dinámico de punteros, donde cada puntero del vector apuntaría a la dirección base de un objeto reservado dinámicamente.

#### <a name="freeobjectal"></a> freeObjectAL
 - **Nota**: El identificador `freeObjectAL` es una macro, por lo tanto, cada vez que la uses, en realidad estarás invocando a la función [freeObject](https://github.com/MrDave1999/LibraryList/blob/master/src/MemoryManagement.c#L36).

 - **Descripción:** Libera un objeto de tipo `ArrayList` de forma individual. Adicionalmente, esta función también se encarga de liberar la lista de objetos si es que está creada.

 - **Parámetros:**

   - `objectAL`: Recibe un puntero de tipo `ArrayList`.

 - **Valor de retorno:** -.

 - **Ejemplo de uso:**
```C
typedef struct A { int x; }A;

int main(void)
{
	ArrayList* al = newArrayList();
	ArrayList* al2 = newArrayList();
	ArrayList* al3 = newArrayList();
	for (int i = 0; i != 10; ++i)
	{
		addAL(al, newObject(A));
		if(addAL(al2, newObject(A)))
                    return 1;
	}
	//Libera el objeto ArrayList de manera individual
	freeObjectAL(al3);
	iremoveLK(al, 5);
	freeALL();
	return 0;
}
```

 - [Volver al índice](#indice)

#### <a name="newarray"></a> newArrayList
 - **Nota**: El identificador `newArrayList` es una macro, por lo tanto, cada vez que la uses, en realidad estarás invocando a la función [__new__](https://github.com/MrDave1999/LibraryList/blob/master/src/MemoryManagement.c#L9).

 - **Descripción:** Crea un objeto de tipo `ArrayList`. Los miembros de la estructura `ArrayList` son:

   - `ptr`: Guarda la dirección base (la del primer elemento) de la lista de objetos (internamente se lo implementa como un arreglo de punteros).
   - `capacity`: Obtiene la capacidad máxima de elementos que puede tener la lista.
   - `count`: Obtiene la cantidad de elementos actuales de la lista.

 - **Parámetros:** vacío.

 - **Valor de retorno:** Devuelve `NULL` si la función no pudo asignar memoria, de lo contrario, retornará una dirección de memoria válida para el programa. Esta función también liberará la memoria si llegara ocurrir un fallo de asignación de memoria.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <ArrayList.h>

int main(void)
{
	ArrayList* al = newArrayList();
	if (al == NULL)
	{
		printf("Hubo un error al momento de asignar memoria.");
		return 1;
	}
	printf("Cantidad de elementos: %d\n", al->count);
	printf("Capacidad máxima de elementos: %d\n", al->capacity);
	freeALL();
	return 0;
}
```

 - [Volver al índice](#indice)

#### <a name="getal"></a> getAL
 - **Descripción:** Obtiene la referencia de un determinado objeto a partir de su posición.

 - **Parámetros:** `(ArrayList* al, size_t index)`

   - `ArrayList* al`: Recibe la dirección base de un objeto de tipo `ArrayList`.
   - `size_t index`: Recibe la posición del elemento.

 - **Valor de retorno:** Retorna `NULL` si se ingresó un índice que no existe en la lista, de lo contrario, devuelve la dirección base del objeto.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <ArrayList.h>

struct A
{
	int x;
};

int main(void)
{
	ArrayList* al = newArrayList();
	struct A* a;
	if (addAL(al, newObject(struct A)))
	{
		printf("Hubo una falla en la asignación de memoria");
		return 1;
	}
	if ((a = getAL(al, 5)) != NULL)
		printf("%d\n", a->x);
	else
		printf("Elemento no existe!");
	freeALL();
	return 0;
}
```

 - [Volver al índice](#indice)

#### <a name="setal"></a> setAL
 - **Descripción:** Inserta una nueva referencia de un objeto en una determinada posición de la lista.

 - **Parámetros:** `(ArrayList* al, size_t index, void* newObject)`

   - `ArrayList* al`: Recibe la dirección base de un objeto de tipo `ArrayList`.
   - `size_t index`: Recibe la posición del elemento en la cual se va asignar la nueva referencia de un objeto.
   - `void* newObject`: Recibe la nueva dirección base (referencia) de un objeto.

 - **Valor de retorno:** Retorna `NULL` si se ingresó un índice que no existe en la lista, de lo contrario, devuelve la dirección base del objeto.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <stdlib.h>
#include <ArrayList.h>

struct A
{
	int x;
};

int main(void)
{
	ArrayList* al = newArrayList();
	struct A* a, *aux;
	if (addAL(al, newObject(struct A)))
	{
		printf("Hubo una falla en la asignación de memoria");
		return 1;
	}
	if ((a = newObject(struct A)) == NULL)
	{
		printf("Hubo una falla en la asignación de memoria");
		return 1;
	}
	aux = getAL(al, 0);
	aux->x = 100;
	setAL(al, 0, a);
	a->x = 10;
	printf("x: %d\n", a->x);
	free(aux);//Liberamos la memoria del anterior objeto.
	freeALL();
	return 0;
}
```

 - [Volver al índice](#indice)

#### <a name="clearal"></a> clearAL
 - **Descripción:** Libera la memoria de todos los elementos actuales de una lista de objetos.

 - **Parámetros:** `(void* al)`

   - `void* al`: Recibe la dirección base de un objeto de tipo `ArrayList`, en la cual es necesario para poder liberar la memoria de cada elemento de la lista.

 - **Valor de retorno:** Vacío.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <ArrayList.h>

struct A
{
	int x;
};

void* newA(int x)
{
	struct A* a;
	if ((a = newObject(struct A)) == NULL)
	{
		printf("Hubo una falla en la asignación");
		return NULL;
	}
	a->x = x;
	return a;
}

int main(void)
{
	ArrayList* al = newArrayList();
	addAL(al, newA(10));
	addAL(al, newA(11));
	if (addAL(al, newA(5)))
	{
		printf("Hubo una falla en la asignación de memoria");
		return 1;
	}
	forAL(struct A, a, al)
		printf("%d\n", a->x);
	clearAL(al);
	printf("Cantidad de elementos: %d\n", al->count);//Result: 0
	freeALL();
	return 0;
}
```

 - [Volver al índice](#indice)

#### <a name="setcapacity"></a> setCapacity
 - **Nota:** Esta función crea la lista de objetos en memoria, aunque no haya ninguna referencia de objeto en la lista, además de eso, libera la memoria si llegara a ocurrir un fallo en la asignación de memoria.

 - **Descripción:** Establece la capacidad máxima que puede tener una lista de objetos. 

 - **Parámetros:** `(ArrayList* al, const size_t newCapacity`)

   - `ArrayList* al`: Recibe la dirección base de un objeto de tipo `ArrayList`.
   - `const size_t newCapacity`: Recibe la nueva capacidad máxima de objetos que tendrá la lista. 

 - **Valor de retorno:** Retorna `1` si hubo una falla en la asignación de memoria o si la cantidad de elementos actuales de la lista llega a ser mayor a la nueva capacidad, de lo contrario, devuelve `0`.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <ArrayList.h>

struct X
{
	int a;
};

int main(void)
{
	ArrayList* al = newArrayList();
	if (al == NULL)
		return 1;
	al->capacity = 15;
	addAL(al, newObject(struct X));
	if (addAL(al, newObject(struct X)))
		return 1;
	printf("Count: %d, Capacity: %d\n", al->count, al->capacity);
	if (setCapacity(al, 20))
		return 1;
	printf("Count: %d, Capacity: %d\n", al->count, al->capacity);
	for (int i = 0; i != 18; ++i)
		if (addAL(al, newObject(struct X)))
			return 1;
	printf("Count: %d, Capacity: %d\n", al->count, al->capacity);
	//La capacidad aumentará automáticamente:
	if (addAL(al, newObject(struct X)))
		return 1;
	printf("Count: %d, Capacity: %d\n", al->count, al->capacity);
	/*
		Resultado por pantalla:
		Count: 2, Capacity: 15
		Count: 2, Capacity: 20
		Count: 20, Capacity: 20
		Count: 21, Capacity: 30
	*/
	freeALL();
	return 0;
}
```

 - [Volver al índice](#indice)

#### <a name="addal"></a> addAL
 - **Nota:** La función libera la memoria automáticamente si llegara haber un fallo en la asignación de memoria.

 - **Descripción:** Añade al final de la lista una nueva referencia de un objeto.

 - **Parámetros:** `(ArrayList* al, void* refObject)`

   - `ArrayList* al`: Recibe la dirección base de un objeto de tipo `ArrayList`.
   - `void* newObject`: Recibe la dirección base de cualquier tipo de objeto.

 - **Valor de retorno:** Retorna `1` si hubo una falla en la asignación de memoria, de lo contrario, devuelve `0`.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <ArrayList.h>

struct A
{
	int x;
};

void* newA(int x)
{
	struct A* a;
	if ((a = newObject(struct A)) == NULL)
	{
		printf("Hubo una falla en la asignación");
		return NULL;
	}
	a->x = x;
	return a;
}

int main(void)
{
	ArrayList* al = newArrayList();
	addAL(al, newA(10));
	addAL(al, newA(11));
	addAL(al, newA(55));
	freeALL();
	return 0;
}
```

 - [Volver al índice](#indice)

#### <a name="removeal"></a> removeAL
 - **Nota:** La función comparativa debe retornar `1` o `0` y debe tener únicamente un parámetro de tipo `void*`.
 - **Descripción:** Elimina un determinado elemento de la lista.

 - **Parámetros:** `(ArrayList* al, int(*funcComparator)(void*), const uint8_t option)`

   -  `ArrayList* al`: Recibe la dirección base del objeto de tipo `ArrayList`.
   -  `int(*funcComparator)(void*)`: Recibe la referencia de una función comparativa. Este parámetro es sumamente importante, debido a que, la función `removeAL` internamente invocará dicha función para poder comparar el atributo(miembro) de un objeto con cualquier variable.
   -  `const uint8_t option`: Recibe dos valores, un `ALL` si se quiere eliminar un elemento en la cual aparezca más de una ocasión en la lista. Si recibe `ONE`, la función solo eliminará el primer elemento que aparezca en la lista.

 - **Valor de retorno:** Retorna `1` si el elemento no existe en la lista, de lo contrario, devuelve `0`.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <ArrayList.h>

struct A
{
	int x;
};
int value;

void* newA(int x)
{
	struct A* a;
	if ((a = newObject(struct A)) == NULL)
	{
		printf("Hubo una falla en la asignación");
		return NULL;
	}
	a->x = x;
	return a;
}

int compare(void* p)
{
	return ((struct A*)p)->x == value;
}

int main(void)
{
	ArrayList* al = newArrayList();
	addAL(al, newA(10));
	addAL(al, newA(12));
	addAL(al, newA(10));
	addAL(al, newA(10));
	addAL(al, newA(44));
	if (addAL(al, newA(12)))
		return 1;

	value = 10;
	removeAL(al, compare, ALL);
	value = 12;
	removeAL(al, compare, ONE);
	forAL(struct A, a, al)
		printf("%d\n", a->x);
	/*
		Resultado por pantalla:
		44
		12
	*/
	freeALL();
	return 0;
}
```

 - [Volver al índice](#indice)

#### <a name="iremoveal"></a> iremoveAL
 - **Descripción:** Elimina un determinado elemento de la lista a través de una posición/índice.

 - **Parámetros:** `(ArrayList* al, size_t index)`
   
   - `ArrayList* al`: Recibe la dirección base del objeto de tipo `ArrayList`.
   - `size_t index`: Recibe la posición del elemento a eliminar.

 - **Valor de retorno:** Retorna `1` si el elemento no existe, de lo contrario, devuelve `0`.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <ArrayList.h>

struct A
{
	int x;
};

void* newA(int x)
{
	struct A* a;
	if ((a = newObject(struct A)) == NULL)
	{
		printf("Hubo una falla en la asignación");
		return NULL;
	}
	a->x = x;
	return a;
}

int main(void)
{
	ArrayList* al = newArrayList();
	addAL(al, newA(10));
	addAL(al, newA(12));
	addAL(al, newA(10));
	addAL(al, newA(10));
	addAL(al, newA(44));
	if (addAL(al, newA(12)))
		return 1;
	iremoveAL(al, 0);
	iremoveAL(al, 5);
	iremoveAL(al, 2);
	forAL(A, a, al)
		printf("%d\n", a->x);
	/*
		Resultado:
		12, 10, 44, 12
	*/
	freeALL();
	return 0;
}
```

 - [Volver al índice](#indice)

#### <a name="findal"></a> findAL
 - **Nota:** La función comparativa debe retornar `1` o `0` y debe tener únicamente un parámetro de tipo `void*`.
 - **Descripción:** Busca un determinado elemento en la lista de objetos.

 - **Parámetros:** `ArrayList* al, int(*funcComparator)(void*)`

   - `ArrayList* al`: Recibe la dirección base del objeto de tipo `ArrayList`.
   - `int(*funcComparator)(void*)`: Recibe la referencia de una función comparativa, de esto depende que la función `findAL` pueda buscar el objeto. 

 - **Valor de retorno:** Retorna `NULL` si el objeto no se encuentra en la lista, de lo contrario, devuelve la dirección base del objeto encontrado.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <string.h>
#include <ArrayList.h>

struct Persona
{
	const char* nombre;
	int edad;
};

const char* nname;

void* newPersona(const char* nombre, int edad)
{
	struct Persona* per;
	if ((per = newObject(struct Persona)) == NULL)
	{
		printf("Hubo una falla en la asignación");
		return NULL;
	}
	per->nombre = nombre;
	per->edad = edad;
	return per;
}

int compare(void* p)
{
	return !strcmp(((struct Persona*)p)->nombre, nname) ? (1) : (0);
}

int main(void)
{
	ArrayList* al = newArrayList();
	Persona* per;
	addAL(al, newPersona("David", 5));
	addAL(al, newPersona("Jose", 15));
	addAL(al, newPersona("Pepe", 25));
	addAL(al, newPersona("Josue", 35));
	addAL(al, newPersona("Karina", 45));
	if (addAL(al, newPersona("David", 55)))
		return 1;
	nname = "Karina";
	per = (Persona*)findAL(al, compare);
	printf("Nombre: %s, Edad: %d\n", per->nombre, per->edad);
	nname = "Josue";
	per = (Persona*)findAL(al, compare);
	printf("Nombre: %s, Edad: %d\n", per->nombre, per->edad);
	nname = "Guillermo";
	if (findAL(al, compare) == NULL)
		printf("No se encontro a esa persona en la lista!\n");
	/*
		Resultado por pantalla:
		Nombre: Karina, Edad: 45
		Nombre: Josue, Edad: 35
		No se encontro a esa persona en la lista!
	*/
	freeALL();
	return 0;
}
```

 - [Volver al índice](#indice)

#### <a name="foral"></a> forAL
El identificador `forAL` es un bucle que se lo usa expresamente para recorrer una lista de objetos. 

Por ejemplo, en Java para recorrer un `ArrayList` se lo haría de esta forma:
```Java
for(Persona per : listaPersonas)
{
    System.out.println("Nombre: " + per.getNombre());
}
```
En lenguaje C (usando `ArrayList.h`) sería:
```C
forAL(Persona, per, listaPersonas)
{
    printf("Nombre: ", per->nombre);
}
```

 - [Volver al índice](#indice)
