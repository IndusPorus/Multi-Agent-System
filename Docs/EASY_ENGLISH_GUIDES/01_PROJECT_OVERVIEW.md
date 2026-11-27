# What CodeSense Does

## Simple explanation

CodeSense is an AI-assisted code review and code execution project. A user can write a small program in the browser, ask AI to review it, and run it in a safe Docker container.

In simple words: it is like a small online coding workspace that can **check code**, **run code**, and **save a user's past runs**.

## The problem it solves

- Developers may wait a long time for a human code review.
- Running unknown code directly on a laptop can be unsafe.
- Writing, reviewing, and testing code in separate tools slows down the work.

CodeSense puts those tasks in one place.

## Main features

| Feature | What the user can do |
| --- | --- |
| Sign up and log in | Create an account and receive a login token. |
| Code editor | Write Python, JavaScript, Java, or C++ in a browser editor. |
| AI review | Ask Gemini to look for bugs, readability problems, security risks, and possible improvements. |
| Safe execution | Run code in a temporary Docker container instead of directly on the computer. |
| Custom input | Send text input to the program while it runs. |
| History | Logged-in users can load their earlier code runs and output. |

## What happens from a user's point of view

1. The user signs up or logs in.
2. The user selects a language and writes code in the editor.
3. The user can click **Review Code** to get AI feedback.
4. The user can click **Run Code** to execute the program safely.
5. If the user is logged in, the run is saved in their history.

## Supported languages

- Python
- JavaScript
- Java
- C++

## Important project idea

CodeSense has two different engines:

1. **AI review engine** — Gemini reads code and gives suggestions.
2. **Execution engine** — Docker runs code and returns program output.

This is useful because AI can explain a possible problem, and the user can immediately run the code to see what actually happens.

## Current scope

The project is designed for learning, local development, and small code snippets. It is not yet a large cloud code-execution platform. For example, Redis, Kubernetes, and Piston are discussed in other documents but are not part of the active application flow.
