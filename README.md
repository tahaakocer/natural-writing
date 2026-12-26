# natural-writing

A Claude Code skill for writing and editing Turkish and English prose without the usual AI patterns: inflated
importance, "not just X, but also Y", commentary tacked onto the end of a sentence.

Swapping the words doesn't fix such a text, because most of those sentences carry no information to begin with. So the
skill has Claude list the facts first and write from that list. A sentence that adds nothing is deleted. After writing,
Claude checks the text against the list again, so that no fact is lost, invented or made to sound more certain.

> **Before:** Shelfmate is a groundbreaking app that empowers neighbours to lend each other books, fostering a vibrant
> community and underscoring the enduring power of reading.
>
> **After:** Shelfmate is an app for lending books to your neighbours.

## Install

```
/plugin marketplace add tahaakocer/natural-writing
/plugin install natural-writing@tahaakocer-plugins
```

Then ask for a text, or paste one and say what bothers you:

```
/natural-writing fix this email, it sounds like AI wrote it: ...
```

Claude can also pick the skill up on its own when you ask for a README, PR description, email, blog post or app text.
To go through many strings at once, ask for a list first: "scan `en.json`, show me old and new, change nothing yet".

## What it does to a text

It keeps the narrator and the form of address. A text that says "the team built" doesn't become "we built", and in
Turkish "siz" doesn't turn into "sen". Jokes stay. Names, numbers, dates, quotes and links are left as they are.

When it removes a claim, such as "experts say" with no expert named, it tells you.

A file's own conventions win over the skill's formatting rules, so a PR template stays a PR template.

It won't add typos, slang or made-up anecdotes to look human. The aim is a better text, and getting past AI detectors is
not something it was built or tested for.

## Where the patterns come from

They are condensed from two Wikipedia pages maintained by WikiProject AI Cleanup:
[Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and
[Signs of AI use in comments](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_use_in_comments).

Those pages cover English. The Turkish list was written for this skill, from the same categories, and has no published
source behind it. If a pattern is wrong or missing, open an issue with an example sentence.

The instructions in `SKILL.md` are in Turkish. Claude follows them for English texts too; the English patterns are in
[`references/en.md`](skills/natural-writing/references/en.md) and the Turkish ones in
[`references/tr.md`](skills/natural-writing/references/tr.md).

## Does it help?

A little, in the one small comparison so far. Three texts were each written once with an early version of the skill and
once without it. The versions with the skill passed 14 of 14 checks, the ones without passed 13. The Claude sessions
without the skill could already see personal notes asking for short, natural answers, which probably narrowed the gap.

That test also showed the skill changing the form of address and leaving a blog post too dry. The rules on voice were
added after it.

## Cost

| | characters | ~tokens | loaded |
|---|---|---|---|
| Description | 598 | ~165 | in every session |
| `SKILL.md` | 5,460 | ~1,500 | when the skill runs |
| One pattern file | ~3,100 | ~850 | when the skill runs |

Token figures are estimates (characters ÷ 3.6). In the comparison above, runs with the skill used about 3,600 more
tokens on average, tool calls included.

## Licence

MIT, see [LICENSE](LICENSE). The two pattern files adapt Wikipedia text and are under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Built by [@tahaakocer](https://github.com/tahaakocer).
