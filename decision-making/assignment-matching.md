# Assignment matching

Inside each linked StudentVUE/Classroom course pair, Raven tries to match StudentVUE assignments with Google Classroom coursework so the same assignment appears once instead of twice on Today, Due, and Classwork.

Classroom **Materials** are never matched. Already-linked or rejected pairs are skipped.

## 1. Exact link check

If StudentVUE provides a Google Classroom assignment URL or ID that matches a Classroom item, Raven pairs them immediately with a score of **`1.0`**, regardless of differences in title, numbers, or points.

## 2. Hard block on conflicting structural numbers

Before scoring a fuzzy pair, Raven extracts structural numbers from both titles—labels like `HW 3.1`, `Ch. 4`, `Lab 2B`, `Part II`, `pp. 12-15`, or `Unit 3`.

- **Ignored numbers:** calendar dates (`10/14`, `2026-10-14`, `Oct 14`), school years (`2024`–`2035`), times (`11:59pm`), point values (`20 pts`, `50 points`), decades (`1920s`), and the pronoun `I`.
- **Conflict rule:** numbers are compared per label (so `Unit 3 HW 1` does not conflict with `HW 1`). If the same label has different numbers (for example, `HW 3.1` vs `HW 3.2`, or `Part I` vs `Part II`), the pair is **dropped completely**—not even shown as a close call.
- A title with no structural numbers never conflicts.

## 3. Title normalization & scoring factors

Titles are lowercased, leading zeros are stripped, Roman numerals after labels (`part`, `unit`, `chapter`, `lab`, `act`, `section`) become digits (`Part II` → `part 2`), and common abbreviations expand (`hw` → `homework`, `ws` → `worksheet`, `ch`/`chap` → `chapter`, `sec` → `section`, `pg`/`pp`/`pgs` → `page`, `qz` → `quiz`, `prac` → `practice`, `prob`/`probs` → `problem`, `rev` → `review`, `vocab` → `vocabulary`, `proj` → `project`, `asg`/`assign` → `assignment`, `pt` → `part`, `ex` → `exercise`, `rdg` → `reading`).

| Factor | Weight / Adjustment | Notes |
|---|---:|---|
| Title similarity | `0.80 * similarity` | `0.6 * token_dice + 0.4 * bigram_dice` |
| Contained title boost | **`+0.10`** | Every word of the shorter title appears in the longer one (needs `>= 2` words; ignores single words like `"Quiz"`) |
| Shared structural number | **`+0.12`** | Both titles share a number and none conflict |
| Same due date | **`+0.15`** | `0` days apart |
| Due dates 1 day apart | **`+0.10`** | `abs(diff) == 1` |
| Due dates 2–3 days apart | **`+0.04`** | `2 <= abs(diff) <= 3` |
| Due dates far apart | **`-0.22`** | `abs(diff) > 14` days |
| Same points | **`+0.12`** | Within `0.01` points (positive points only) |
| Different points | **`-(0.05 + 0.25 * (1 - min/max))`** | **Skipped if Classroom says `100`**, because 100 is Classroom's default |
| StudentVUE test | **`-0.25`** | The StudentVUE item is a test: its title reads like one or it sits in a Test/Quiz-style category ([test detection](test-detection.md)). Teachers rarely post tests in Classroom, but they do post the practice for one (`AP Classroom - Unit 7 Kinetics` vs `TEST - Unit 7 - Kinetics`) |

Reported fuzzy scores are clamped to **`[0.0, 0.99]`**:

$$
S_{\text{assign}} = \operatorname{clamp}\!\left(0.80 \, s_{\text{title}} + \delta_{\text{contained}} + \delta_{\text{number}} + \delta_{\text{due}} + \delta_{\text{points}} + \delta_{\text{test}},\; 0.0,\; 0.99\right)
$$

## 4. Thresholds & one-to-one selection

Assignment thresholds are slightly looser than course matching because items are already scoped to one linked class pair and conflicting numbers are hard-blocked:

