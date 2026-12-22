# Becoming AI

*What if students graduated with two books? A yearbook to remember who they went to school with, and a book of their own to remember who they became.*

Becoming is a private, offline journal. It turns a difficult moment into a question you can explore, a perspective you can try on and a page you decide whether to keep.

## Try it

Download **Becoming.html** and open it in a recent desktop browser. It works on its own without installation or sign-in. If you have an earlier copy, save any open book before switching files.

1. Choose **Get guidance** and pick **I don’t know what I want**. Imagine the day after you achieve a goal. What would you want an ordinary Tuesday to look like?
2. Explore the three questions, open a sample answer, or choose **Skip to advice**. Every question is optional.
3. Select **Use in journal** to turn your responses into an editable draft. Choose **Add to my book** to place it in a chapter.
4. Before closing the tab, choose **Download book**. Set a unique passphrase of at least 12 characters and check that the file is in your Downloads folder.
5. Next time, open the app and select **My book**, then **Open file**. Choose your saved .becoming file and enter your passphrase. Download a fresh copy after making changes.

## Inside the journal

| Section | What you can do |
| --- | --- |
| **Reflect** | Choose from 36 prompts across six themes. Each comes with its own perspective, a source note and an exercise. Choose **Guide me** while writing to explore the question further. |
| **Guidance** | Work through 12 situations, including feeling left out, starting over, making a decision and comparing yourself with others. Read an example or try a concrete next step. |
| **My book** | Group pages into chapters, edit, reorder and delete them, or select pages to print. |
| **Classroom** | Adapt one of four fictional stories and print a handout without any private journal entries. |

### A question for a classroom

In **The second invitation**, a student turns down an invitation to sit with a group at lunch. A few days later someone asks again. This time the student says yes.

*When does a second invitation feel kind, and when might it feel like pressure?*

Read the situation from both sides. Students can answer as a character or pass. Keep responses private. Start with a fresh, empty session before projecting the app.

## Privacy and limits

- This is a working prototype for private testing. The guidance is written in advance. There is no live AI, automated analysis, tracking, shared class roster or school deployment.
- Pages stay in memory while the tab is open. Anyone with access to that open tab can read them. The app does not autosave. Save a copy and clear the session before leaving a shared device.
- Downloaded .becoming books are encrypted. There is no passphrase recovery. Keep your passphrase safe and your journal files outside the project folder. Use a local folder if you want to avoid device syncing.
- The app and its code are ordinary readable files. Keep the repository private if you want to limit access to the project. A printed page or PDF is also readable without a passphrase.
- Numbers and symbols are creative prompts. The journal does not predict outcomes, diagnose conditions or provide crisis support.

## Where the ideas come from

Open **Source** next to a quotation or reflection in the journal for a brief explanation. Quotation marks around an attributed passage identify a short excerpt. **Inspired by** introduces an interpretation in the journal’s own words. The classroom stories, examples and exercises are original. The three-part goal exercise adapts the categories in Mindvalley’s framework.

The following links open external reading material. The app works without visiting any of them.

### Excerpts

- **Hecato** · [Quoted by Seneca in Moral Letters, 6.7](https://en.wikisource.org/wiki/Moral_letters_to_Lucilius/Letter_6)
- **Epictetus** · [Enchiridion, 1 · Elizabeth Carter translation](https://classics.mit.edu/Epictetus/epicench.html)
- **George Eliot** · [Middlemarch · Finale](https://www.gutenberg.org/files/145/145-h/145-h.htm)
- **Aristotle** · [Nicomachean Ethics, II.1 · W. D. Ross translation](https://classics.mit.edu/Aristotle/nicomachaen.2.ii.html)
- **Socrates** · [In Plato’s Apology, 21d · Benjamin Jowett translation](https://classics.mit.edu/Plato/apology.html)
- **Confucius** · [Analects, 15.24 · R. Eno teaching translation](https://files.blogs.baruch.cuny.edu/wp-content/blogs.dir/3260/files/2014/01/Analects_of_Confucius.pdf#page=97)
- **Walt Whitman** · [Song of Myself, 51 · Leaves of Grass](https://www.gutenberg.org/files/1322/1322-h/1322-h.htm)
- **Emily Dickinson** · [I dwell in Possibility, poem 466](https://www.poetryfoundation.org/poems/52197/i-dwell-in-possibility-466)

### Ideas and adaptations

- **Vishen Lakhiani** · [The 3 Most Important Questions · Mindvalley](https://www.mindvalley.com/blog/3miqs/)
- **Simone Weil** · [On attention · Stanford Encyclopedia of Philosophy, “Simone Weil,” section 4](https://plato.stanford.edu/entries/simone-weil/)
- **Hannah Arendt** · [On beginning · Stanford Encyclopedia of Philosophy, “Hannah Arendt”](https://plato.stanford.edu/entries/arendt/)
- **Aristotle** · [Nicomachean Ethics, VIII.2–3 · W. D. Ross translation](https://classics.mit.edu/Aristotle/nicomachaen.8.viii.html)
- **The Arrow** · [Sallatha Sutta, SN 36.6 · Thanissaro Bhikkhu translation](https://accesstoinsight.org/tipitaka/sn/sn36/sn36.006.than.html)

## Working with the code

The ready-to-use file is **Becoming.html**. For further development, edit the source files and rebuild.

- **src/prompts.js** contains the questions and fictional classroom stories.
- **src/wisdom.js** contains the readings, examples, guided exercises and notes for each prompt.
- **src/guidance.js** handles the guided questions and how they return to a page.
- **src/journal.js** handles the journal, chapters, encrypted book files and printing.
- The remaining files in **src** contain the layout, illustrations, styles, bundled fonts and font licenses.

Run `python3 build.py` with Python 3 to create **dist/index.html**. That file can be renamed **Becoming.html** for offline use. Run `node test.cjs` with Node.js 22 or later to check content coverage, page selection and classroom handouts.
