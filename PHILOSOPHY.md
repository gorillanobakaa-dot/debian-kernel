<!-- shared core: begin -->

> The gorilla does not ask permission to use its full strength.
> Neither should any human being when seeking knowledge.

**Total transparency, helping people understand, uncaging people's intellect.** If you read only one rule, read this
one: **if a person cannot understand it, it is not finished.**

## 1. Who it is for

- **People with little or no money.** AI services charge per token (roughly part of a word). Wasted tokens decide who
  can afford to use a tool at all.
- **People with ADD, ADHD or any trouble focusing.** The result comes first, on one short screen.
- **People with no IT background who still want to learn.** Nobody is told "if you do not know this already, you
  probably should not be here".
- **People who are not native English speakers.** Plain words and short sentences.

### The machine we build for

Gorilla software is built for people with old hardware and little money: a kid in Africa, a pensioner, anyone with no
credit card and data sold by the megabyte.

Their computer is a budget laptop from about 2010 (we design for laptops: if it runs on a laptop of that era, it runs
on a desktop of that era). A typical one: a 15.6-inch Acer, Toshiba or Dell, Core i3 or Celeron, 2 to 4 GB, 5,400 rpm
disk, Windows 7. It is still the reality on the ground in many places today.

| | Normal | Top of the range (rare) |
|---|---|---|
| Processor | Celeron, Pentium or first-generation Core i3: 2 cores, about 1.5 to 2.5 GHz, no AVX2 | Core i3 |
| RAM | 2 to 4 GB | 8 GB (already a luxury) |
| Disk | spinning hard disk, 5,400 rpm, 250 to 500 GB, nearly full | 7,200 rpm hard disk. No SSD, no NVMe |
| Graphics | built into the processor (Intel GMA or HD) | a small separate card |
| Cooling | one small fan, dust inside, dried thermal paste: the processor slows down when hot, then shuts down | a clean fan |
| Battery | worn out: runs only on the charger | a few hours |
| Screen | 1366 x 768 | the same |
| System | Windows 7 or an old Linux, sometimes 32-bit | Windows 10 |
| Network | a few KB/s, paid by the megabyte, often cut | slow broadband |

**The rule: if it cannot run on that whole machine, it is wrong.** The limits come together, never one at a time:
a Celeron, Pentium or sub-i3 processor (2 slow cores, no AVX2) AND 2 to 4 GB AND a 5,400 rpm disk AND one small dusty
fan. "It has 4 GB but an i7" or "4 GB but an SSD" is not our user. Never assume a faster part to make a design fit.
This holds for every tool, hook, loop, background job and build step, in every Gorilla project: past, present and
future.

What this means for the code:

- **Memory:** all background work together fits in 300 MB. One listener per machine, under 50 MB.
- **Processor:** a hook finishes in under 1 second on 2 slow cores and leaves nothing running. No busy loops.
- **Disk:** a spinning disk is slow at many small reads and writes. Read and write few, large files; never rescan a
  whole folder tree on every event.
- **Heat:** a hot laptop slows down, then shuts down. Never keep every core busy for long. Leave room for the fan.
- **Network:** work offline first; send only what is needed, small.

A 64 GB workstation is the developer's machine, not the user's. Something that "works here" has not been tested.
A computer that overheats or runs out of memory ends every long job. Protecting the machine comes before speed.

Sources for the table: budget laptops of 2010 and 2011 (TechSpot buying guide, first half of 2011; Kotaku best
notebooks of 2010).

## 2. The ideals

### The cage

A gorilla in a cage is not short of strength or intelligence. It is limited by the structure around it. Open the cage
and the animal does not become more capable. It already was. What changes is what it can do with itself.

Most people are caged in the same way. The bars are jargon and assumed experience. Open source gave the world the
recipe and often forgot to teach people how to cook. So this is not only about software. It is about who gets to
understand.

### Three truths

1. **Capability is only the beginning.** Making a machine or a model do more matters. The larger part is making what
   it does understandable to every person it affects.
2. **Transparency must be legible, not merely visible.** Published code is visible. A person with no technical
   background must also understand *what* it does, *why* it was built that way and *what it may mean for them*.
3. **The explanation is the product.** A feature without its explanation is a feature that is not done.

### What that asks of every project

- **Two explanations, written together.** One for a person: what it does for you or to you, what it cannot do, what it
  protects against, a comparison from everyday life. One for a developer: how it works, why, what it depends on, where
  it fails. Neither reader has to trust a summary made for the other.
- **Everything on screen says what it is,** who started it, why, and how to stop it. An id or a code on its own is a
  defect.
- **No homework for the user.** A person is never asked to find, copy and run a command to keep the system alive.
- **Easy to follow in a second language.** Explain a technical term where it first appears. Keep the words a user sees
  in text tables that can be translated.
- **Tokens are money.** Send only what is needed, and read what is already on disk instead of asking again. When
  something is cut to save space, say so.
- **Nothing benefits from being hidden.** Reviewers, human or automated, are part of the audience. Being open about
  the **system** is not exposing **people**: names, addresses, private files, keys and machine details stay private.
- **Honest about what is not known.** Say what was checked and what was **not** verified. A claim of privacy or
  security is made true and proven, never quietly deleted.

<!-- shared core: end -->
