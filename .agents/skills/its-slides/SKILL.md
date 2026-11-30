---
name: its-slides
description: Procedures for the ITS course slide repositories (its-programmazione, its-programmazione-ai) - adding a lesson, adding slides or diagrams, including a C example from snippets/, adding the Connessioni and Conclusioni slides (TBR), and the checks to run before committing. Use when editing slides.md, pages/*.md, snippets/ or style.css in these repositories.
---

# ITS course slides

Procedures for `its-programmazione` and `its-programmazione-ai`. The rules they apply are in `AGENTS.md`; this skill only lists the steps.
Source: `its-programmazione/.agents/skills/its-slides/`, copied to the other repository by `npm run sync:agents`.

## Add a lesson

1. Create `pages/<lesson>.md`. Its first slide is the chapter title shown in the table of contents:

   ```md
   ---
   layout: cover

   ---

   # N - Lesson title
   ```

2. Add the lesson to `slides.md`, after the previous one:

   ```md
   ---
   src: ./pages/<lesson>.md
   title: Lesson title

   ---
   ```

3. Write the slides (Italian text, English code), then run `node scripts/set-slide-level.mjs pages/<lesson>.md --write`, so that only the
   first slide appears in the table of contents.

## Add slides to an existing lesson

* Give each new slide `level: 2` in its frontmatter, or rerun `node scripts/set-slide-level.mjs <file> --write` (it skips slides that
  already have a level).
* Leave a blank line before the `---` that closes a slide's frontmatter.

## Add a diagram

* Mermaid, labels in Italian. After `<br>` or other HTML lines, leave a blank line before the opening fence.
* Build and look at the slide: if the diagram overflows, lower `scale` in ```` ```mermaid {scale: 0.8} ````.
* For an image taken from another source, add a short citation (for example `source: wikipedia.org`).

## Include a C example (its-programmazione)

1. Create `snippets/exampleNN/` with `main.c` and `CMakeLists.txt`, a standalone CMake project; identifiers, comments and strings in
   English.
2. Mark the part to show with `// #region name` and `// #endregion name`.
3. Include it in the slide with `<<< @/snippets/exampleNN/main.c#name c {*}{lines:true}`.
4. Run `npm run check:snippets` and `npm run check:language`.

## Add Connessioni and Conclusioni slides (TBR)

Every lesson follows the TBR 4C model (see `AGENTS.md`): a Connessioni activity at the start and a Conclusioni activity at the end. Both are
done by the students in pairs, without the slides, and take 5-10 minutes.

Placement:

* **Connessioni:** the first slide after the cover, `level: 2`. The first lesson of a course has none (there is no previous lesson); in the
  first lesson of `its-programmazione-ai` it covers what the students already know about AI.
* **Conclusioni:** the last slide of the lesson. An existing end-of-lesson `Riepilogo` (and `Best practices`) moves after it and stays as the
  comparison slide. Section recaps in the middle of a lesson (for example `Riepilogo: file`) stay where they are.
* Titles are unique within the lesson: `Connessioni: cosa ricordi della lezione N?` and `Conclusioni: cosa porti a casa?`.

Connessioni template:

````md
---
level: 2

---

# Connessioni: cosa ricordi della lezione N?

In coppia:

1. Prevedete l'output senza eseguire il programma:

```c
// five to ten lines, English identifiers
```

2. A short question on a concept of the previous lesson.
3. Eseguite il programma e confrontate il risultato con la previsione.

**Domanda finale:** a question that introduces the topic of today's lesson.
````

* Use only topics already covered in the previous lessons, with mechatronic examples (sensors, machine states).
* Keep the code short and inline. Compile and run it (`cc -Wall -Wextra`) to check the expected output before writing the slide.
* After a code fence in a numbered list, continue the numbering: Markdown restarts the list at that number.

Conclusioni template (fixed; change only the third item):

```md
---
level: 2

---

# Conclusioni: cosa porti a casa?

In coppia, senza consultare le slide, scrivete:

- tre cose che avete imparato oggi;
- una cosa che non avete ancora capito bene;
- una cosa che sapete spiegare al vostro compagno: <argomento della lezione>;
- una cosa che proverete nella prossima lezione.

Confrontate poi le vostre risposte con un'altra coppia.
```

* The third item names the topic of the lesson in one sentence (for example: la differenza tra while e do-while).
* The last lesson of a course adapts the activity: the Connessioni asks what the students remember of the whole course before the test, and
  the Conclusioni asks what they take away and what they want to study next.

After adding the slides, run `node scripts/set-slide-level.mjs pages/<lesson>.md --write`, then check each new slide in the browser or with
`npx slidev export slides.md --format png --range N --wait 1500`.

## Before committing

1. `npx markdownlint-cli2` on the changed Markdown files.
2. `npm run build`.
3. `npm run check:agents`; in `its-programmazione` also `npm run check:snippets` and `npm run check:language`.
4. For visual changes, open the slides with `npm run dev` and check every changed slide: nothing overflowing or overlapping.

## Publish

`master` is protected and publishes the slides on GitHub Pages: commit on a branch, push it and open a pull request; merge only when the
user asks.
