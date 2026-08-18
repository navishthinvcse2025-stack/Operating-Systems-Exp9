# Exp9 - Threading

## Aim

To create and execute multiple threads using POSIX Threads and demonstrate concurrent execution.

## Programs

1. Thread Creation using Pthreads in C
2. Concurrent Execution using Shell Script

## C Compilation

gcc thread.c -o thread -pthread

./thread

## Shell Execution

chmod +x thread.sh

./thread.sh

## Sample Output

Thread Executing : 1
Thread Executing : 1
Thread Executing : 2
Thread Executing : 2
Thread Executing : 3
Thread Executing : 3
Thread Executing : 4
Thread Executing : 4
Thread Executing : 5
Thread Executing : 5
All Threads Completed

## Result

Multiple threads were successfully created and executed concurrently using C and Shell scripting.