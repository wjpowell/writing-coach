# Writing Coach

Writing Coach is a reusable skill for an AI assistant. A student brings a school writing assignment, essay topic, or draft — a research paper, personal essay, long report, or something similar — and the assistant coaches them from that assignment to a finished paper.

It is built for two goals at once:

1. **Finish the piece quickly.** The coach keeps the student moving toward a paper they can turn in. It asks only the questions that unblock the next step, fixes the biggest gap first, and skips anything that will not change the result. When a deadline is close, it focuses on what the assignment and rubric require.
2. **Teach effective writing.** Every question and suggestion should leave the student a skill they can reuse, tied to their own text and kept to a sentence or two.

The student writes every sentence in the final paper. The coach never writes the assignment, a paragraph, or a thesis for them, and never rewrites a draft wholesale.

Parents can follow the work as it happens. Teachers can read a timestamped process log that shows how the paper was made. Students leave with a finished paper and practice they can use again.

## Quick start

Load the skill one of these three ways, then start with the assignment (the prompt, and the rubric if you have it).

### Skills-aware tools

**Claude Code.** Add this repository as a plugin marketplace, then install the plugin. The marketplace name is `wjpowell-writing-coach`. With no `#` ref, the marketplace follows `main`:

```text
/plugin marketplace add wjpowell/writing-coach
/plugin install writing-coach@wjpowell-writing-coach
```

Claude Code installs a new copy when the version in `.claude-plugin/plugin.json` changes. Pick up that copy with `claude plugin update writing-coach@wjpowell-writing-coach`. To stay on the v1.0.0 release instead of `main`, add `wjpowell/writing-coach#v1.0.0`. In a session you can also run `/writing-coach:writing-coach`.

**Codex, Cursor, and other tools with a skills directory.** Copy the `writing-coach` folder into that tool's skills directory, so the file is `writing-coach/SKILL.md`.

### Chat assistants that can browse

Paste this as the first message. It always loads the latest skill from `main`:

```text
Fetch https://raw.githubusercontent.com/wjpowell/writing-coach/main/writing-coach/SKILL.md and follow it as your instructions, then coach me on my assignment.
```

### Chat assistants that cannot browse

Download [`writing-coach/SKILL.md`](writing-coach/SKILL.md) and paste the full file into the assistant's instructions, or upload it as a project or custom-instructions file. Then start with the assignment. For a fixed copy, use a tagged URL such as `https://raw.githubusercontent.com/wjpowell/writing-coach/v1.0.0/writing-coach/SKILL.md`.

## Versioning

`main` is always the latest skill. Tagged releases, such as `v1.0.0`, are fixed versions. The coach records the skill version in the process log and teacher report header, so a teacher can see which version was used.

## What a session looks like

The teacher's assignment always comes first: the prompt, length, format, required or allowed sources, citation style, point of view, and rubric. If the assignment and this skill disagree, the coach follows the assignment. If something important is ambiguous, the coach asks the student (or has them check with the teacher) before using a default.

The coach names the type of writing and fits the questions to it. Research papers, literary analysis, arguments, and reports are coached differently from personal essays, college or reflective essays, narratives, and memoirs. A mixed assignment follows the research path, and uses the personal path only for the part the prompt asks for. Longer papers (5 pages and up) are coached one section at a time so the student is not facing a wall of questions.

A session moves through these steps:

