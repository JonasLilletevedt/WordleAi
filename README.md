# Wordle AI Project

This project implements and evaluates multiple strategies for solving the popular Wordle game in Java. It includes baseline strategies as well as a custom, high-performance AI designed to minimize the number of guesses required.

## Project Structure & Key Tasks

The project is built around several core tasks, each with a focus on algorithmic efficiency.

#### Task 1 – `matchWord`
-   **Location:** `WordleAnswer::matchWord`
-   **Description:** Determines if a given guess matches the secret Wordle answer and provides feedback (green, yellow, gray).
-   **Runtime:** `O(k)`, where `k` is the number of letters in a Wordle word.

#### Task 2 – `EliminateStrategy`
-   **Location:** `WordleWordList::eliminateWords`
-   **Description:** Implements the core logic of Wordle: eliminating impossible words from the answer list based on the feedback from a guess.
-   **Runtime:** `O(m*k)`, where `m` is the number of possible words and `k` is the word length.

#### Task 3 – `FrequencyStrategy`
-   **Location:** `FrequencyStrategy::makeGuess`
-   **Description:** A baseline AI that uses letter frequency scoring to select the best word to guess. It prioritizes words containing the most common letters among the remaining possible answers.
-   **Runtime:** `O(m*k)`.

#### Task 4 – Custom AI (`MyStrategy`)
-   **Location:** `no.uib.inf102.wordle.controller.AI.MyStrategy`
-   **Description:** A custom, high-performance AI designed to significantly improve Wordle performance by using a hybrid strategy.

## `MyStrategy` - AI Strategy Overview

My custom AI, `MyStrategy`, employs a two-phase approach to balance speed and optimal guessing, making it both fast and effective.

1.  **Frequency-Based Guessing (Initial Phase):**
    When the list of possible answers is large, the AI selects guess words with the highest letter frequency score. This quickly narrows down the search space without excessive computation.

2.  **Expected Elimination (Endgame Phase):**
    Once the number of possible answers drops below a specific threshold (`ANSWERS_LEFT_SWITCH_STRATEGY`, default 1000), the AI switches to a more computationally intensive but optimal strategy. It calculates the "expected number of eliminations" for each possible guess, selecting the word that, on average, will prune the answer list the most.

3.  **Performance Optimization:**
    The computationally heavy "Expected Elimination" step is parallelized using Java's parallel streams, significantly speeding up the calculation.

### Performance Tuning

The AI is designed to be easily tunable. The strategy switch threshold can be adjusted to make trade-offs between execution speed and the average number of guesses.

**Example Performance (running 200 games):**
-   `MAX_LIST_SIZE = 2000` → **~40 seconds** | Average **3.54** guesses
-   `MAX_LIST_SIZE = 1000` → **~20 seconds** | Average **3.625** guesses

## How to Use

1.  **Clone the repository.**
2.  **Compile the Java project** with your preferred build system (e.g., Maven, Gradle, or `javac`).
3.  **Run Wordle simulations** by instantiating `MyStrategy` and using it to make guesses.

```java
// Example Usage
IStrategy ai = new MyStrategy(dictionary);

// In a loop...
String guess = ai.makeGuess(feedbackFromPreviousGuess);
```

## Performance Comparison

| Strategy          | Average Guesses | Notes                                                         |
| ----------------- | --------------- | ------------------------------------------------------------- |
| FrequencyStrategy | ~3.7            | Baseline strategy using simple letter frequency scoring.      |
| **MyStrategy**    | **~3.54**       | Hybrid strategy combining frequency and expected elimination. |