### MemoryManagament:
La manera como se implementó la administración de memoria del `LinkedList` y `ArrayList` fue a través de una lista enlazada simple, donde cada nodo tendría un puntero en la cual apuntaría a la dirección base de un objeto de tipo `LinkedList` o `ArrayList`. De este modo se pudo registrar todas las referencias de cada estructura de datos utilizada en el programa, para que cuando termine su ejecución se libere de forma general sin la necesidad que el usuario se preocupe por la liberación de memoria de forma individual.

#### freeALL
 - **Descripción:** Libera todos los recursos de memoria. Esta función se encarga de liberar todas las estructuras de datos que estén en la RAM, también libera los objetos de tipo `LinkedList` y `ArrayList`.

 - **Parámetros:** Vació.

 - **Valor de retorno:** Vacío.

 - **Ejemplo de uso:**
```C
#include <ArrayList.h>
#include <LinkedList.h>

struct B
{
	int x, y;
};

int main(void)
{
	LinkedList* lk = newLinkedList();
	ArrayList* al = newArrayList();
	addAL(al, newObject(struct B));
	addAL(al, newObject(struct B));
	addLK(lk, newObject(struct B));
	addLK(lk, newObject(struct B));
	freeALL();
	return 0;
}
``` 

#### newObject
 - **Nota**: El identificador `newObject` es una macro, por lo tanto, cada vez que la uses, en realidad estarás invocando a la función [__newObject__](https://github.com/MrDave1999/LibraryList/blob/master/src/MemoryManagement.c#L20).

 - **Descripción:** Crea un objeto dinámico de cualquier tipo.

 - **Parámetros:** `(type)`

   - `type`: Recibe el nombre de una estructura.

 - **Valor de retorno:** Retorna `NULL` si hubo una falla en la asignación de memoria, de lo contrario, devuelve la dirección base del objeto.

 - **Ejemplo de uso:**
```C
#include <stdio.h>
#include <ArrayList.h>
#include <LinkedList.h>

struct B
{
	int x, y;
};

void* newB(int x, int y)
{
	B* b;
	if ((b = newObject(struct B)) == NULL)
	{
		printf("Error: No se pudo reservar memoria.");
		return NULL;
	}
	b->x = x;
	b->y = y;
	return b;
}

int main(void)
{
	LinkedList* lk = newLinkedList();
	ArrayList* al = newArrayList();
	addAL(al, newB(1, 24));
	addAL(al, newB(12, 25));
	addLK(lk, newB(13, 25));
	addLK(lk, newB(14, 26));
	freeALL();
	return 0;
} 
```