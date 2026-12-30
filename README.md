# How to Make Lecture Slides Come Alive

**Turn text-heavy slides into calm, interactive ones with AI.**

Three prompts. You copy them one at a time, and you approve the plan before anything is built.

![On a design canvas, a slide with 113 words turns into one drawing: two joined circles, Dev and Ops](images/0-cover.gif)

![Before and after: a slide full of text becomes one definition, one drawing and six short cards](images/1-before-after.png)

## The story

Dr. Ahmed Alrehaili teaches a DevOps course that is mostly theory. The content was strong, and I wanted to see what design could add to it. He also walks around the class while he explains, so he cannot stay next to the laptop and click.

I study Information Technology and I want to work in UX. So I treated his lecture like a design problem. Who uses these slides? Where does he stand? What does the student need to see first?

![One press fills the slide in under two seconds, then a true or false page with two presses](images/one-press.gif)

## What you get

- **A PowerPoint file you can edit.** Real text and real shapes, not pictures of slides.
- **One press per slide.** Everything flows in, and the slide is complete in under two seconds. A slide takes a second press only when it hides an answer.
- **A true or false page after each part.** Five easy questions. The class votes with raised hands.
- **A study copy in PDF.** The drawings, the full original text, and a self-test.

## What your AI tool needs

- It can read your slides (PDF or PowerPoint).
- It can create a PowerPoint file with animations.
- Best case: it can also run code. Then it can check every word and look at every slide by itself.

I built my slides with Claude. I have not tried other tools, so your result may look different.

If your tool cannot create PowerPoint files, use Prompt 1 only. The plan is still useful, and you can build the slides by hand.

## How to use it

1. Open a new chat and attach your slides.
2. Send **Prompt 1**. Read the plan and change anything you do not like.
3. Send **Prompt 2** in the same chat. The AI builds the files.
4. Send **Prompt 3** in the same chat. The AI finds its own mistakes and fixes them.
5. Open the file in PowerPoint and present it once, alone, before the real class.

### Prompt 1: Plan

```text
You are a senior presentation designer. You know how people learn, and you know how teachers present.

I attached a slide deck. The content is good, but the slides carry too much text and the audience loses focus. Help me turn it into slides that are calm, visual and interactive.

Do not build anything yet. Read every slide first.

Two rules for the plan:
- Use the author's own words. You may leave words out. You may never replace, reword or add words.
- Stay close to the original number of slides. Split a slide only when it really holds two ideas, and tell me why.

Then give me a plan with these points:

1. PARTS. Split the deck into 3 to 5 main parts. Tell me which slides belong to each part.
2. SLIDE TABLE. For every slide: the one idea it holds, the drawing that explains this idea, the words that stay on the slide, and the words that move to the speaker notes.
3. ONE STORY. One simple example from the daily life of my audience. It starts early and comes back two or three times.
4. BREAKS. At the end of each part, one page with five easy true or false sentences. The slides of the same part must answer them.
5. SLIDE COUNT. The number of slides before and after.
6. PROBLEMS. Anything in the deck that looks wrong or that you cannot read. List it. Do not fix it silently.

If you need to know something, ask me up to three questions. For example: Who is the audience? Does the presenter stand still or walk around? Must I keep the colours?

Then stop and wait for my approval.
```

### Prompt 2: Build

```text
I approve the plan. Now build the full deck as a PowerPoint file (.pptx) that I can edit. Use real text and real shapes, not pictures of slides.

WORDS
- Use the author's own words. You may leave words out. You may never replace, reword or add words.
- Keep the author's title on every slide.
- Put the full original text of each slide in its speaker notes.
- The story and any sample numbers are not from the author, so give them a small "Example" label. Questions do not need this label.

DESIGN
- One idea per slide, and one drawing that explains it. No pictures that are only decoration.
- Keep the colours and the style of the original deck.
- Use one strong colour only for warnings and wrong answers.
- No text smaller than 16 pt, except the footer and the slide number.
- Show a small progress bar with the current part.
- Keep the original slide numbers, so people can match the new deck with the old one.

MOTION
- One press per slide. After the press, everything flows in as one smooth sequence. The slide is complete in under two seconds.
- Nobody waits for items to appear one by one.
- Use simple native PowerPoint animations (fade or wipe). No video.
- Use two presses only when the second press reveals an answer. Put a small "Press again" sign on these slides.

INTERACTION
- End every part with a page called "True or false?" with five short sentences. Easy and friendly, no grades. The slides of the same part must answer them.
- First press: the five sentences, and the audience votes with raised hands.
- Second press: the answers. Each answer has a short line in the author's own words.
- When a slide compares two things, let the audience vote before you show which one is better.

FILES
1. The PowerPoint file.
2. A study copy in PDF. For each slide: the drawing, then the full original text. At the end: all the true or false questions, with the answers on the last page.
3. If you can: one HTML file that plays the slides in a browser with the same motion.
```

