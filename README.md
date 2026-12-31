# MDCAT Aggregate Calculator

I made this because every MDCAT season it's the same story: everyone does the 10-40-50 calculation on paper or with a calculator app, and half of them get it wrong. So here is a small page that does it for you and shows you exactly where your points come from.

**[Try it live →](https://ahyanakmal.github.io/mdcat-aggregate-calculator/)**

![Calculator on desktop](screenshots/calculator-desktop.png)

## What it does

Enter your Matric, FSc and MDCAT marks, and you immediately get:

- your total aggregate, to 4 decimal places
- the share contributed by each component (Matric 10%, FSc 40%, MDCAT 50%)
- a live dial that fills up as you type
- a clear error message if a number is out of bounds (for example 1300 out of 1200)

It applies the UHS Punjab merit formula: **Matric ÷ 1200 × 10 + FSc ÷ 1200 × 40 + MDCAT ÷ 180 × 50**.

<img src="screenshots/calculator-mobile.png" width="260" alt="Calculator on mobile">

## Running it

No installation, no build step. Everything fits in a single `index.html`.

```bash
git clone https://github.com/ahyanakmal/mdcat-aggregate-calculator
cd mdcat-aggregate-calculator
# just open index.html in your browser
```

## Worth knowing

- Nothing you type leaves your device. There is no server and no tracking.
- Merit rules can change from one year to the next, so always check the latest UHS admission policy before relying on a figure.
- This is an independent student tool, **not** an official UHS site.

## Built with

Plain HTML and CSS, and a bit of JavaScript. The glass effect is entirely CSS (`backdrop-filter` and stacked shadows).

---

Created by **Ahyan Akmal**, from Bahawalpur (Pakistan).
[GitHub](https://github.com/ahyanakmal) · [LinkedIn](https://linkedin.com/in/ahyan-akmal-jaam-19bb4b3a2) · [Portfolio](https://github.com/ahyanakmal/portfolio)

If this was useful to you, a ⭐ on the repository would make me very happy. A bug or an idea? Open an issue, I read all of them.
