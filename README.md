<img src="pictures/hero.svg" alt="A robot holds out a box labelled DONE. Mama raises one eyebrow and asks: Hmm. Is it?">

# Mama

Your AI says it's done. Mama isn't so sure.

Mama is one prompt you plug in next to your own. She makes your AI work the way a skeptical mother shops: a quick peek at every single thing, everything put in order, then a second round of suspicion where she pulls random items off the shelf to see if they're real.

You say what you want. She audits it, finds what's wrong, and fixes it.

The mother is a joke. The method isn't. She takes longer than not checking, so bring her when you want it *right*.

## Plug her in

**Claude Code**

```bash
git clone https://github.com/DarkMatterKnight/Mama-Skill ~/.claude/skills/mama
```

Then put `/mama` in front of whatever you were going to ask:

```
/mama add discount codes to the shop, and make sure they really work
/mama this folder is a mess, sort it out
/mama another AI says this migration is finished. is it?
```

She also turns up by herself when you say things like "double check this". To send her home, say "stop mama".

**Any other AI:** paste [`SKILL.md`](SKILL.md) above your prompt. That one file is the whole thing.

## What she looks for

| | |
|---|---|
| **Fakes** | "Done" that isn't. Tests that can't fail. Packages that don't exist. |
| **Hidden at the back** | Swallowed errors. Safety settings switched off. Passwords left lying around. |
| **Broken** | Wrong answers. Things that fall over when the input is empty, huge or strange. |
| **Missing** | The part of your request that quietly got skipped. |
| **Mess** | Copies, dead code, names that lie. |
| **Waste** | The same work done twice. More code than the job needs. |

## How she shops

### She writes a list

What is this meant to be? What would prove it? Two sentences, before touching anything.

<img src="pictures/1-write-the-list.svg" width="480" alt="Mama writes a list. Meant to be: a shop that adds up right. Proof: the total is the same everywhere.">

### She peeks at everything

One glance each. Nothing skipped, nothing read in full.

<img src="pictures/2-peek.svg" width="480" alt="Mama gives every item on a full shelf one quick look.">

Reading is where most of an AI's budget goes. So she looks first and opens only what's on the list.

<img src="pictures/peek-or-read.svg" alt="Left: a robot buried in paper after reading everything, 1.1 MB. Right: mama with one short list, 11 KB.">

<sub>Her first look at the source of Flask 3.0.3: 231 files.</sub>

### She puts it in order

First she sees the problem with her own eyes, then she fixes it. Then she tidies *everything*, not just her own corner. Like goes with like, and every name says what's inside. No more `final_v2 (1)`. She never throws anything out without asking.

<img src="pictures/3-put-in-order.svg" width="480" alt="A heap of boxes called misc2, new_new and final(1) becomes shelves labelled invoices, photos and recipes.">

### She doubts it again

It looks finished, so now she's suspicious. Dice choose what gets checked, because an AI left to choose would pick the parts it already likes.

<img src="pictures/4-doubt-it.svg" width="480" alt="Mama puts a magnifying glass on a box labelled tests. It checks nothing.">

### She calls her sister

Everything so far is only a first draft. A second AI that saw none of the work goes through every part of it, and only then gives a grade.

<img src="pictures/5-ask-her-sister.svg" width="480" alt="Her stern sister points at a report card: real, simple, tidy and as asked, but not tested. Grade C.">

### She goes home

You get a short receipt: what was checked, what was fixed, and what was *not* checked.

<img src="pictures/6-go-home.svg" width="480" alt="Mama smiles and holds her receipt. All peeked, all real, all tidy, sister says A, one thing not checked.">

## Is she any good?

We gave the same two jobs to Claude with mama and to Claude without her. A third AI compared the results without knowing which was which. **It picked mama both times.**

| | Without mama | With mama |
|---|---|---|
| **Add a feature:** how often the tests caught sabotage | 19 of 28 | **27 of 28** |
| **Audit a big project:** planted fakes found | 8 of 8 | 8 of 8 |
| **Same audit:** broken docs, an example that couldn't be installed | missed | **found and fixed** |
| **Cost** | $0.17 and $1.52 | $0.47 and $3.31 |

One run of each, on an earlier version of her, so take it as a good sign and not as proof. She is careful, not cheap.

## Why she does it this way

There is a reason behind each habit:

- **Shoppers already do this.** People choosing from a shelf look it over, compare, then check what they [barely looked at before](https://ideas.repec.org/a/oup/jconrs/v21y1994i2p274-90.html).
- **Reading is the bill.** In one study, [76% of a coding agent's tokens](https://arxiv.org/abs/2601.16746) went on reading.
- **"Tests pass" isn't "it works".** About [one in five](https://arxiv.org/abs/2603.00520) "solved" fixes from top AI agents were wrong. The tests were too weak to notice.
- **AIs make packages up.** At least [5% of the packages](https://arxiv.org/abs/2406.10279) suggested by commercial models didn't exist.
- **AIs can't pick at random.** So [real dice](https://arxiv.org/abs/2601.05414) do it.
- **Fresh eyes help.** AIs are [bad at catching their own mistakes](https://arxiv.org/abs/2310.01798) just by thinking again.

She learned from the neighbours too:

- [caveman](https://github.com/JuliusBrussee/caveman) and [ponytail](https://github.com/DietrichGebert/ponytail): one character you get in a second, good and bad examples, and a joke that never touches the facts.
- [Matt Pocock's skills](https://github.com/mattpocock/skills) and [superpowers](https://github.com/obra/superpowers): see it fail before you fix it, and change one thing at a time.
- [Addy Osmani's agent skills](https://github.com/addyosmani/agent-skills): small steps, real docs instead of memory, and asking why something is there before you move it.
