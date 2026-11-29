# Laboratory Work 17: Threads Share Memory, and Race

## Part 1. Shared and racing

The two-thread program `fire.c` was compiled and run five times in Ubuntu using `gcc -Wall -Wextra -pthread -o fire fire.c`. Each thread attempted 1,000,000 increments of the shared counter.

| Run | Expected | Actual | Deficit | Loss (%) |
|---:|---:|---:|---:|---:|
| 1 | 2000000 | 1305488 | 694512 | 34.73 |
| 2 | 2000000 | 1533303 | 466697 | 23.33 |
| 3 | 2000000 | 2000000 | 0 | 0.00 |
| 4 | 2000000 | 1000000 | 1000000 | 50.00 |
| 5 | 2000000 | 1133468 | 866532 | 43.33 |
| Mean | 2000000 | 1394451.8 | 605548.2 | 30.28 |

### Observe 1. What does a nonzero starting counter demonstrate?

The third two-thread run showed thread 1 reading zero and thread 2 reading 1000000. In the fifth run, thread 2 read zero and thread 1 read 12691. These observations demonstrate that the workers access the same global counter rather than separate copies. The order of their starting messages depends on scheduling; sharing memory does not make unsynchronized access safe.

### Observe 2. Why can the final counter be less than 2000000 and vary between runs?

The expression counter++ conceptually reads the old value, adds one and writes the result. If two threads read 25 before either writes, both can calculate 26 and store 26, losing one increment. The observed deficits vary because the ordering and overlap of accesses vary. The third run reached 2000000, so a deficit is not guaranteed on every execution. In C, the conflicting unsynchronized accesses constitute a data race with undefined behavior.

## Part 2. Make it worse, then think

The original source was preserved and copied to `fire_four_threads.c`. Two workers were added; all four were joined, and the expected total was changed to 4,000,000. The program was compiled with `gcc -Wall -Wextra -pthread -o fire_four_threads fire_four_threads.c` and run five times.

| Run | Expected | Actual | Deficit | Loss (%) |
|---:|---:|---:|---:|---:|
| 1 | 4000000 | 4000000 | 0 | 0.00 |
| 2 | 4000000 | 3743447 | 256553 | 6.41 |
| 3 | 4000000 | 3246548 | 753452 | 18.84 |
| 4 | 4000000 | 3297332 | 702668 | 17.57 |
| 5 | 4000000 | 2732203 | 1267797 | 31.69 |
| Mean | 4000000 | 3403906.0 | 596094.0 | 14.90 |

The average absolute deficit decreased from 605,548.2 to 596,094.0 updates, a reduction of 9,454.2. However, the average relative deficit decreased from 30.28% to 14.90%. Thus, scaling did not increase either the average absolute or proportional loss in this sample. Four of five runs in each configuration had a deficit, and one run in each reached the expected total. This does not establish that adding threads always increases losses.

### Observe 3. What single idea would stop lost updates?

Use the same mutex to protect all accesses to the shared counter, acquiring it with `pthread_mutex_lock()` and releasing it with `pthread_mutex_unlock()` so that only one thread at a time can perform the complete read-modify-write operation, preventing lost updates.
