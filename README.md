# 🍽️ Project 1 — Digital Restaurant Menu Page

A single-page digital menu for a fictional Addis Ababa restaurant called **Savor Addis**.
Built with plain HTML + Tailwind CSS. Mobile-first (designed for phones, because that's
how real customers in Addis browse).

## 🔗 Live Demo
> (Add your live Netlify URL here after you deploy — a link employers can click!)

## 📸 Screenshots
> (Add 3 screenshots here: phone view, menu sections, footer)

## 🛠️ What I Used
- **HTML** — the structure (header, hero, menu sections, footer)
- **Tailwind CSS** — styling via "utility" classes (`grid`, `font-bold`, `bg-white`)
- **Responsive grid** — `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3`
  (1 column on phones → 3 on big screens)

## 📖 What I Learned
- HTML is the **bones** of a page; CSS is the **clothes**.
- **Mobile-first** design: build for the small screen, then make it bigger.
- The `<meta viewport>` tag is what makes a page phone-friendly.
- Tailwind utility classes are like tiny lego bricks you assemble.
- I also learned to use Git + GitHub to save and share my work (the portfolio part!).
- A "hero photo" from the internet can break if offline — so I learned to
  plan for photos that may not load.

## 🐛 Hard Bug I Fixed
First version used a plain colored banner instead of a real photo.
When I swapped in real dish photos, I had to add
`object-fit: cover` and a fixed height so every photo looks neat
(no stretched or squashed images). Lesson: images need sizing rules.

## 📂 Files
- `index.html` — the whole page (structure + styling)

## 🚀 How to Run
Open `index.html` in any browser. No installation needed.