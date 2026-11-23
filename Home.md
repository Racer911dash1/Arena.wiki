# List of Functions

### arena_build
Function prototype: `void arena_build(t_arena *arena)`

The very first function to call before any other, as values are otherwise uninitialized, which can segfault the program.
```c
#include "arena/arena.h"

int main(void)
{
	t_arena arena;

	arena_build(&arena);
	arena_malloc(&arena, 42); // this is fine
	arena_destroy(&arena);
}
```

### arena_calloc
Function prototype: `void *arena_calloc(t_arena *arena, size_t num, size_t size)`

Similar to the standard calloc() function.

### arena_destroy
Function prototype: `void arena_destroy(t_arena *arena)`

Free all allocated memory of the arena. This function should be called in the same scope as the declaration of the variable.
### arena_malloc
Function prototype: `void *arena_malloc(t_arena *arena, size_t size)`

Similar to the standard malloc() function.
```c
#include "arena/arena.h"
#include <stdio.h>
#include <string.h>

int main()
{
	t_arena arena;
	char *ptr1;
	char *ptr2;
	char *ptr3;

	arena_build(&arena);

	ptr1 = arena_malloc(&arena, 6);
	strcpy(ptr1, "Hello");

	ptr2 = arena_malloc(&arena, 19);
	strcpy(ptr2, "A different string");

	ptr3 = arena_malloc(&arena, 6);
	strcpy(ptr3, "world");

	printf("%s %s %s\n", ptr1, ptr2, ptr3);

	arena_destroy(&arena);
}
```
Output
```console
Hello A different string world
```

### arena_strdup
Function protoype: `char *arena_strdup(t_arena *arena, const char *str)`

Similar to the standard strdup() function.

### arena_strjoin
Function prototype: `char *arena_strjoin(t_arena *arena, const char *leftstr, const char *rightstr)`

Join two strings into a single string.
```c
#include "arena/arena.h"
#include <stdio.h>

int main(void)
{
	t_arena arena;
	char *first_str = "I've reattached ";
	char *second_str = "this string";
	char *join;

	arena_build(&arena);

	join = arena_strjoin(&arena, first_str, second_str);
	printf("%s\n", join);

	arena_destroy(&arena);
}
```
Output
```console
I've reattached this string
```

### arena_strndup
Function protoype: `char *arena_strndup(t_arena *arena, const char *str, size_t num)`

Similar to the standard strndup() function.

### arena_strreplace
Function prototype: `char *arena_strreplace(t_arena *arena, const char *str, const char *search, const char *replace)`

Replace all matching strings `search` in `str` with `replace`.

### arena_strsplit_collapse
Function prototype: `char **arena_strsplit_collapse(t_arena *arena, const char *str, const char *delimiter)`

Split `str` into multiple strings matching `delimiter`. Repeating delimiters will be collapsed into a single delimiter and the delimiters at both ends of `str` will be omitted.
```c
#include "arena/arena.h"
#include <stdio.h>
#include <string.h>

int main()
{
	t_arena arena;
	char **split;
	size_t i = 0;

	arena_build(&arena);

	split = arena_strsplit_collapse(&arena, "_arena__strsplit__collapse_", "_");

	while (split[i])
	{
		printf("split[%zu]: \"%s\"\n", i, split[i]);
		i += 1;
	}
	printf("split[%zu]: %s\n", i, split[i]);

	arena_destroy(&arena);
}
```
Output
```console
split[0]: "arena"
split[1]: "strsplit"
split[2]: "collapse"
split[3]: (null)
```
### arena_strsplit_preserve
Function prototype: `char **arena_strsplit_preserve(t_arena *arena, const char *str, const char *delimiter)`

Split `str` into multiple strings matching `delimiter`. Repeating delimiters will be preserved and create empty strings as a result, including delimiters at both ends of `str`.
```c
#include "arena/arena.h"
#include <stdio.h>
#include <string.h>

int main()
{
	t_arena arena;
	char **split;
	size_t i = 0;

	arena_build(&arena);

	split = arena_strsplit_preserve(&arena, "_arena__strsplit__preserve_", "_");

	while (split[i])
	{
		printf("split[%zu]: \"%s\"\n", i, split[i]);
		i += 1;
	}
	printf("split[%zu]: %s\n", i, split[i]);

	arena_destroy(&arena);
}
```
Output
```console
split[0]: ""
split[1]: "arena"
split[2]: ""
split[3]: "strsplit"
split[4]: ""
split[5]: "preserve"
split[6]: ""
split[7]: (null)
```
### arena_strtrim
Function prototype: `char *arena_strtrim(t_arena *arena, char const *str, char const *set)`

Trim the start and end of `str` matching `set`.
```c
#include "arena/arena.h"
#include <stdio.h>

int main()
{
	t_arena arena;
	char *str = " ,.  This is my first C Library...";
	char *set = " .,";
	char *trim;

	arena_build(&arena);

	printf("Before trimming: [%s]\n", str);
	trim = arena_strtrim(&arena, str, set);
	printf("After trimming: [%s]\n", trim);

	arena_destroy(&arena);
}
```
Output
```console
Before trimming: [ ,.  This is my first C Library...]
After trimming: [This is my first C Library]
```
### arena_substr
Function prototype: `char *arena_substr(t_arena *arena, const char *str, size_t start, size_t length)`

Create a substring of specified length from another string.
```c
#include "arena/arena.h"
#include <stdio.h>

int main(void)
{
	t_arena arena;
	char *str = "Substring me please!!!";
	char *substr;

	arena_build(&arena);

	substr = arena_substr(&arena, str, 10, 9);
	printf("%s\n", substr);

	arena_destroy(&arena);
}
```
Output
```console
me please
```
