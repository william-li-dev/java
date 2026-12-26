# Java Fundamentals

A collection of small Java programs covering foundational programming concepts. The examples are intended to be compiled and run independently rather than as a single application.

## Getting started

Install a Java Development Kit (JDK) and confirm that both `java -version` and `javac -version` work.

From the repository root, compile a selected example into a separate output directory:

```sh
mkdir -p out
javac -d out FizzBuzz.java
java -cp out FizzBuzz
```

Enter an integer when prompted. Try 3, 5, 15, and 7 to exercise each conditional branch.

## Examples by topic

| Topic | Example | What to review |
| --- | --- | --- |
| Primitive types | [HelloWorld_type.java](HelloWorld_type.java) | Integers, floating-point types, characters, booleans, and literals |
| Conditional logic | [FizzBuzz.java](FizzBuzz.java) | Modulo, boolean operators, and ordering of conditions |
| Arrays | [ArrayPractice.java](ArrayPractice.java) | Allocation, default values, array length, sorting, and readable output |
| Enhanced for loop | [ForEach.java](ForEach.java) | Iterating over array elements |
| While loop | [WhileLoop.java](WhileLoop.java) | Repeated input and a termination condition |
| Object references | [Refference.java](Refference.java) | Aliasing and mutation through shared references |

## Practice ideas

- Extend FizzBuzz to process a range of integers. Predict the output for multiples of both divisors.
- Compare `System.out.println(numbers)` with `Arrays.toString(numbers)` in the array example.
- Explain why updating `point1.x` also changes the point observed through `point2` in the reference example. Try creating a separate point instead.

These are review prompts, not claims of completed exercises. The original source files remain unchanged.

*Repository documentation prepared with AI assistance; examples and practice solutions should be reviewed and tested by the learner.*
