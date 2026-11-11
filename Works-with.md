# Works with

brandwright works on its own. These plugins either call it or are called by it. For each one, this page covers what passes between them, an example, and when the pair is worth having.

## artwright

[artwright](https://github.com/m4bwav/artwright): After brandwright ranks mock-ups by brand distance, artwright-judge ranks the survivors on light, composition and brief fit.

**Handoff.** `bw.py` renders mock-ups with the brand and sub-site LoRAs and ranks them by brand distance. The folder then goes to artwright-judge, which never scores brand fidelity.

**Example.** A pricing-page sweep across LoRA weights: brandwright keeps the weights that stay on-brand, and artwright picks the ones that also read well.

**Use both when** the mock-up has to be on-brand and good. Each plugin judges only what it is built to judge.

## askwright

[askwright](https://github.com/m4bwav/askwright): The final mock-up choice is often a person's: brandwright's ranked mock-ups go on an askwright page side by side.

**Handoff.** brandwright writes the ranked mock-ups, and askwright shows the top few with a recommended pick and saves the answer to disk.

**Example.** Three hero-section variants go out as one side-by-side question, and the pick is recorded for the code route to build from.

**Use both when** a stakeholder signs off on the look. They answer one question instead of reading a folder.

## tokenwright

[tokenwright](https://github.com/m4bwav/tokenwright): Captioning, sweeps and captures produce a lot of output. tokenwright's habits (scripts that print short results, outlines before reads) keep long brand-kit sessions cheap.

**Handoff.** None at run time. tokenwright's habits are why `bw.py`'s commands print one short JSON result instead of full logs, and its `tw.py` shows where a long training or capture session spent its tokens.

**Use both when** a brand kit takes many sessions. Capture, captions and weight sweeps are exactly the repeat jobs tokenwright says to script.
