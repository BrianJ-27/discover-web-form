# Discover Balance Transfer Survey Form

A branded, two-question feedback survey for Discover card members, hand-coded in **HTML, CSS and vanilla JavaScript**. It has custom-styled checkboxes and radio buttons, conditional fields, live character counters and client-side validation with an error summary.

**[View the live demo →](https://discover-web-form.netlify.app/)**

![Desktop view of the Discover survey form](screenshots/desktop.png)

---

## Overview

Discover wanted to know why card members hadn't finished a balance transfer. The brief called for a short survey that looks like a Discover property, works well on a phone and is hard to submit by mistake with missing answers.

The form asks two required questions and one optional one:

1. **Why haven't you completed a balance transfer?** A "check all that apply" group. Choosing **Other** reveals a text box limited to 100 characters.
2. **Do you plan to complete one with Discover?** A single-choice radio group.
3. **Anything else to share?** An optional comments box with a 500-character counter.

## Tech stack

| Layer | Used for |
| --- | --- |
| **HTML5** | Semantic form markup: `<fieldset>`, `<legend>`, labelled inputs, `<header>`, `<main>`, `<footer>` |
| **CSS3** | Custom checkbox and radio styles, numbered question badges, responsive layout with breakpoints at 48rem and 64rem |
| **Vanilla JavaScript (ES6)** | Validation, the error summary, conditional fields, character counters and input filtering. No libraries. |

## How it's built

### Custom checkboxes and radios with no images
The native inputs stay in the page, so they keep keyboard and screen reader support. Their look comes from the sibling `<label>`:

```css
input[type="checkbox"]:checked + label::before { /* branded box */ }
input[type="checkbox"]:checked + label::after  { /* checkmark  */ }
```

Focus styles are kept, so keyboard users can see where they are.

### Validation and error summary
When someone presses **Submit** with a required question unanswered, `validate()` does three things:

- shows an **error summary** at the top of the form, with links that jump to each question that needs an answer
- adds an inline **"Please make a selection"** message under that question
- outlines the question group in red (`.error__border`)

![Validation state showing the error summary and inline errors](screenshots/validation-errors.png)

### Conditional "Other" field and counters
`showTextBox()` reveals the "Other" text box only when that box is ticked. `charCounter100()` and `charCounter500()` update a "0/100 characters" style counter as the person types. An `isInputAlphaNumeric` keypress filter keeps stray symbols out of the free-text fields.

### Mobile first
The layout is built for small screens first and widens at the 48rem and 64rem breakpoints.

<img src="screenshots/mobile.png" alt="Mobile view with Other ticked and its text box showing" width="300">

## Accessibility

- Each question is a `<fieldset>` with a `<legend>`, so screen readers announce the question with every option.
- Every input has a matching `<label>`, so the whole label is a tap target.
- The error summary names the problems and links straight to each question.
- The custom controls are styled native inputs, so Tab, Space and arrow keys work as people expect.

## Project structure

```
discover-web-form/
├── index.html      # The survey form
├── thankyou.html   # Confirmation page after submit
├── style.css       # All styles, including custom controls and breakpoints
├── main.js         # Validation, error summary, conditional field, counters
└── images/         # Logo and decorative assets
```

## Run it locally

No build step is needed. Clone the repo and open `index.html` in a browser.

```bash
git clone https://github.com/BrianJ-27/discover-web-form.git
```

## What this project shows

- Building an accessible form from semantic HTML up, not from a UI library
- Styling form controls to match a brand without breaking native behavior
- Writing clear, user-friendly validation in plain JavaScript
- Mobile-first responsive CSS

---

*Discover brand names, logos and imagery belong to their owner. This repository is shared as a portfolio sample.*
