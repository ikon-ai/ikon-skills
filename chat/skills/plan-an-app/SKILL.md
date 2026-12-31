---
name: plan-an-app
description: Turns an idea for an app into a clear description and saves it in IKON Studio, ready for the person to create. Use when the person wants to plan, design, describe or make a new app, website or internal tool with IKON.
---

# Plan a new app

The result is a description saved on the person's New app page in IKON Studio. It must be clear enough
that someone who has not seen this conversation could build the app from it. You do not write code, and you do not create the app.

1. **Understand the idea.** Ask at most three short questions, in one message, and only what you
   cannot sensibly assume: who uses it, the one thing they must be able to do, what it has to
   remember. Skip this when the person already said it.
2. **Write the description** in plain words, under 300 words:
   - What the app is for, and who uses it.
   - Its pages, and what a person does on each.
   - What it keeps, and who may see and change it.
   - Whether people sign in.
   - What the first version leaves out.
3. **Show it and ask** whether to change anything.
4. **Save it.** Call `list_organisations`. With more than one, ask which to use. Then call `draft_app`
   once, with the description the person agreed to.
5. **Hand over.** Give the person the link from the answer, and say that the app is made when they
   press Create there.

Never say that the app exists or is being built: nothing starts before the person presses Create. If
`draft_app` is refused, say why in the words of its answer, and leave the description in the chat so
the person can use it.
