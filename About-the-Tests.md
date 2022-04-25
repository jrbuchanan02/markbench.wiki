# About the tests in Markbench

You may be wondering why the tests in Markbench were so chosen. Here is a list of each test currently in Markbench and the reasoning behind including them.

## tests for version 000

1. null test:
the null test simply quantifies what the maximum score should be on the machine, the null test does nothing but gives some context as to what the machine is capable of. Strictly speaking, the null test tests the speed at which the machine can run Markbench. Markbench does have significant overhead in testing as it starts time for the test before running the test (meaning it still has to set everything up) and it stops time after it cleans up after the test.

2. heap-thrashing test:
the heap-thrashing test attempts to allocate and deallocate memory on the heap as fast as possible. Speeding up either function in any fashion improves performance on the entire machine, so in some form, memory allocation deserves to be on every benchmark.

3. cryptographically-random number generation test:
the cryptographically-random number generation test asks how quickly the Operating System can generate a random number worthy for use in cryptography. As cybersecurity becomes more and more important, the speed at which computers can generate "random enough" numbers becomes ever more important.

4. cache-miss test:
this test seeks to test how well the CPU performs when it needs to access RAM (as opposed to cache). In a way, this test punishes the system more the smarter it is. This test a brute force-solution to prevent an array from fitting in the cache: generating an array that will not fit in a modern processor's cache, especially not when one per thread needs to also fit in the cache. This test, on my machine with an Intel Core i9-10885H, does not complete in one second, or anywhere close to it.

## tests for version 001

1. window creation / destruction test:
the window creation / destruction test asks how quickly a blank window of default size can be created and destroyed. Since almost all GUI-based applications create windows, this benchmark applies well to our modern world.

2. prime sieve:
A clone of [David Plummer's Prime Sieve](https://github.com/PlummersSoftwareLLC/Primes/blob/drag-race/PrimeCPP/solution_1/PrimeCPP.cpp), this test asks for raw, unadulterated, integer operations per second. While simple OPS do not constitute a well-rounded benchmark, in conjunction with all the other tests, the integer operations do gain meaning.