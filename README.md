# Two ways to parse arithmetic

The C version uses Flex and Bison to evaluate an expression as it parses. The Java version builds a syntax tree, converts it to prefix notation and evaluates the prefix tokens recursively. Both use integer arithmetic.

## Flex and Bison

```sh
cd Phase1
bison -d parser.y
flex lexer.l
gcc parser.tab.c lex.yy.c -o demo
echo '2 + 3 * 4' | ./demo
```

The result is 14. Try `(2 + 3) * 4` to override precedence.

## Java

From the project root with JDK 21 and Maven, run the same example.

```sh
cd phase2
mvn compile
echo '2 + 3 * 4' | java -cp target/classes org.example.Main
```

```text
+
|-- 2
\-- *
    |-- 3
    \-- 4
Prefix Notation: (+ 2 (* 3 4))
Result: 14
```

The Java tokenizer splits on whitespace. Separate the numbers and operators with spaces. Only the Flex/Bison version accepts parentheses.
