# Rust Guessing Game

A command-line number guessing game implementation in Rust, demonstrating core language features and idiomatic patterns.

## Overview

This project implements a classic guessing game where the player attempts to guess a randomly generated number between 1 and 100. Built as a learning exercise to explore Rust's memory safety, error handling, and pattern matching capabilities.

## Features

- Cryptographically secure random number generation using `rand::thread_rng()`
- Robust input validation with graceful error handling
- Memory-safe string manipulation without garbage collection overhead
- Pattern matching for control flow and comparison logic

## Technical Implementation

### Key Rust Concepts Demonstrated

```rust
// Pattern matching on Result<T, E>
let guess: u32 = match guess.trim().parse() {
    Ok(num) => num,
    Err(_) => continue,
};

// Enum-based control flow
match guess.cmp(&secret_number) {
    Ordering::Less => println!("Too small"),
    Ordering::Greater => println!("Too big"), 
    Ordering::Equal => {
        println!("You win");
        break;
    }
}
```

## Dependencies

- `rand = "0.8.5"` - High-performance random number generation

## Usage

```
Guess the number!
Please input your guess.
> 50
You guessed: 50
Too big
Please input your guess.
> 25
You guessed: 25
Too small
Please input your guess.
> 37
You guessed: 37
You win
```

## Learning Outcomes

This implementation demonstrates:
- Rust's ownership and borrowing system
- Error handling without exceptions
- Pattern matching as a control flow primitive  
- Type safety without runtime cost
- Integration with the Rust ecosystem