| Rule | Value |
|---|---:|
| Auto-link minimum score | **`0.62`** |
| Close-call minimum score | **`0.42`** |
| Required lead over any rival pair (`winner_margin`) | **`0.06`** |

Selection is greedy and one-to-one (best score first). A candidate auto-links only when $S \ge 0.62$ and it leads every competing pair by at least the tie-break margin:

$$
S_1 - S_2 \ge 0.06
$$

Pairs with $0.42 \le S < 0.62$ (or contested pairs above `0.42`) become **close calls**.

## 5. Community feedback

Like course matching, manual links record a community upvote (`+1`) and rejections/unlinks record a downvote (`-1`) using the [shared Beta posterior](README.md#community-feedback--gradual-suppression) ($\alpha_0 = 3.5, \beta_0 = 0.5$, starting confidence $p_0 = 0.875$). Once at least **3 students** have rejected a pair ($d \ge 3$), contested auto-links below **`0.75`** confidence are demoted to close calls and rejected suggestions are probabilistically suppressed; the first 2 rejections make no change for other students. A link you saved or confirmed is never altered by community votes.

### Confidence-ranked manual dropdowns

When you open the manual link picker, every unlinked pair is scored by the matching heuristic and smoothly adjusted by community confirmations/rejections, then sorted highest-confidence first so the most likely match sits at the top:

$$
S_{\text{rank}} = S_{\text{assign}} \cdot \operatorname{clamp}\!\left(0.2 + 0.8 \cdot \frac{c}{p_0},\; 0.2,\; 1.15\right)
$$

## Reference snippet

```python
from datetime import date
import re
from collections import Counter

TITLE_WEIGHT = 0.80
CONTAINED_BOOST = 0.10
CONTAINED_MIN_WORDS = 2
SHARED_NUMBER_BONUS = 0.12

SAME_DAY_BOOST = 0.15
ONE_DAY_BOOST = 0.10
FEW_DAYS_BOOST = 0.04
FAR_APART_DAYS = 14
FAR_APART_PENALTY = 0.22

SAME_POINTS_BOOST = 0.12
POINTS_TOLERANCE = 0.01
CLASSROOM_DEFAULT_POINTS = 100.0
POINTS_BASE_PENALTY = 0.05
POINTS_RATIO_PENALTY = 0.25
TEST_PENALTY = 0.25

AUTO_THRESHOLD = 0.62
CLOSE_THRESHOLD = 0.42
WINNER_MARGIN = 0.06
MAX_FUZZY_SCORE = 0.99

ABBREVS = {
    "hw": "homework", "ws": "worksheet", "worksheets": "worksheet",
    "ch": "chapter", "chap": "chapter", "chapters": "chapter",
    "sec": "section", "sections": "section",
    "pg": "page", "pp": "page", "pgs": "page", "pages": "page",
    "qz": "quiz", "prac": "practice", "prob": "problem",
    "probs": "problem", "problems": "problem", "rev": "review",
    "vocab": "vocabulary", "proj": "project", "asg": "assignment",
    "assign": "assignment", "pt": "part", "ex": "exercise", "rdg": "reading",
}

ROMAN_LABELS = {"part", "unit", "chapter", "lab", "act", "section"}
ROMAN = {r: str(i + 1) for i, r in enumerate(["i", "ii", "iii", "iv", "v", "vi", "vii", "viii", "ix", "x"])}


def tokenize(text: str) -> list[str]:
    cleaned = text.replace("'", "").replace("\u2019", "").lower()
    out = []
    for tok in re.findall(r"\d+(?:\.\d+)?|[a-z]+", cleaned):
        if tok[0].isdigit():
            if "." in tok:
                w, r = tok.split(".", 1)
                out.append(f"{w.lstrip('0') or '0'}.{r}")
            else:
                out.append(tok.lstrip("0") or "0")
        else:
            out.append(tok)
    return out


def normalize_title(title: str) -> list[str]:
    words: list[str] = []
    for tok in tokenize(title):
        after_label = bool(words) and words[-1] in ROMAN_LABELS
        if after_label and tok in ROMAN:
            words.append(ROMAN[tok])
        elif tok[0].isdigit():
            words.append(tok)
        else:
            words.append(ABBREVS.get(tok, tok))
    return words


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
        shared = sum(min(c, bb[k]) for k, c in ba.items())
        bigram_dice = 2.0 * shared / total
    return 0.6 * token_dice + 0.4 * bigram_dice


def one_contains_other(a: list[str], b: list[str]) -> bool:
    short, long = (a, b) if len(a) <= len(b) else (b, a)
    return len(short) >= CONTAINED_MIN_WORDS and all(w in long for w in short)


def parse_day(raw: str | None) -> date | None:
    if not raw or len(raw.strip()) < 10:
        return None
    try:
        return date.fromisoformat(raw.strip()[:10])
    except ValueError:
        return None


def score_assignment_pair(
    sv_name: str,
    sv_due: str | None,
    sv_points: float | None,
    gc_title: str,
    gc_due: str | None,
    gc_points: float | None,
    shared_number: bool = False,
    conflicting_number: bool = False,
    sv_is_test: bool = False,
) -> float | None:
    """Returns None when structural numbers conflict, else score in [0.0, 0.99]."""
    if conflicting_number:
        return None

    left = normalize_title(sv_name)
    right = normalize_title(gc_title)
    title_sim = similarity(left, right)
    score = TITLE_WEIGHT * title_sim

    if title_sim < 0.999 and one_contains_other(left, right):
        score += CONTAINED_BOOST

    if shared_number:
        score += SHARED_NUMBER_BONUS

    d1, d2 = parse_day(sv_due), parse_day(gc_due)
    if d1 and d2:
        diff = abs((d1 - d2).days)
        if diff == 0:
            score += SAME_DAY_BOOST
        elif diff == 1:
            score += ONE_DAY_BOOST
        elif 2 <= diff <= 3:
            score += FEW_DAYS_BOOST
        elif diff > FAR_APART_DAYS:
            score -= FAR_APART_PENALTY

    if sv_points and sv_points > 0 and gc_points and gc_points > 0:
        if abs(sv_points - gc_points) <= POINTS_TOLERANCE:
            score += SAME_POINTS_BOOST
        elif abs(gc_points - CLASSROOM_DEFAULT_POINTS) > POINTS_TOLERANCE:
            score -= POINTS_BASE_PENALTY + POINTS_RATIO_PENALTY * (
                1.0 - min(sv_points, gc_points) / max(sv_points, gc_points)
            )

    if sv_is_test:
        score -= TEST_PENALTY

    return max(0.0, min(MAX_FUZZY_SCORE, score))


def select_one_to_one(candidates: list[tuple[str, str, float]]) -> tuple[list, list]:
    """Greedy one-to-one selection returning (auto_links, close_calls)."""
    kept = [c for c in candidates if c[2] >= CLOSE_THRESHOLD - 1e-9]
    kept.sort(key=lambda c: (-c[2], c[0], c[1]))
    taken_left: set[str] = set()
    taken_right: set[str] = set()
    auto, close = [], []
    is_auto = [False] * len(kept)

    for i, (left, right, score) in enumerate(kept):
        if score < AUTO_THRESHOLD - 1e-9 or left in taken_left or right in taken_right:
            continue
        contested = any(
            j != i
            and (r_left == left or r_right == right)
            and r_left not in taken_left
            and r_right not in taken_right
            and (score - r_score) < WINNER_MARGIN - 1e-9
            for j, (r_left, r_right, r_score) in enumerate(kept)
        )
        if not contested:
            is_auto[i] = True
            taken_left.add(left)
            taken_right.add(right)

    for cand, linked in zip(kept, is_auto):
        left, right, score = cand
        if linked:
            auto.append((left, right, min(MAX_FUZZY_SCORE, max(0.0, score))))
        elif left not in taken_left and right not in taken_right:
            close.append((left, right, min(MAX_FUZZY_SCORE, max(0.0, score))))
    return auto, close
```
