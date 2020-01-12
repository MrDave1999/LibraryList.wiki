## <a name="indice"></a> Índice

- [Definiciones](#define)
- [ArrayList](#arraylist)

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

- [LinkedList](#linkedlist)

  - [newLinkedList](#newlinked)
  - [getLK](#getlk)
  - [setLK](#setlk)
  - [clearLK](#clearlk)
  - [addLK](#addlk)
  - [removeLK](#removelk)
  - [iremoveLK](#iremovelk)
  - [findLK](#findlk)
  - [forLK](#forlk)

- [MemoryManagement](#memory)

  - [freeALL](#freeall)
  - [newObject](#newobject)

### <a name="define"></a> Definiciones:
```C
#define ALL		(0)
#define ONE		(1)
#define LINKEDLIST	(0)
#define ARRAYLIST	(1)
```

### <a name="arraylist"></a> Funciones(ArrayList):
#### <a name="newarray"></a> newArrayList
#### <a name="getal"></a> getAL
#### <a name="setal"></a> setAL
#### <a name="clearal"></a> clearAL
#### <a name="setcapacity"></a> setCapacity
#### <a name="addal"></a> addAL
#### <a name="removeal"></a> removeAL
#### <a name="iremoveal"></a> iremoveAL
#### <a name="findal"></a> findAL
#### <a name="foral"></a> forAL


### <a name="linkedlist"></a> Funciones(LinkedList):
#### <a name="newlinked"></a> newLinkedList
 - **Nota**: El identificador `newLinkedList` es una macro, por lo tanto, cada vez que uses la macro, en realidad estarás invocando a la función [__newObject__](https://github.com/MrDave1999/LibraryList/blob/master/src/MemoryManagement.c#L20).

 - **Descripción:** Crea un objeto de tipo `LinkedList`. Los miembros de la estructura `LinkedList` son:

   - pBegin: Guarda la referencia del nodo inicial de la lista enlazada.
   - pEnd: Guarda la referencia del nodo final de la lista enlazada.
   - count: Obtiene la cantidad de nodos/elementos actuales de la lista enlazada.

 - **Parámetros:** vacío.

 - **Valor de retorno:** Devuelve `NULL` si la función no pudo asignar memoria, de lo contrario, retornará una dirección de memoria válida para el programa. Esta función también liberará la memoria si llegara ocurrir un fallo de asignación de memoria.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <LinkedList.h>

int main(void)
{
	LinkedList* lk = newLinkedList();
	if (lk == NULL)
	{
		printf("Hubo un error al momento de asignar memoria.");
		return 1;
	}
	printf("Cantidad de nodos: %d\n", lk->count);
	printf("Referencia nodo inicial: %p\n", lk->pBegin);
	printf("Referencia nodo final: %p\n", lk->pEnd);
	freeALL();
	return 0;
}
```

#### <a name="getlk"></a> getLK
 - **Descripción:** Obtiene la referencia de un objeto, a través del nodo.

 - **Parámetros:** `(LinkedList* lk, size_t index)`

   - `LinkedList* lk`: Recibe la dirección de memoria del primer elemento de un objeto de tipo `LinkedList`.
   - `size_t index`: Recibe la posición del nodo.

 - **Valor de retorno:** Retorna `NULL` si se ingresó un índice que no existe en la lista enlazada, de lo contrario, devuelve la dirección base del objeto.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <LinkedList.h>

struct A
{
	int x;
};

int main(void)
{
	LinkedList* lk = newLinkedList();
	struct A* a;
	if (addLK(lk, newObject(struct A)))
	{
		printf("Hubo una falla en la asignación de memoria");
		return 1;
	}
	if ((a = getLK(lk, 5)) != NULL)
		printf("%d\n", a->x);
	else
		printf("Elemento no existe!");
	freeALL();
	return 0;
}
```

#### <a name="setlk"></a> setLK
 - **Descripción:** Inserta una nueva referencia de un objeto en un determinado nodo.

 - **Parámetros:** `(LinkedList* lk, size_t index, void* newObject)`

   - `LinkedList* lk`: Recibe la dirección de memoria del primer elemento de un objeto de tipo `LinkedList`.
   - `size_t index`: Recibe la posición del nodo en la cual se va asignar la nueva referencia de un objeto.
   - `void* newObject`: Recibe la nueva dirección base (referencia) de un objeto.

 - **Valor de retorno:** Retorna `NULL` si se ingresó un índice que no existe en la lista enlazada, de lo contrario, devuelve la dirección base del objeto.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <stdlib.h>
#include <LinkedList.h>

struct A
{
	int x;
};

int main(void)
{
	LinkedList* lk = newLinkedList();
	struct A* a, *aux;
	if (addLK(lk, newObject(struct A)))
	{
		printf("Hubo una falla en la asignación de memoria");
		return 1;
	}
	if ((a = newObject(struct A)) == NULL)
	{
		printf("Hubo una falla en la asignación de memoria");
		return 1;
	}
	aux = getLK(lk, 0);
	aux->x = 100;
	setLK(lk, 0, a);
	a->x = 10;
	printf("x: %d\n", a->x);
	free(aux);//Liberamos la memoria del anterior objeto.
	freeALL();
	return 0;
}
```

#### <a name="clearlk"></a> clearLK
 - **Descripción:** Libera la memoria de todos los nodos actuales de una lista enlazada.

 - **Parámetros:** `(void* lk)`

   - `void* lk`: Recibe la dirección base de un objeto de tipo `LinkedList`, en la cual es necesario para poder liberar la memoria de cada nodo.

 - **Valor de retorno:** Vacío.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <LinkedList.h>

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
	LinkedList* lk = newLinkedList();
	addLK(lk, newA(10));
	addLK(lk, newA(11));
	if (addLK(lk, newA(5)))
	{
		printf("Hubo una falla en la asignación de memoria");
		return 1;
	}
	forLK(struct A, a, lk)
		printf("%d\n", a->x);
	clearLK(lk);
	printf("Cantidad de elementos: %d\n", lk->count);//Result: 0
	freeALL();
	return 0;
}
```

#### <a name="addlk"></a> addLK
 - **Descripción:** Añade al final de la lista enlazada una nueva referencia de un objeto.

 - **Parámetros:** `(LinkedList* lk, void* newObject)`

   - `LinkedList* lk`: Recibe la dirección base de un objeto de tipo `LinkedList`.
   - `void* newObject`: Recibe la dirección base de cualquier tipo de objeto.

 - **Valor de retorno:** Retorna `NULL` si hubo una falla en la asignación de memoria, de lo contrario, devuelve la dirección base (la del primer elemento) del objeto.

 - **Ejemplo de uso:**
```
#include <stdio.h>
#include <LinkedList.h>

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
	LinkedList* lk = newLinkedList();
	addLK(lk, newA(10));
	addLK(lk, newA(11));
	addLK(lk, newA(55));
	freeALL();
	return 0;
}
```

#### <a name="removelk"></a> removeLK
 - **Descripción:** Elimina un determinado nodo de la lista enlazada.

 - **Parámetros:** `(LinkedList* lk, int(*funcComparator)(void*), const uint8_t option)`

   -  `LinkedList* lk`: Recibe la dirección base del objeto de tipo `LinkedList`
   -  `int(*funcComparator)(void*)`: Recibe la referencia de una función comparativa. Este parámetro es sumamente importante, debido a que, la función `removeLK` internamente invocará dicha función para poder comparar el atributo(miembro) de un objeto con cualquier variable.
   -  `const uint8_t option`: Recibe dos valores, un `ALL` si se quiere eliminar un elemento en la cual aparezca más de una ocasión en la lista. Si recibe `ONE`, la función solo eliminará el primer elemento que aparezca en la lista.

 - **Valor de retorno:** Retorna `1` si el elemento no existe en la lista, de lo contrario, devuelve `0`.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <LinkedList.h>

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
	LinkedList* lk = newLinkedList();
	addLK(lk, newA(10));
	addLK(lk, newA(12));
	addLK(lk, newA(10));
	addLK(lk, newA(10));
	addLK(lk, newA(44));
	if (addLK(lk, newA(12)))
		return 1;

	value = 10;
	removeLK(lk, compare, ALL);
	value = 12;
	removeLK(lk, compare, ONE);
	forLK(struct A, a, lk)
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

#### <a name="iremovelk"></a> iremoveLK
 - **Descripción:** Elimina un determinado nodo de una lista enlazada a través de una posición/índice.

 - **Parámetros:** `(LinkedList* lk, size_t index)`
   
   - `LinkedList* lk`: Recibe la dirección base del objeto de tipo `LinkedList`.
   - `size_t index`: Recibe la posición del nodo a eliminar.

 - **Valor de retorno:**

 - **Ejemplo de uso:**
#### <a name="findlk"></a> findLK
 - **Descripción:**

 - **Parámetros:**

 - **Valor de retorno:**

 - **Ejemplo de uso:**
#### <a name="forlk"></a> forLK


### <a name="memory"></a> MemoryManagament:
#### <a name="freeall"></a> freeALL
 - **Descripción:**

 - **Parámetros:**

 - **Valor de retorno:**

 - **Ejemplo de uso:**
#### <a name="newobject"></a> newObject
 - **Descripción:**

 - **Parámetros:**

 - **Valor de retorno:**

 - **Ejemplo de uso:**