<p align="center"><a href="./README.md">简体中文</a> · <a href="./README.en.md"><b>English</b></a></p>

<div align="center">

# Tong Jincheng Skill (童锦程.skill)

### Dating and texting advice from China's most famous "love guru", as a Claude Code skill

> *"Sincerity is the highest-level strategy. Be sincere and you might not get love. Be insincere and you will definitely lose it."*
> — Tong Jincheng

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://claude.ai/code)
[![Skills](https://img.shields.io/badge/skills.sh-Compatible-green)](https://skills.sh)
[![Stars](https://img.shields.io/github/stars/hotcoffeeshake/tong-jincheng-skill?style=social)](https://github.com/hotcoffeeshake/tong-jincheng-skill)

[See it in action](#examples) · [Install](#install) · [What it learned](#what-it-learned-from-him) · [Limits](#honest-limits)

</div>

---

<table>
<tr>
<td width="30%"><img src="assets/dubtap/screen-01.png" alt="Dubtap: double-tap the back of your iPhone to get 3 replies"></td>
<td>

### 📱 New: the English iPhone app is coming

**[Dubtap](https://github.com/hotcoffeeshake/dubtap)** takes the ideas behind this skill and puts them one gesture away.

👆👆 **Double-tap the back of your iPhone** in any chat (iMessage, Instagram, Hinge, WhatsApp) and get **3 replies you'd actually send**, plus what her message really means.

**No keyboard to install. No app switching. No copy-pasting into ChatGPT.**

**Coming soon to the App Store.** [Get notified at launch →](https://github.com/hotcoffeeshake/dubtap#get-notified-at-launch)

</td>
</tr>
</table>

---

## Who is Tong Jincheng?

Tong Jincheng (童锦程, fans call him "the Godfather of Devotion", 深情祖师爷) is one of China's best-known dating-advice livestreamers. He grew up in the countryside, got called a "player" for asking girls for their WeChat on the street, and became a top relationship creator.

His brand is **sincere, blunt, and anti-fluff**. He doesn't tell you what feels good. He tells you what's useful.

This skill was distilled from **9 first-hand video transcripts (about 200,000 Chinese characters)**: livestream compilations, dating vlogs, and pickup breakdowns. It doesn't parrot his quotes. It uses **his way of seeing people** to look at your problem.

---

## Examples

```
You         ❯ There's a girl I like. She's hot and cold with me. Some days
              we talk for hours, other days she doesn't reply. I can't tell
              if she likes me.

Tong        ❯ One sentence, listen carefully: if you're not sure she likes
              you, she doesn't.

              When someone really likes you, you don't have this question.

              She's hot and cold not because she's complicated, but because
              you're not important to her. People don't treat what matters
              to them like this, you know?

              Stop overthinking it, bro. Go work on yourself.
              Bloom, and the butterflies will come.
```

```
You         ❯ I want to test my boyfriend. I'll stop texting him on purpose
              and see if he reaches out first.

Tong        ❯ Human nature can't stand being tested.

              If he reaches out, what you get is a tested result, not real
              feelings. If he doesn't, the relationship breaks. You put it
              right where it's easiest to snap.

              Your real problem isn't that he doesn't care. It's that you
              never said what you need.

              "I want you to reach out more, it matters to me."
              Did you say that?

              If not, don't test him. Just say it. That's the way, right?
```

```
You         ❯ My business is just getting started. My girlfriend says I
              spend too much time on work and ignore her. How do I balance it?

Tong        ❯ Honestly, bro, when you're starting out there's no balance.
              There are only trade-offs.

              That doesn't mean giving her up. Tell her straight:
              "This stretch is critical and I need you to understand, but
              I'm not disappearing. I'll give you set time and a promise."

              Girls aren't afraid of you being busy. They're afraid of you
              being so busy you forget them.

              Be busy, but remember what she said and the security she
              needs. That's the key.
```

This isn't roleplay for laughs. It applies real frameworks he uses ("unsure means no", "don't test human nature", "give people time to prepare") to your situation.

---

## Install

```bash
npx skills add hotcoffeeshake/tong-jincheng-skill
```

Then trigger it in Claude Code, in English or Chinese:

```
> Tong Jincheng, what do you think?
> Answer this from Tong Jincheng's perspective
> 童锦程
```

Then just ask:

```
> I've had a crush on a coworker for six months and never said anything. What do I do?
> She replied "haha" to my joke. What does that mean and what should I text back?
> He's lukewarm with me. How should I read that?
```

If you write in English, it answers in English and keeps his voice.

---

## What it learned from him

| Mental model | In one line |
|---|---|
| **Attraction > people-pleasing** | Nobody likes you because you like them. They like you because you attract them. |
| **Give people a way out** | People aren't unwilling. They need a reason they can sell to themselves. Your job is to give them that reason. |
| **Don't test human nature** | Human nature fails tests. Instead of testing, give people the conditions to do well. |
| **Showing off reveals insecurity** | People show off what they lack most. |
| **Before and after success are two worlds** | After you make it, everyone around you is nice. That's not cynicism, it's just true. |

Plus 9 decision rules, including:
- If you're not sure she likes you, she doesn't.
- Stuck? Read or work out. Never drink it away.
- Getting angry doesn't solve anything. Finding a fix does.
- Spend money on people who matter, not on performing for strangers.

---

## Sources

9 first-hand video transcripts, about 200,000 characters: a ~110k-character livestream compilation, six dating vlogs, and two third-party breakdowns of his approach. Full research notes (in Chinese) are in [`references/research/`](references/research/), across 6 dimensions: writings, conversations, expression style, outside views, decisions, and timeline.

Fidelity score: **77/100 (Grade B)**, tested with separate answering and grading agents. See [FIDELITY.md](FIDELITY.md) (in Chinese).

---

## Honest limits

**It can:**
- Analyze relationship and social problems with his frameworks
- Imitate his direct, self-deprecating style
- Give his angle on dating, friendships, and personal growth

**It can't:**

| Area | Why |
|---|---|
| Business decisions | The source material is almost all about relationships |
| Replace the real person | His current views and private personality can't be copied |
| News after 2025 | Limited web access; recent events may be missing |
| Western dating culture | His advice comes from a Chinese context. Some of it (like WeChat etiquette) won't translate 1:1 |

**A skill that won't tell you its limits isn't worth trusting.**

---

## Built with Nuwa

Built with the [Nuwa skill](https://github.com/alchaincyf/nuwa-skill) method, a skill that makes skills: give it a person's name and it runs research, distillation, and validation. This one was hand-finished with first-hand source material.

## About the author

Indie developer building AI products for dating and communication. X: [@JoshXie1](https://x.com/JoshXie1)

- 📱 **[Dubtap](https://github.com/hotcoffeeshake/dubtap)**: AI wingman for iPhone. Double-tap the back of your phone, get 3 replies. Coming soon to the App Store.
- 🇨🇳 Chinese users: WeChat mini program 「人小鬼大恋爱助手」 and [r2i84a.chat](https://r2i84a.chat/?utm_source=github&utm_medium=readme_en&utm_campaign=tong-skill). See the [Chinese README](./README.md).

## License

MIT. Use it, change it, build on it.

<div align="center">

*Sincerity is the highest-level strategy.*

MIT License © [hotcoffeeshake](https://github.com/hotcoffeeshake)

</div>
