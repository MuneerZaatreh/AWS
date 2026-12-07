# Structure

```
cv/cv.md          CV content (Markdown). Contact details use {{email}} and {{phone}} placeholders.
cv/contact.json   Private contact details. Gitignored; never commit.
app/index.html    Renders cv.md as a printable one-page CV
app/cv.md         Symlink to ../cv/cv.md
.kiro/steering/   Steering docs
```

## Conventions
- Never put the email or phone number in a committed file; the repo is public.
- Only add CV content the user has confirmed. Do not invent numbers, tools or results.
