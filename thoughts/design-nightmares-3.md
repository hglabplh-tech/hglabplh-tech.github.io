- [GoTo top](../index.html)
- [GoTo index](./index.html)
- [GoTo Next](./timelines.html)
- [Go Back](./design-nightmares.html)


# Nightmares of design and coding fails - Part 3 

## Nightmares in ANSI C / C++

### 1\. The pitfalls in pointer arithmetic of ANSI C

Pointer arithmetic in C/C++ is one of the trickiest things in these languages. The problems include pointers to nowhere and missing `free` statements; on many systems, pointers can accidentally be set to storage areas that do not belong to the running application. This fact can lead to hard system errors or, in the case of addressing ports, hardware damage (in newer systems, this storage is normally protected).  

#### A clean example of pointer arithmetic with a structure in a chained list

```c
#include <stdlib.h>
#include <string.h>

typedef struct address {
    char *name;
    char *street;
    char *city;
    int zipcode;
    struct address *back;
    struct address *forward;
} address, *paddress;

/* Helper to allocate and copy a string cleanly in ANSI C */
static char *dup_str(const char *src) {
    char *dst;
    if (!src) {
        return NULL;
    }
    dst = (char *)calloc(strlen(src) + 1, sizeof(char));
    if (dst) {
        strcpy(dst, src);
    }
    return dst;
}

/* Allocates a new address node via calloc and inserts it after 'current' */
paddress insert_after(paddress *head, paddress current,
                      const char *name, const char *street,
                      const char *city, int zipcode) {
    paddress new_node = (paddress)calloc(1, sizeof(address));
    if (!new_node) {
        return NULL;
    }

    new_node->name = dup_str(name);
    new_node->street = dup_str(street);
    new_node->city = dup_str(city);
    new_node->zipcode = zipcode;

    /* Roll back cleanly if any string allocation failed */
    if ((name && !new_node->name) ||
        (street && !new_node->street) ||
        (city && !new_node->city)) {
        free(new_node->name);
        free(new_node->street);
        free(new_node->city);
        free(new_node);
        return NULL;
    }

    /* Insert at head if list is empty or current is NULL */
    if (!*head || !current) {
        new_node->back = NULL;
        new_node->forward = *head;
        if (*head) {
            (*head)->back = new_node;
        }
        *head = new_node;
        return new_node;
    }

    /* Chain after 'current' */
    new_node->forward = current->forward;
    new_node->back = current;

    if (current->forward) {
        current->forward->back = new_node;
    }
    current->forward = new_node;

    return new_node;
}
``` 

Now, the same logic applies if a developer thinks this is too easy and wants it to look fancy. In that manner, he tends to create code that seems very sophisticated, but in reality the code is confusing and bad style. So the result is a real pointer arithmetic horror story.


```c
#include <stdlib.h>
#include <string.h>

typedef struct address {
    char *name;
    char *street;
    char *city;
    int zipcode;
    struct address *back;
    struct address *forward;
} address, *paddress;

/* UNCLEAN: Relies on void* arithmetic (GCC extension), hardcoded memory layout,
   and skips struct padding safety */
paddress insert_after_dirty(paddress *head, paddress current,
                            const char *name, const char *street,
                            const char *city, int zipcode) {
    /* Allocate a raw void* blob instead of a typed struct */
    void *raw = calloc(1, sizeof(address));
    void *cursor = raw;
    char *s;

    if (!raw) {
        return NULL;
    }

    /* 1. Write 'name' at offset 0 via void* arithmetic */
    s = (char *)calloc(strlen(name) + 1, sizeof(char));
    strcpy(s, name);
    *(char **)cursor = s;
    cursor = (void *)((char *)cursor + sizeof(char *)); /* manual byte jump */

    /* 2. Write 'street' at offset +sizeof(char*) */
    s = (char *)calloc(strlen(street) + 1, sizeof(char));
    strcpy(s, street);
    *(char **)cursor = s;
    cursor += sizeof(char *); /* Illegal in strict ANSI C! (void* arithmetic) */

    /* 3. Write 'city' at offset +2*sizeof(char*) */
    s = (char *)calloc(strlen(city) + 1, sizeof(char));
    strcpy(s, city);
    *(char **)cursor = s;
    cursor += sizeof(char *);

    /* 4. Write 'zipcode' and jump over struct alignment padding manually! */
    *(int *)cursor = zipcode;
    /* Trap: On 64-bit systems, 4 bytes of padding sit after 'int' before 'back'.
       Using sizeof(int) instead of sizeof(void*) misaligns the pointers below! */
    cursor += sizeof(void *);

    /* 5. Wire 'back' and 'forward' using raw byte offsets from 'raw' */
    if (!*head || !current) {
        *(void **)cursor = NULL; /* back */
        cursor += sizeof(paddress);
        *(void **)cursor = *head; /* forward */

        if (*head) {
            /* Overwrite (*head)->back using byte offset arithmetic */
            *(void **)((void *)(*head) + sizeof(char *) * 3 + sizeof(void *)) = raw;
        }
        *head = (paddress)raw;
        return (paddress)raw;
    }

    /* forward = current->forward */
    *(void **)(cursor + sizeof(paddress)) = *(void **)((void *)current + sizeof(char *) * 3 + sizeof(void *) * 2);
    /* back = current */
    *(void **)cursor = current;

    if (current->forward) {
        *(void **)((void *)(current->forward) + sizeof(char *) * 3 + sizeof(void *)) = raw;
    }
    *(void **)((void *)current + sizeof(char *) * 3 + sizeof(void *) * 2) = raw;

    return (paddress)raw;
}
```


##### Why This Is a Classic C Horror Story

- **Non-standard void \* arithmetic:** Strict ANSI C (-std=c89 -pedantic or -std=c11 -pedantic) rejects cursor += sizeof(char *) because void is an incomplete type with no size. It only compiles under GNU extensions (-std=gnu11).

- **Silent struct padding corruption:** Because zipcode is a 4-byte int followed by an 8-byte pointer (back) on 64-bit architectures, the compiler inserts 4 invisible padding bytes. If a developer writes cursor += sizeof(int) instead of cursor += sizeof(void *), every pointer afterward is written half-shifted across memory boundaries, causing an immediate segfault.

-  **Fragile coupling to field order:** Reordering two fields in struct address (e.g., moving int zipcode to the top) silently corrupts every pointer offset in the function without a single compiler warning.

- **Strict aliasing violations:** Casting void * to char ** and int * on raw memory breaks C's strict aliasing rules, allowing -O2 compiler optimizations to reorder or delete reads and writes unpredictably.



**NOTE:** Copyright statement
- Harald Glab-Plhak
- Computer Science since 1992
- &copy; Harald Glab-Plhak 2026

