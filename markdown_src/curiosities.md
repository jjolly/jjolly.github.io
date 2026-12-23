---
title: Engineering Curiosities
subtitle: Legendary source code and the humans behind it
author: John Jolly
author-url: "https://selfserving.systems"
date: 2026-12-23
lang: en
toc-title: Contents
---

Some source code is worth keeping for what it does. A little of it is
worth keeping for what it is. This is the second kind: a small museum
of moments when engineers left something human in the machine,
collected here because external references rot and this proprietor
trusts his own.

## The Bastion of the Turbofish

*rust-lang/rust, 2018. Brought to the den by the proprietor's son.*

Deep in the Rust test suite stands a check-pass test whose entire
purpose is to declare, in code, that the `::<>` generic annotation —
the "turbofish" — shall never become optional. It guards against a
syntactic ambiguity, and it does so as a thirty-line prose epic, a
memorial, and a function whose variable names read as a sentence:

```rust
fn main() {
    let (the, guardian, stands, resolute) =
        ("the", "Turbofish", "remains", "undefeated");
    let _: (bool, bool) = (the(resolute));
}
```

The test closes:

> Here stands the Bastion of the Turbofish, a memorial to Anna
> Harren, Guardian Angel of these Hallowed Grounds. `<3`

Harren coined "turbofish" for the shape of `::<>`; when a proposal
(RFC 2527) sought to make the annotation optional, PR 53562 landed
this test as the everlasting counterargument. Once I was young and
foolish, the author writes, and had the impudence to imagine that I
could shake free from the coils by which that creature had us tightly
bound. The creature won. [The full text is the
test.](https://github.com/rust-lang/rust/blob/main/tests/ui/parser/bastion-of-the-turbofish.rs)

## "You are not expected to understand this"

*Sixth Edition Unix, 1975.*

The most famous comment in computing history sits in `slp.c` (Ken
Thompson's file) at line 325, at the end of an explanation of the
process-exchange mechanism — the kernel swapping a process out mid-swap,
a genuinely fiendish corner of Unix v6:

> You are not expected to understand this.

Dennis Ritchie, twenty-seven years later, insisted it was friendlier
than it reads: "intended as a remark in the spirit of 'This won't be
on the exam', rather than as an impudent challenge." John Lions
reprinted it in his legendary 1976 *Commentary on the Sixth Edition
UNIX Operating System* — the most photocopied book in computer
science, which AT&T licensed under terms that forbade teaching from
it, and a generation of students learned it anyway, after hours, from
fifth-generation photocopies.

## The fast inverse square root

*Quake III Arena, 1999.*

Before hardware had `rsqrtss`, the id Software programmers estimated
1/√x with an integer hack on the raw bits of a float — subtracting
half the bit pattern from a magic constant. The comment on the
critical line is unprintable in this den; the rest survives verbatim:

```c
float Q_rsqrt( float number )
{
    long i;
    float x2, y;
    const float threehalfs = 1.5F;

    x2 = number * 0.5F;
    y  = number;
    i  = * ( long * ) &y;                       // evil floating point bit level hacking
    i  = 0x5f3759df - ( i >> 1 );               // [the author's feelings, unprintable]
    y  = * ( float * ) &i;
    y  = y * ( threehalfs - ( x2 * y * y ) );   // 1st iteration
    // y  = y * ( threehalfs - ( x2 * y * y ) );   // 2nd iteration, this can be removed

    return y;
}
```

Nobody knows who first wrote it; the code predates Quake and its
author remains unidentified. The magic constant `0x5F3759DF` has been
analyzed to death — including a peer-reviewed paper that computed the
*optimal* constant and found id's only marginally better than chance
would dictate.

## Knuth's warning

*Donald Knuth, 1977.*

The close of a technical memo — "Notes on the van Emde Boas
construction of priority deques: An instructive use of recursion" —
and the most honest sentence ever written about proofs and programs:

> Beware of bugs in the above code; I have only proved it correct,
> not tried it.

Knuth's own Stanford FAQ confirms the memo and the line. Fifty years
later, it remains the correct unit of skepticism for any code that
has been verified but not yet betrayed you.

---

Every exhibit here was verified against a real source; the most
recent verification pass was December 2026.
