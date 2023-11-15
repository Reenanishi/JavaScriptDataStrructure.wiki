# Intro

Dynamic Programming (DP) is a technique used to solve optimization problems by breaking them down into simpler overlapping subproblems and solving each subproblem only once, storing the solutions to subproblems in a table to avoid redundant computations. One classic example is the problem of finding the nth Fibonacci number using dynamic programming.

# fibonacciRecursive without DP
```
function fibonacciRecursive(n) {
  if (n <= 1) {
    return n;
  }

  return fibonacciRecursive(n - 1) + fibonacciRecursive(n - 2);
}

// Example usage:
const n = 10;
const nthFibonacci = fibonacciRecursive(n);

console.log(`The ${n}th Fibonacci number is: ${nthFibonacci}`);
```


# fibonacciMemoization
```
// Dynamic Programming with Memoization approach to find the nth Fibonacci number
function fibonacciMemoization(n, memo = {}) {
  if (n <= 1) {
    return n;
  }

  if (memo[n]) {
    return memo[n];
  }

  memo[n] = fibonacciMemoization(n - 1, memo) + fibonacciMemoization(n - 2, memo);

  return memo[n];
}

// Example usage:
const n = 10;
const nthFibonacci = fibonacciMemoization(n);

console.log(`The ${n}th Fibonacci number is: ${nthFibonacci}`);

```

# fibonacciDP 
```
// Dynamic Programming approach to find the nth Fibonacci number
function fibonacciDP(n) {
  if (n <= 1) {
    return n;
  }

  const fib = new Array(n + 1);
  fib[0] = 0;
  fib[1] = 1;

  for (let i = 2; i <= n; i++) {
    fib[i] = fib[i - 1] + fib[i - 2];
  }

  return fib[n];
}

// Example usage:
const n = 10;
const nthFibonacci = fibonacciDP(n);

console.log(`The ${n}th Fibonacci number is: ${nthFibonacci}`);

```