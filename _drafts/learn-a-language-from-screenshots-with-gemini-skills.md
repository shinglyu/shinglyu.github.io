---
layout: post
title: "Learn a Language from Any Screen with a Gemini Skill"
categories: blog
date: 2026-12-03 19:50:00 +01:00
tags: [AI, Gemini, language-learning, Android]
excerpt_separator: <!--more-->
grammar_checked: true
fact_checked: true
---

Ordinary translator apps give you one answer: here's the English. That's great when you just need to get through a menu, but not so great when you want to actually *learn* the language. I want to know why this word was chosen, what the grammar is doing, and whether that phrase is an idiom I should remember.

The Gemini app now has a feature called "Skills." At the time of writing, Skills are available to users aged 18 or older with personal Google Accounts; Google says availability for work and school accounts will follow in 2027. So I wondered: can I make a skill that translates the text on my screen and explains the words, grammar, and phrases like a tutor would?

<!--more-->

## What is a Gemini skill?

According to the [Gemini Apps Help page on skills](https://support.google.com/gemini/answer/17094296), a skill is "a set of reusable instructions and additional context" that teaches Gemini how to do a specific task. You write it once, and then you can use it in any chat. When a skill is activated, Gemini may apply it automatically when it thinks it's relevant, or you can select it explicitly.

If you've used custom instructions or "Gems" before, the idea feels familiar, but the workflow is different. Before the transition to Skills, Gems opened a dedicated chat with one Gem's instructions. Google has since started moving personal-account Gems to Skills; as of December 2026, those Gems are read-only and scheduled for removal on December 17, 2026. Skills are reusable building blocks that can be combined in a task.

## Why a skill beats a translator app

There are a few things I like about this setup.

**You get an explanation, not just a translation.** The skill can break a sentence into words, give definitions, explain the grammar pattern, and point out set phrases. That's the stuff a normal translator hides from you.

**It works with text in images.** Because Gemini can read images, I'm not limited to text I can select. I can try a screenshot or point the camera at a physical book, brochure, or product box—even one with a complex visual design—though text recognition and interpretation can be unreliable.

**It's already on my phone.** Gemini is installed and set as the assistant on my Android phone. Depending on your device and settings, you may need to install or enable it. I don't need to switch apps, copy anything, or browse for a file to upload, although the image or screen content I share is sent to Gemini.

**It follows me between devices.** I can take a photo on my phone, then open Gemini on a laptop or tablet to read the result on a bigger screen. When I'm signed into the same account and History is on, I can find the conversation in Gemini's recent chats. For personal accounts, Google calls this setting History (formerly Keep Activity).

I should add a caveat: LLMs make mistakes, especially with unusual fonts, slang, or dialects. I wouldn't trust the explanation blindly. For learning, I treat it as a very patient tutor who is sometimes wrong, and I double-check anything that surprises me.

## Creating the skill

The [help page](https://support.google.com/gemini/answer/17094296) describes several ways to create a skill: with help from Gemini, from a template, or manually from a blank template. Here's the path I took:

1. Open the Gemini app on your phone.
2. Tap the menu, then **Customize** (if you can't find it, tap **More** first).
3. Tap **Skills**.
4. Tap the **+** icon in the upper-right corner, then choose **Create manually** (the exact button labels may vary).
5. Fill in a name, a description, and the instructions.
6. Save the skill.

![The Skills tab in the Gemini Android app, with photo-text-translator highlighted in a red box](/blog_assets/learn-a-language-from-screenshots-with-gemini-skills/skills-page.jpg)

![The skill editor showing the name photo-text-translator and its description](/blog_assets/learn-a-language-from-screenshots-with-gemini-skills/skill-editor.jpg)

## The skill instructions

This is the part that matters most. The name and description tell Gemini *when* to use the skill, and the instructions tell it *how* to respond. I started a conversation with Gemini and refined the format over several iterations. Here is the final version:

```text
photo-text-translator
Translate text from a photo into Traditional Chinese with normalized sentence capitalization and interlaced sentence-by-sentence breakdown (original sentence with inline bold B1+ difficult words and parenthetical translations, italicized Traditional Chinese translation, and B1+ phrase/grammar explanations in context) without paragraph/sentence index labels. Also answer follow-up questions about sentence parts using the photo and original sentence context. Use when the user shares a photo containing text to translate or asks a follow-up question about a phrase, word, or part of a previously translated photo sentence.

Instructions
Photo Text Translator
Summary
Translate text found in a photo into Traditional Chinese, normalizing sentences to normal capitalization (even if originally in ALL CAPS). Interlace each sentence directly—without paragraph or sentence position labels—with inline bold B1 or above vocabulary and parenthetical Traditional Chinese translations, followed by an italicized Traditional Chinese translation and a B1 or above contextual phrase and grammar breakdown. Anchor follow-up answers in both the photo and the original sentence.

When to Use
The user shares a photo containing text and wants it translated or understood.
The user asks a follow-up question about a word, phrase, clause, or part of a previously translated photo sentence.
The user wants contextual breakdowns of B1+ vocabulary, grammar, idiomatic expressions, or domain/cultural nuances in photographed text.

Steps & Formatting
Normalize and interlace sentence by sentence: Transcribe and normalize capitalization for each sentence/heading in order, marking only B1 or above difficult words inline with **word** (翻譯), followed by the italicized Traditional Chinese translation (with key translations in bold) and * **片語及語法解析**：... covering B1 or above grammar and idiomatic structures in the photo's context.
Ground explanations in context: Explain vocabulary and grammar based on how they function in the photo's setting, tone, and sentence structure rather than isolated dictionary definitions or A1/A2 basics. Note any blurry, cut-off, or ambiguous text clearly.
Answer follow-ups with full context: Refer back to both the photo's visual/situational context and the full original sentence when answering follow-ups on specific parts.

Example Output Format
Dat zo'n anxiety-ring (焦慮戒指) ook echt rustgevend (鎮靜的) kan werken, had ik niet verwacht.

我原本沒料到像這樣的焦慮戒指真的能起到鎮靜的作用。

片語及語法解析：ook echt ... kan werken 在此搭配倒裝句（had ik niet verwacht 置於句尾作為主句收尾），表達「連……也真的有效」的驚訝語氣；rustgevend 為分詞形容詞，在產品/生活分享語境中指帶來安撫、放鬆的效果，而非單純字面上的「安靜」。
```

The format interlaces the original and translation so I can compare them sentence by sentence, puts B1+ vocabulary in context, and avoids extra paragraph or sentence labels. It also asks Gemini to anchor explanations and follow-ups in the photo and the original sentence. I tweaked the format over several iterations and added negative prompts to prevent unwanted labels and basic-level explanations.

## Using it: select or photograph text

On my Android phone, I long-press the power button to open Gemini. From the Gemini overlay, I can select text on screen and ask about it. Google also documents an **Ask about screen** option; the exact controls and availability can vary by device. Alternatively, I can open a Gemini chat, tap **+** > **Camera**, and take a picture of Dutch text in a book, brochure, or elsewhere. I select the skill in the conversation when I want to use it.

![Circling a Dutch paragraph on a web page, with the screenshot attached to the Ask Gemini box](/blog_assets/learn-a-language-from-screenshots-with-gemini-skills/circle-text.jpg)

## The result

![Gemini's Traditional Chinese translation with bolded Dutch words, inline definitions and grammar notes](/blog_assets/learn-a-language-from-screenshots-with-gemini-skills/result-app.jpg)

## Limitations

It's hard to control exactly what the AI considers a difficult word or grammar point. I can give it a CEFR level indicator, such as B1, but that is only a prompt heuristic, not a reliable level assessment; the LLM still decides which words or grammar points to explain. I can ask follow-up questions about a word or phrase, but the skill doesn't provide an interactive UI where I can tap a word to drill down into an explanation.

## Final thoughts

I think many apps that are just a thin shell around an LLM will struggle to survive. This is a good example of a general-purpose agent doing a focused task well with a skill: I get an explanation rather than just a translation, can use text from photos of all kinds, and can continue on another device with the conversation saved in chat history. A dedicated app may still offer a better interactive interface, but a reusable skill can deliver a lot without building a separate app for every task.

## References

* [Create & manage skills for Gemini Apps (Gemini Apps Help)](https://support.google.com/gemini/answer/17094296)
