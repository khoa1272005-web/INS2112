# Midterm Review

> Three topics to review. The "My answer" lines must be filled in from my own midterm paper.

## Mistake 1: Relative paths

- **My answer:** [TỰ ĐIỀN: em đã viết gì trong bài thi]
- **Correct answer:** Use `images/logo.svg`, not `/images/logo.svg` or `C:/Users/.../logo.svg`.
- **Why:** A relative path starts from the folder of the current page, so it still works after the project is moved to another computer or a server.
- **Where to review:** ebook/02-creating-a-new-site.md, section 3 "File Paths: Relative vs. Absolute"

## Mistake 2: The box model

- **My answer:** [TỰ ĐIỀN: em đã viết gì trong bài thi]
- **Correct answer:** With `width: 300px; padding: 20px; border: 5px solid`, the box is 350px wide. With `box-sizing: border-box` it stays 300px.
- **Why:** By default `width` only measures the content, and the padding and border on both sides are added to it.
- **Where to review:** ebook/04-applying-css-to-website.md, section 6 "The Box Model"

## Mistake 3: CSS specificity

- **My answer:** [TỰ ĐIỀN: em đã viết gì trong bài thi]
- **Correct answer:** `.intro { color: green; }` wins over `p { color: black; }`, even if the `p` rule is written later.
- **Why:** A class selector is more specific than an element selector. The order of the rules only matters when their specificity is equal.
- **Where to review:** ebook/04-applying-css-to-website.md, section 7 "Specificity: Which Rule Wins?"
