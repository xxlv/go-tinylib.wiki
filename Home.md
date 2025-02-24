Welcome to the go-tinylib wiki!
# Home

Welcome to the **tiny** project!

tiny is a lightweight, generic Result type implementation in Go. It provides a clean and functional way to handle errors and success values without relying on multiple return values. This library is inspired by Rust's Result type and aims to bring similar ergonomics to Go.

## Features
- Strongly-typed success and failure handling
- Functional programming utilities such as `Then`, `Map`, and `MapErr`
- Asynchronous result handling with `AsyncThen` and `AsyncThenWithTimeout`
- Utility functions for unwrapping and error propagation
- Easy-to-use API with generics

## Why Use tiny?
- Avoid handling `nil` values explicitly
- Make error handling explicit and structured
- Improve readability and maintainability of Go code

---

# Getting Started

## Installation
```sh
# Go modules support
go get github.com/xxlv/go-tinylib
```

## Basic Usage
```go
package main

import (
	"fmt"
	"errors"
	"github.com/xxlv/go-tinylib"
)

func divide(a, b int) tiny.Result[int, error] {
	if b == 0 {
		return tiny.Fail[int](errors.New("division by zero"))
	}
	return tiny.Ok(a / b)
}

func main() {
	result := divide(10, 2)
	fmt.Println(result) // Ok(5)

	failResult := divide(10, 0)
	fmt.Println(failResult) // Err(division by zero)
}
```

---

# API Reference

## `Result[T, E]`
`Result[T, E]` represents the outcome of an operation.

### Methods

#### `Ok[T any, E error](value T) Result[T, E]`
Creates a success result.
```go
r := tiny.Ok(42)
```

#### `Fail[T any, E error](err E) Result[T, E]`
Creates a failure result.
```go
r := tiny.Fail(errors.New("something went wrong"))
```

#### `Then(fn func(T) Result[T, E]) Result[T, E]`
Chains another operation if the current result is successful.
```go
result := tiny.Ok(5).Then(func(n int) tiny.Result[int, error] {
	return tiny.Ok(n * 2)
})
```

#### `Map(fn func(T) (U, E)) Result[U, E]`
Transforms the value inside a successful result.
```go
result := tiny.Ok(5)
newResult := tiny.Map(result, func(n int) (string, error) {
	return fmt.Sprintf("Number: %d", n), nil
})
```

#### `OrElse(defaultVal T) T`
Returns the value if successful, otherwise returns `defaultVal`.
```go
value := tiny.Fail[int](errors.New("error")).OrElse(42)
fmt.Println(value) // 42
```

---

# Examples

## Handling Errors Gracefully
```go
func riskyOperation() tiny.Result[string, error] {
	return tiny.Fail(errors.New("Something went wrong"))
}

func main() {
	result := riskyOperation()
	fmt.Println(result.String()) // Err(Something went wrong)
}
```

## Combining Multiple Results
```go
r1 := tiny.Ok(1)
r2 := tiny.Ok(2)
r3 := tiny.Ok(3)
combined := tiny.All(r1, r2, r3)
fmt.Println(combined) // Ok([1 2 3])
```

---

# FAQ

### Why use tiny instead of built-in error handling?
Go traditionally uses multiple return values (`value, error`), but tiny provides a more structured way to handle errors while enabling functional-style programming.

### Is tiny production-ready?
Yes! It is designed to be lightweight and efficient with zero external dependencies.

### How do I contribute?
Feel free to open issues, submit PRs, and improve documentation!