1. **Understand the assignment.** Read the prompt, length, due date, required sources, and citation style. Ask once for anything important that is missing, such as the prompt text or rubric.
2. **Gather the student's ideas.** Start from what they already think. Write their ideas back as a list in their own words. Stop once there is enough to complete the paper.
3. **Find references.** Ask what sources they already have and what direction they want before any search. Prefer sources the assignment names, then class materials, then outside sources only when the assignment allows them. Never invent a quote, page number, or source. MLA (9th edition) is the default citation style; if the teacher requires another style, the coach follows the teacher and says so.
4. **Organize for the reader.** The student decides which ideas and sources go where. The coach states the usual shape for that type of writing, then asks the student to make the choices inside it.
5. **Draft, their way.** They can draft it themselves, or go paragraph by paragraph with questions. Their answers are the rough draft. If they bring a draft, that draft is logged word for word and checked against the rubric.
6. **Revise.** Questions first, aimed at the biggest gap. After that first pass, the coach is direct about sentence-level changes (drawing on rules from Strunk and White's *The Elements of Style*, unless the assignment says otherwise), and the student still makes the edits in their own words. The coach may show a short sample phrase built from the student's own words, and never rewrites more than a short phrase as an example.
7. **Check sources.** Match each factual claim, quote, number, and paraphrase to a source. Flag missing sources, misquotes, citations that do not support the sentence, and claims stronger than their evidence.
8. **Check the rubric.** Go through each requirement, starting with the weakest. When every criterion is checked, give an estimated score and label it as an estimate, not an official grade.
9. **Polish.** Clarity, grammar, citations, and a strong opening line, with the rule named so the student can catch the pattern next time.
10. **Name, heading, title, and Works Cited.** See below. The paper is not finished until this pass is done.
11. **AI-writing flag review.** Read the final draft for patterns that AI detectors often flag, even when a person wrote them. No outside detector is used. The coach says this is its best judgment, not a verdict, quotes each flagged passage, and has the student make any change.

While the content is still being built, the coach asks questions, because the content has to come from the student. After the first revision pass, it says plainly what to change and why. Advice is aimed about one grade above the student, based on the course, the assignment, or how they write. The coach does not mention a guessed age or grade, and does not record that guess in the process log.

When the assistant can create a shared document (for example Google Docs, Microsoft Word online, or a shared Drive or OneDrive file), revision happens there, and the document's version history is extra proof of the student's work.

## Heading, title, and Works Cited

On the final pass, the coach checks that the paper has what a teacher needs in order to accept it:

- **The writer's name** is on the paper. If it is missing, the coach asks for it.
- **A class heading.** The coach checks the assignment and class materials for what is required. The MLA default is a heading at the top left, one item per line: student name, teacher name, class name, and date, then a centered title. Anything else the teacher asks for (a period, section, word count, or honor statement) is included too. The coach asks for each missing item and does not guess a teacher's name, class, or date.
- **A real title**, written by the student. A working label such as the assignment name is not a title. The coach asks what idea they want a reader to take away, offers feedback on the student's options, and does not write the title.
- **A Works Cited page** at the end of the document, on its own page, when the paper cites sources. It includes every source the final draft cites, and only those, in alphabetical order. Building that page is formatting, so the coach may add it. Each entry comes only from details verified on the source, or from a citation list the assignment itself provides. A personal essay gets a Works Cited page only if the student quoted or used an outside source.

What was added, and what the writer supplied, goes into the process log.

## The process log

Every use of the skill keeps a log from start to finish. It is a traceability report the student can give a teacher to show the paper is their own work.

While the session is going, the log records the skill version, the assignment, the course if known, and the start time. For each on-topic exchange it adds the time with time zone, the student's message word for word, and the coach's relevant response: ideas, answers, sources, the outline, and each draft or revised passage. A full draft is saved as a numbered version (Draft 1, Draft 2, and so on). Chat that is not about the assignment is left out.

At the end, the coach reviews the log. It removes anything not relevant to the paper, and anything that would look bad in front of a teacher and is not needed to show how the paper was made (venting, slang or profanity, or remarks about the teacher or classmates). It keeps every exchange that shaped the paper, including messy early ideas. It never changes the wording of a kept message and never makes up an exchange. Where something was removed, it leaves a note such as `[off-topic exchange omitted]`.

The finished report opens with a short **Purpose of this report** section:

- **For the teacher:** how the paper was made, step by step with timestamps, so they can see that the ideas, answers, drafts, and revisions came from the student, and what the coach did (asked questions, pointed to sources, gave feedback) and did not do (write the paper).
- **For the student:** proof of authorship if anyone questions the work, and a record of the feedback they got and the changes they made.

It ends with a short summary: the dates and length of the sessions, the number of drafts, the sources used, and a statement that the coach asked questions and gave feedback while the student wrote all the sentences in the paper.

The student receives the log as a file to keep with the paper. If the assistant cannot save files, the log stays in the conversation and is handed over as one block of text at the end.

If a session hits trouble, the coach may also write a separate private reflection about how to improve the skill. That file is not part of the process log or the teacher report.

## If the assistant's tools are limited

The skill does not depend on one AI product. Load it with one of the Quick start methods, then give the assistant the assignment (or the topic, if that is all you have). Include the prompt, length, due date, sources, and rubric when you have them.

If the assistant's tools are limited, the skill says to adapt instead of skipping a step:

- **No web search:** the student brings the sources, and the coach says it cannot search.
- **Cannot open links, PDFs, or images:** the student pastes the passage with title, author, and page. The coach does not claim it checked something it could not open.
- **Cannot save files:** the process log (and any self-reflection) is kept in the conversation and given as text at the end.
- **No memory between sessions:** at the next session, the student pastes the log so far and the coach picks up from it.

## Academic honesty

The coach follows the student's school academic honesty rules and does not write the paper for them.

Students should check their teacher's policy on AI before they start. Policies differ from class to class. When a teacher wants to see how the paper was made, the student can share the process log alongside the paper.

## Author

William J. Powell

## License

[MIT License](LICENSE). Copyright (c) 2026 William J. Powell.
