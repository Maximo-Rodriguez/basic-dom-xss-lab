# Basic DOM XSS Lab

## Summary

This project demonstrates a basic DOM-based Cross-Site Scripting (XSS) vulnerability.

User input is inserted into the page using `innerHTML`, allowing the browser to interpret it as HTML.

## Why It Is Vulnerable

The application directly inserts user-controlled input into the DOM using `innerHTML`.

This causes the browser to interpret the input as HTML instead of plain text.

If an attacker provides malicious HTML or JavaScript-like input, it may be executed in the user's browser.

## Vulnerable Code

```js
document.getElementById("output").innerHTML = value;