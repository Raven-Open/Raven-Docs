# Course matching

Raven links your StudentVUE classes with your Google Classroom classes so each class opens as one combined card. Matching is many-to-many, and classes on either side can stay unmatched if you don't have a partner for them.

## 1. Exact link check

If StudentVUE includes a Google Classroom URL or course ID that matches a Classroom course, Raven links them immediately with a score of **`1.0`**, even if the names are completely different (for example, `"Homeroom"` in StudentVUE and `"Robotics Club"` in Classroom).

## 2. Text normalization

Before comparing names, Raven lowercases everything, drops apostrophes, strips leading zeros from numbers, splits letters from digits (`Bio2` → `bio`, `2`), and cleans up common school naming quirks:

- Joins dotted initials (`U.S.` → `us`, `P.E.` → `pe`).
- Converts `"advanced placement"` to `"ap"`.
- Extracts explicit periods (`P2`, `Per. 2`, `Pd 2`, `Period 2`, `2nd Period`) so they can be compared separately from the subject name.
- Removes noise like school years (`2026-27`), semesters (`S1`), quarters (`Q2`), sections (`Sec 3`), room numbers (`Rm 12`), and filler words (`period`, `class`, `mr`, `mrs`, `ms`, `mx`, `dr`, `the`).
- Converts Roman numerals `I`–`VI` (when they appear after a subject word) into level numbers (`Algebra II` → `algebra`, `2`).
- Expands common abbreviations (`hon` → `honors`, `bio` → `biology`, `chem` → `chemistry`, `calc` → `calculus`, `alg` → `algebra`, `geom` → `geometry`, `eng` → `english`, `lit` → `literature`, `lang` → `language`, `hist` → `history`, `gov`/`govt` → `government`, `econ` → `economics`, `phys` → `physics`, `psych` → `psychology`, `stat`/`stats` → `statistics`, `span` → `spanish`, `fr` → `french`, `cs` → `computer science`, `pe` → `physical education`, `us` → `united states`).

Name similarity blends word-set Dice similarity with character-bigram Dice similarity:

```text
similarity = 0.6 * token_dice + 0.4 * bigram_dice
```

## 3. Scoring factors

| Factor | Weight / Adjustment | Notes |
|---|---:|---|
| Course name similarity | `0.80 * similarity` | Uses expanded subject words |
| Same period | **`+0.12`** | Only when both sides specify a period |
| Different period | **`-0.30`** | Hard block on auto-linking (capped at `0.77`) |
| Teacher last name in Classroom title | **`+0.12`** | Ignored if the surname is also a word in the SV course name (e.g., teacher `"French"` for `"French 2"`) |
| Same room | **`+0.08`** | Normalizes `"Room 012"`, `"Rm. 12"`, and `"12"` to `"12"` |
| Different course level | **`-0.40`** | E.g., `Algebra 1` vs `Algebra 2`; hard block on auto-linking (capped at `0.77`) |

Reported fuzzy scores are clamped to **`[0.0, 0.99]`** so only an exact Classroom URL/ID match shows `1.0`:

$$
S_{\text{course}} = \operatorname{clamp}\!\left(0.80 \, s_{\text{name}} + \delta_{\text{period}} + \delta_{\text{teacher}} + \delta_{\text{room}} - \delta_{\text{level}},\; 0.0,\; 0.99\right)
$$

If a pair has a period or course-level conflict, it is additionally capped at `0.77` so it can never auto-link.

## 4. Auto-link vs. close-call thresholds

Raven runs greedy one-to-one selection, highest score first:

| Rule | Value |
|---|---:|
| Auto-link minimum score | **`0.78`** |
| Close-call minimum score | **`0.48`** |
| Required lead over any rival pair (`winner_margin`) | **`0.08`** |
| Ceiling for blocked pairs (`period` or `level` conflict) | **`0.77`** |

A candidate auto-links only when $S \ge 0.78$ and it leads every competing pair by at least the tie-break margin:

$$
S_1 - S_2 \ge 0.08
$$

Pairs with $0.48 \le S < 0.78$ (or blocked/tied pairs above `0.48`) are shown as **close calls** so you can pick the right one. Ties break deterministically by StudentVUE ID, then Classroom ID.

## 5. Existing links, rejections, and community feedback

