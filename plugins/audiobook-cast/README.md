# Audiobook Cast

Turn a manuscript into an audiobook with a full cast.

Give Claude your book and it will:

1. Split it into chapters.
2. Find the narrator and every character who speaks, and write a cast list.
3. Write a script for each chapter that says who speaks each line, without changing your words.
4. Suggest a voice for each character and let you listen before you choose.
5. Tell you how many credits the audio will use, then voice the book chapter by chapter.

Every character keeps the same voice for the whole book. Steps 1 to 3 are useful on their own and use no credits.

## What to know

- **The voices are AI voices.** They come from [Notevibes](https://notevibes.com). Only stock voices are used: no voice cloning, and no imitation of real people. Many audiobook stores ask you to say when narration is AI-made, so check the rules of the store you publish to.
- **Audio uses Notevibes credits.** You see the number before anything is made. Overnight delivery costs half and arrives within a day.
- **You need the right to use the text**: your own book, one you have permission for, or one in the public domain.
- **A chapter with several voices arrives as one file per line**, numbered in reading order. Claude joins them into one chapter file when `ffmpeg` is available where it runs.

You sign in to Notevibes in your browser the first time. No API key is needed.

## Try asking

- "Here is my novel. Who are the characters, and who speaks in each chapter?"
- "Suggest voices for the main cast and let me hear them."
- "Voice the first scene so I can check it, then tell me what the whole book will use."

[Privacy policy](https://notevibes.com/privacy) · [Support](https://notevibes.com/contact)
