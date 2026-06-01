# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Personal portfolio website for Adnan Somer. Built with plain HTML and CSS —
no frameworks, no build tools, no JavaScript.

## How to view

Open `index.html` directly in a browser. No server or build step needed.

## File structure

- `index.html` — single-page portfolio (header, about, skills, projects, contact, footer)
- `style.css`  — all styles; uses CSS custom properties defined in `:root`

## Rules

- No JavaScript unless explicitly requested
- No external libraries or CDN links
- All colours via CSS variables in `:root` — never hardcode hex values directly in rules
- Use the Edit tool for changes, not full rewrites

## CSS variables (defined in `:root`)

| Variable     | Value     | Used for                        |
|--------------|-----------|---------------------------------|
| --bg         | #f5f7fa   | Page background                 |
| --text       | #1a1a2e   | Body text                       |
| --accent     | #0057d9   | Links, headings, badges, borders|
| --header-bg  | #0a0a2e   | Header background               |
| --card-bg    | #ffffff   | Project card background         |
| --muted      | #666      | Secondary text                  |
| --max-width  | 740px     | Content column width            |

## Git

- Remote: https://github.com/adnansomer/claude-demo
- Branch: master
