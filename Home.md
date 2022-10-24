# Data Structures

## Dynamic Vectors

``` c
typedef struct s_vec
{
	void			**array;
	size_t			length;
	size_t			space_left;
	size_t			space_taken;
}	t_vec;
```