- Pairs you already linked or rejected are never proposed again.
- A class that already has a link won't be fuzzy-linked a second time; only a confident extra match (`>= 0.78`) is offered as a close call.
- Manually confirming a course link records a community upvote (`+1`), while rejecting or unlinking records a downvote (`-1`).
- Using the [shared Beta posterior](README.md#community-feedback--gradual-suppression) with prior $\alpha_0 = 3.5, \beta_0 = 0.5$ (starting confidence $p_0 = 3.5 / 4.0 = 0.875$):
  - Community effects need at least $d \ge 3$ rejections: the first 2 rejections make no change for other students (they only affect the students who rejected).
  - Once $d \ge 3$, rejected suggestions are probabilistically suppressed based on consensus.
  - Once $d \ge 3$, even an **automatic link** is demoted to a close call (asks instead of auto-linking) if community confidence drops below **`0.75`**.
  - A link you saved or confirmed is never altered by community votes.

### Confidence-ranked manual dropdowns

When you open the manual link picker, every unlinked pair is scored by the matching heuristic and smoothly adjusted by community confirmations/rejections, then sorted highest-confidence first so the most likely match sits at the top:

$$
S_{\text{rank}} = S_{\text{course}} \cdot \operatorname{clamp}\!\left(0.2 + 0.8 \cdot \frac{c}{p_0},\; 0.2,\; 1.15\right)
$$

## Reference snippet

```python
import re
from collections import Counter

NAME_WEIGHT = 0.80
SAME_PERIOD_BOOST = 0.12
PERIOD_CONFLICT_PENALTY = 0.30
TEACHER_BOOST = 0.12
ROOM_BOOST = 0.08
LEVEL_CONFLICT_PENALTY = 0.40

AUTO_THRESHOLD = 0.78
CLOSE_THRESHOLD = 0.48
WINNER_MARGIN = 0.08
MAX_UNSAFE_SCORE = AUTO_THRESHOLD - 0.01
MAX_FUZZY_SCORE = 0.99

ABBREVS = {
    "hon": "honors", "hons": "honors", "hnrs": "honors", "honor": "honors",
    "bio": "biology", "chem": "chemistry", "calc": "calculus", "alg": "algebra",
    "geom": "geometry", "eng": "english", "lit": "literature", "lang": "language",
    "hist": "history", "gov": "government", "govt": "government", "econ": "economics",
    "phys": "physics", "psych": "psychology", "stats": "statistics", "stat": "statistics",
    "span": "spanish", "fr": "french", "cs": "computer science",
    "pe": "physical education", "us": "united states",
}

ROMAN = {r: i + 1 for i, r in enumerate(["i", "ii", "iii", "iv", "v", "vi"])}
PERIOD_WORDS = {"p", "per", "pd", "prd", "period", "periods"}
ORDINALS = {"st", "nd", "rd", "th"}
STRIP_WITH_NUM = {"s", "sem", "semester", "q", "quarter", "section", "sec", "room", "rm"}
FILLER = {"period", "per", "class", "mr", "mrs", "ms", "mx", "dr", "the", "sem", "semester"}
HONORIFICS = {"mr", "mrs", "ms", "mx", "miss", "dr", "prof", "jr", "sr", "ii", "iii"}


def tokenize(text: str) -> list[str]:
    cleaned = text.replace("'", "").replace("\u2019", "").lower()
    raw = re.findall(r"\d+(?:\.\d+)?|[a-z]+", cleaned)
    tokens = []
    for tok in raw:
        if tok[0].isdigit():
            if "." in tok:
                whole, rest = tok.split(".", 1)
                tokens.append(f"{whole.lstrip('0') or '0'}.{rest}")
            else:
                tokens.append(tok.lstrip("0") or "0")
        else:
            tokens.append(tok)
    return tokens


def merge_initials(tokens: list[str]) -> list[str]:
    merged: list[str] = []
    for tok in tokens:
        if merged and (merged[-1], tok) in {("u", "s"), ("p", "e")}:
            merged[-1] = merged[-1] + tok
        else:
            merged.append(tok)
    return merged


def similarity(a: list[str], b: list[str]) -> float:
    if not a or not b:
        return 0.0
    if a == b:
        return 1.0
    sa, sb = set(a), set(b)
    token_dice = 2.0 * len(sa & sb) / (len(sa) + len(sb))

    def bigrams(words: list[str]) -> Counter[tuple[str, str]]:
        chars = "".join(words)
        return Counter(zip(chars, chars[1:]))

    ba, bb = bigrams(a), bigrams(b)
    total = sum(ba.values()) + sum(bb.values())
    if total == 0:
        bigram_dice = 0.0
    else:
        shared = sum(min(count, bb[k]) for k, count in ba.items())
        bigram_dice = 2.0 * shared / total
    return 0.6 * token_dice + 0.4 * bigram_dice


def parse_course_name(name: str) -> tuple[list[str], set[int], set[str]]:
    tokens = merge_initials(tokenize(name))
    words: list[str] = []
    periods: set[int] = set()
    levels: set[str] = set()
    i = 0

    def at(idx: int) -> str:
        return tokens[idx] if 0 <= idx < len(tokens) else ""

    def small_num(tok: str) -> int | None:
        return int(tok) if tok.isdigit() and len(tok) <= 2 else None

    while i < len(tokens):
        tok = at(i)
        p = small_num(tok)
        if p is not None and at(i + 1) in ORDINALS and at(i + 2) in PERIOD_WORDS:
            periods.add(p)
            i += 3
            continue
        if tok in PERIOD_WORDS and (p2 := small_num(at(i + 1))) is not None:
            periods.add(p2)
            i += 2
            continue
        if tok in STRIP_WITH_NUM and at(i + 1).isdigit():
            i += 2
            continue
        if len(tok) == 4 and (tok.startswith("19") or tok.startswith("20")):
            i += 2 if len(at(i + 1)) == 2 and at(i + 1).isdigit() else 1
            continue
        i += 1
        if tok in FILLER:
            continue
        if tok == "advanced" and at(i) == "placement":
            words.append("ap")
            i += 1
            continue
        if tok in ROMAN and words:
            lvl = str(ROMAN[tok])
            levels.add(lvl)
            words.append(lvl)
        elif tok[0].isdigit():
            levels.add(tok)
            words.append(tok)
        elif tok in ABBREVS:
            words.extend(ABBREVS[tok].split())
        else:
            words.append(tok)
    return words, periods, levels


def last_name(teacher: str) -> list[str]:
    is_name = lambda t: not t[0].isdigit() and t not in HONORIFICS
    if "," in teacher:
        tokens = [t for t in tokenize(teacher.split(",", 1)[0]) if is_name(t)]
    else:
        filtered = [t for t in tokenize(teacher) if is_name(t)]
        tokens = [filtered[-1]] if filtered else []
    if all(len(t) < 2 for t in tokens):
        return []
    return tokens


def normalize_room(room: str | None) -> str:
    if not room:
        return ""
    return "".join(t for t in tokenize(room) if t not in {"room", "rm"})


def score_course_pair(
    sv_name: str,
    sv_period: str | None,
    sv_teacher: str | None,
    sv_room: str | None,
    gc_name: str,
    gc_room: str | None,
) -> tuple[float, bool, list[str]]:
    sv_words, _, sv_levels = parse_course_name(sv_name)
    gc_words, gc_periods, gc_levels = parse_course_name(gc_name)
    reasons: list[str] = []

    surname = last_name(sv_teacher or "")
    sv_raw = tokenize(sv_name)
    gc_raw = tokenize(gc_name)
    teacher_match = (
        bool(surname)
        and all(t in gc_raw for t in surname)
        and not any(t in sv_raw for t in surname)
    )

    name_sim = similarity(sv_words, gc_words)
    if teacher_match:
        without_teacher = [w for w in gc_words if w not in surname]
        name_sim = max(name_sim, similarity(sv_words, without_teacher))

    if name_sim >= 0.999:
        reasons.append("Course names match")
    elif name_sim >= 0.5:
        reasons.append("Similar course names")

    score = NAME_WEIGHT * name_sim
    auto_eligible = True

    period_num = next(
        (int(t) for t in tokenize(sv_period or "") if t.isdigit() and len(t) <= 2),
        None,
    )
    if period_num is not None and gc_periods:
        if period_num in gc_periods:
            reasons.append("Same period")
            score += SAME_PERIOD_BOOST
        else:
            reasons.append("Different period")
            score -= PERIOD_CONFLICT_PENALTY
            auto_eligible = False

    if teacher_match:
        reasons.append("Teacher name match")
        score += TEACHER_BOOST

    r1, r2 = normalize_room(sv_room), normalize_room(gc_room)
    if r1 and r1 == r2:
        reasons.append("Same room")
        score += ROOM_BOOST

    if sv_levels and gc_levels and sv_levels.isdisjoint(gc_levels):
        reasons.append("Different course level")
        score -= LEVEL_CONFLICT_PENALTY
        auto_eligible = False

    if not auto_eligible:
        score = min(score, MAX_UNSAFE_SCORE)

    return max(0.0, min(MAX_FUZZY_SCORE, score)), auto_eligible, reasons
```
