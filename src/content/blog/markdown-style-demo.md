---
title: "Markdown style demo"
description: "A reference post showing every markdown element the blog supports."
pubDate: 2026-12-05
---

# Heading 1

## Heading 2

### Heading 3

#### Heading 4

##### Heading 5

###### Heading 6

## Text

A paragraph with **bold**, *italic*, ***bold italic***, ~~strikethrough~~, `inline code`, and a [link](https://example.com).

Autolink: <https://example.com>

## Blockquote

> A blockquote.
> It can span multiple lines.
>
> And even multiple paragraphs.

## Lists

Unordered:

- item one
- item two
  - nested item
  - another nested item
- item three

Ordered:

1. first
2. second
3. third

Task list:

- [x] done task
- [ ] todo task

## Table

| Column A | Column B | Column C |
| -------- | -------- | -------- |
| one      | two      | three    |
| four     | five     | six      |

## Code

Inline code: `sudo zypper in neovim`

Code block:

```ts
// some function
function greet(name: string): string {
  return `hello, ${name}`;
}

console.log(greet("name"));
```

## Horizontal rule

---

## Image

![favicon](/favicon.ico)
