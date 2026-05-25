# 2.1 — Control Flow

> Go has three control-flow constructs: **if/else**, **switch**, and **for**. No while loop, no do/while, no ternary operator. Switch is more powerful than in many languages. For is the only looping construct — and it does everything.

## if / else

```go
if x > 10 {
    fmt.Println("big")
} else if x > 0 {
    fmt.Println("positive")
} else {
    fmt.Println("non-positive")
}
```

Curly braces are **mandatory**. No single-statement if without braces.

### if with initialization

```go
if err := doSomething(); err != nil {
    return err
}
// err is scoped to the if block; gone here
```

The variable declared in the init clause is scoped to the if/else block. Very idiomatic for error checks.

## switch

Go's switch is more powerful than most:

```go
switch x {
case 1:
    fmt.Println("one")
case 2, 3:           // multiple values per case
    fmt.Println("two or three")
case 4:
    fmt.Println("four")
default:
    fmt.Println("other")
}
```

### No fallthrough by default

Cases don't fall through. To get fallthrough, use the keyword:

```go
switch x {
case 1:
    fmt.Println("one")
    fallthrough        // explicit
case 2:
    fmt.Println("two")
}
// x == 1 prints "one" AND "two"
```

This is the opposite of C — Go's default is what most code wanted anyway.

### Switch with conditions

You can switch on conditions instead of equality:

```go
switch {
case x < 0:
    fmt.Println("negative")
case x == 0:
    fmt.Println("zero")
case x > 0:
    fmt.Println("positive")
}
```

This is essentially `if/else if/else` written more readably.

### Switch with init

```go
switch err := doSomething(); err {
case nil:
    fmt.Println("success")
case ErrNotFound:
    fmt.Println("not found")
default:
    fmt.Println("unknown:", err)
}
```

### Type switch

For interfaces — covered in chapter 4.3:

```go
switch v := i.(type) {
case int:
    fmt.Println("int:", v)
case string:
    fmt.Println("string:", v)
default:
    fmt.Println("unknown")
}
```

## for

The **only** loop in Go. Three forms:

### Classic C-style

```go
for i := 0; i < 10; i++ {
    fmt.Println(i)
}
```

### While-style

```go
i := 0
for i < 10 {
    fmt.Println(i)
    i++
}
```

### Infinite loop

```go
for {
    if shouldStop() {
        break
    }
}
```

No `while (true)`. Just `for {}`.

### for range — iterate over collections

```go
// Slice / array
for index, value := range items {
    fmt.Println(index, value)
}

// Map (order is RANDOM)
for key, value := range m {
    fmt.Println(key, value)
}

// String (yields rune by rune)
for index, r := range "hello" {
    fmt.Println(index, r)
}

// Channel
for value := range ch {
    fmt.Println(value)
}
```

If you only need the index (slice/array) or key (map), skip the value:

```go
for i := range items { ... }       // index only

for _, v := range items { ... }    // value only (idiomatic)
```

## break and continue

Same as C-like languages:

```go
for i := 0; i < 10; i++ {
    if i == 5 {
        break          // exit loop
    }
    if i % 2 == 0 {
        continue       // skip to next iteration
    }
    fmt.Println(i)     // prints odd numbers under 5
}
```

### Labeled break / continue

```go
outer:
for i := 0; i < 10; i++ {
    for j := 0; j < 10; j++ {
        if i*j > 20 {
            break outer     // exit both loops
        }
    }
}
```

Useful for nested loops. Use sparingly.

## goto (don't)

Go has `goto`. Don't use it. It exists for code generators and rare legitimate use cases (escaping deeply nested cleanup).

```go
goto end
// ...
end:
fmt.Println("done")
```

If you reach for `goto` in regular code, refactor instead.

## Common patterns

### Error check pattern

```go
result, err := doSomething()
if err != nil {
    return err
}
// continue with result
```

Repeated everywhere. Idiomatic Go.

### Initialization in condition

```go
if file, err := os.Open(path); err == nil {
    defer file.Close()
    // use file
}
```

### Iterate with index in slice

```go
for i := range items {
    items[i] = process(items[i])
}
```

This iterates and modifies in place — useful since `value` in `for _, v := range` is a copy.

### Reverse loop

No syntax sugar. Just:

```go
for i := len(items) - 1; i >= 0; i-- {
    fmt.Println(items[i])
}
```

### Infinite-loop server

```go
for {
    conn, err := listener.Accept()
    if err != nil {
        log.Println(err)
        continue
    }
    go handle(conn)
}
```

## What Go doesn't have

- **No while** — use `for` with a condition.
- **No do-while** — write the body once before the for loop or refactor.
- **No ternary `?:`** — use a 3-line if/else. Yes, it's ugly. The language stance is "verbose code is easier to read."
- **No goto in expressions** — only as a statement.

## Quick reference

```go
// if
if cond { ... }
if cond { ... } else { ... }
if init; cond { ... }

// switch
switch x { case A: ... case B, C: ... default: ... }
switch { case cond1: ... case cond2: ... }
switch v := i.(type) { case T1: ... }

// for
for init; cond; post { ... }
for cond { ... }
for { ... }
for k, v := range collection { ... }
```

Next: functions, defer, and closures.
