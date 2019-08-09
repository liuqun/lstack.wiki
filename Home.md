```
#include <stdatomic.h>
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>

void test_increase_delta(atomic_int *p, int delta)
{
    int next_val;
    int orig_val;

    orig_val = atomic_load_explicit(p, memory_order_seq_cst);
    //printf("origin value = %d\n", orig_val);

    do {
        next_val = orig_val + delta;
    } while (atomic_compare_exchange_weak(p, &orig_val, next_val));
    return;
}


int main()
{

    atomic_int shared_value = ATOMIC_VAR_INIT(0);

    atomic_int *p = &shared_value;

    int init_val;
    init_val = atomic_load(p);
    printf("init value = %d\n", init_val);

    test_increase_delta(p, 10);


    int final_val;
    final_val = atomic_load(p);
    printf("final value = %d\n", final_val);

    return 0;
}
```