### Prompt 3: Review and fix

```text
Now be a strict reviewer of your own work. Do not defend it.

Compare the new deck with the original and answer with numbers.

1. WORDS. Check every piece of the author's text on the new slides against the original. List every phrase that you changed, reworded or added.
2. NOTHING LOST. List every original sentence that is not on a slide. Confirm that it is in the speaker notes and in the study copy.
3. FIVE SECONDS. Look at each slide as a student who sees it for the first time. Can they find the main idea in five seconds? List the weak slides.
4. PRESENTING. For each slide: how many presses, and how many seconds until it is complete? List every slide that breaks the rules.
5. LOOKS. Turn every slide into an image and look at it. List text that overflows, items that overlap, small text and uneven spacing.
6. QUESTIONS. Can a student answer every true or false sentence from this lecture alone? Is every answer correct?

Show me the list of problems first. Then fix all of them, check again, and send me the new files.
If there is something you could not check, tell me clearly.
```

## Do not skip Prompt 3

In my first version, 40 of the 152 phrases on the slides were not Dr. Alrehaili's words. The AI had changed them or added them. The slides looked good, so it was easy to miss. The review found them. In the final version, all 184 lecture phrases match the original.

![The three prompts: plan, build, review](images/4-three-prompts.png)

## I tested it on another lecture

I gave the three prompts to a fresh AI assistant that knew nothing about my project. It got a short sample lecture about the water cycle, and I hid one mistake in it: 97 percent on one slide, 79 percent on another.

- **Prompt 1** found the hidden mistake, asked me about it, and waited for my approval.
- **Prompt 2** built the PowerPoint file, the study copy and the browser version. Every slide was complete in under two seconds.
- **Prompt 3** found 11 problems in the AI's own work. It fixed 10 and told me which one it could not confirm.

The test also showed weak points in my prompts, so I made them stricter. The prompts on this page are the new version.

![A second test: a water cycle slide before and after](images/5-second-test.png)

## Short messages that helped me a lot

The prompts are the start. These small messages, sent later in the same chat, made the slides better:

- "The presenter walks around the class, so use one press only."
- "Do not make me wait for items one by one. Let everything flow in together."
- "Criticise your slides against the rules we agreed on, then fix every point."

## Why these rules

- **Drawing plus few words.** People learn better from words and pictures together than from words alone. Extra material on the slide makes learning harder. See [Richard Mayer's principles for multimedia instruction](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf).
- **Questions after each part.** Taking a test on the material helps people remember it later. See [Roediger and Karpicke, 2006](https://pubmed.ncbi.nlm.nih.gov/16507066/).
- **One press.** This one is not from a paper. It came from watching how Dr. Alrehaili teaches.

## Good to know

- These prompts are the clean version of a long conversation. Your first result will not be perfect. Keep talking to the AI.
- I did not measure students' results.
- If the slides are not yours, ask the owner before you change or share them.

## Credits

Made by **Ibrahim AL-barakaty**, IT student at the Islamic University of Madinah. Find me on [LinkedIn](https://www.linkedin.com/in/ibrahim-al-barakaty).

The original DevOps lecture slides are by **Ahmed Alrehaili, PhD**. I downloaded them from his website, [ahmedalrehaili.com](https://ahmedalrehaili.com/), and redesigned them with his permission.

All my thanks go to Dr. Alrehaili for giving me this opportunity. It let me test my skills and improve them.

## My other files

- [AL_BARAKATY Slides](https://github.com/ALBARAKATY/al-barakaty-slides): one frame for every deck.
- [Study Slides](https://github.com/ALBARAKATY/study-slides): slides that test your memory.
- [Slide Motion](https://github.com/ALBARAKATY/slide-motion): 13 movements, each with a meaning.

See all my work on [my portfolio](https://albarakaty.github.io).

## License

The text and prompts on this page are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use them freely to make your own slides.

If you share or republish them, changed or not, you must credit **Ibrahim AL-barakaty** and link to this page. If they helped you, a mention is always welcome.

The DevOps lecture content in the pictures belongs to **Ahmed Alrehaili, PhD** and is not part of this license, so please do not reuse it.
