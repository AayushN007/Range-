Range-
A repository documenting Python's range() function with different parameter signatures.

Overview
This repository contains documentation for the three variations of Python's built-in range() function, which generates immutable sequences of numbers commonly used for looping.

Range Types
1. range(stop)
Creates a range starting from 0 up to (but not including) the stop value.

Parameters:

stop: The exclusive upper bound

Example:

python
range(5)  # Produces: 0, 1, 2, 3, 4
2. range(start, stop)
Creates a range from start up to (but not including) the stop value.

Parameters:

start: The inclusive lower bound

stop: The exclusive upper bound

Example:

python
range(2, 7)  # Produces: 2, 3, 4, 5, 6
3. range(start, stop, step)
Creates a range with a custom step value between start and stop.

Parameters:

start: The inclusive lower bound

stop: The exclusive upper bound

step: The increment (or decrement) between each number

Example:

python
range(0, 10, 2)  # Produces: 0, 2, 4, 6, 8
range(10, 0, -2)  # Produces: 10, 8, 6, 4, 2
File Structure
File	Description
range(stop)	Documentation for single-parameter range
range(start, stop)	Documentation for two-parameter range
range(start, stop, step)	Documentation for three-parameter range
Common Use Cases
python
# Looping through indices
for i in range(5):
    print(i)

# Looping with custom start
for i in range(1, 4):
    print(i)

# Looping with step
for i in range(0, 10, 2):
    print(i)
    
