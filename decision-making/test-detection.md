# Test detection

Raven highlights upcoming tests, quizzes, exams, midterms, and finals on **Today** and **Week ahead** so big days stand out early.

## 1. Two signals Raven checks

### Signal A: StudentVUE category (strongest)
If a StudentVUE assignment sits in a **Test / Quiz** category, Raven treats that as a very reliable signal. It starts with a strong prior (`alpha = 7.0, beta = 0.5`, **93.3%** starting confidence).

### Signal B: Title keywords (heuristic)
For items without a Test/Quiz category (including Google Classroom–only items), Raven checks the title using two regular expressions:

- **Must match** an assessment word:
  `/\b(test|exam|midterm|final|quiz|assessment)\b/i`
- **Excluded** if it looks like prep, homework, or review:
  `/\b(hw|homework|practice|worksheet|ws|study\s*guide|prep|packet|pre-?lab|corrections?|re-?do|extra\s*credit|syllabus|warm-?up|outline|sample)\b|\b(test|exam|midterm|final|quiz|assessment)\s+(review|notes)\b/i`

  The excluded terms are `hw`, `homework`, `practice`, `worksheet`, `ws`, `study guide`, `prep`, `packet`, `pre-lab` / `prelab`, `correction` / `corrections`, `redo` / `re-do`, `extra credit`, `syllabus`, `warmup` / `warm-up`, `outline`, `sample`, plus `(test|exam|midterm|final|quiz|assessment) (review|notes)`.

So `"Chapter 4 Test"` matches, while `"Test Review"`, `"Quiz Corrections"`, and `"Final Study Guide"` do not. Title guesses start with a moderate prior (`alpha = 4.0, beta = 0.5`, **88.9%** starting confidence).

### Unflagged assignments
If neither signal matches, an assignment starts as *not a test* with prior `alpha = 0.5, beta = 3.0` (**14.3%** starting confidence). Students can still switch it to **Test** manually inside the Grades drawer—each manual switch counts as a community vote (`+1` for `Test`, `-1` for `Assignment`).

For an unflagged item to be promoted automatically for other students, it must have at least one upvote, reach at least `0.50` confidence (which takes at least **3 upvotes with 0 downvotes** given prior `(0.5, 3.0)`), and pass the student's bucket check:

$$
u > 0 \land c \ge 0.50 \land B < P_{\text{show}}(c, d)
$$

## 2. Community voting & probabilistic suppression

All three cases share the prior pairs $(\alpha_0, \beta_0) \in \{(7.0, 0.5),\, (4.0, 0.5),\, (0.5, 3.0)\}$ and use the [shared Beta posterior and smooth A/B curve](README.md#community-feedback--gradual-suppression). For test visibility and promotion, rejections below the threshold (`MIN_COMMUNITY_REJECTIONS = 3`) are ignored ($d_{\text{eff}} = 0$) so 1–2 rejections cannot demote a detected or community-promoted unflagged test either:

$$
d_{\text{eff}} = \begin{cases} 0 & \text{if } d < 3 \\ d & \text{if } d \ge 3 \end{cases}
$$

$$
c = \frac{\alpha_0 + u}{\alpha_0 + \beta_0 + u + d_{\text{eff}}}
$$

$$
P_{\text{show}}(c, d) = \begin{cases} 1 & \text{if } d < 3 \\ \operatorname{clamp}\!\left(\dfrac{1}{1 + e^{-9(c - 0.52)}},\; 0.02,\; 1\right) & \text{if } d \ge 3 \end{cases}
$$

Suppression of a detected test only begins once $d \ge 3$ (`MIN_COMMUNITY_REJECTIONS = 3`); the first 2 rejections make no change for other students. Your own vote always wins for your account: marking an item as a test shows the `Test` badge for you; marking it as not a test hides it for you.

## 3. When the popup flips from `"Not a test?"` to `"Is this a test?"`

When you tap a `Test` pill on Today:

The modal asks **`"Is this a test?"`** (with **Yes** `+1` / **No** `-1` buttons) when

$$c \le 0.65 \;\land\; (\lnot\,\text{base} \;\lor\; d \ge 3)$$

where $\text{base}$ is whether the item is flagged as a test by its StudentVUE category or title heuristic. Otherwise it asks **`"Not a test?"`** (letting you dismiss a false positive).

- Items flagged as tests by default flip only once $d \ge 3$ and $c \le 0.65$; the first 2 rejections never flip it for other students.
- Unflagged items that the community promoted to tests ($c \le 0.65$) always use `"Is this a test?"`, since there is no default call to dismiss.

## Reference snippet

```python
import math
import re
from dataclasses import dataclass

ASSESSMENT_RE = re.compile(r"\b(test|exam|midterm|final|quiz|assessment)\b", re.IGNORECASE)
NOT_ASSESSMENT_RE = re.compile(
    r"\b(hw|homework|practice|worksheet|ws|study\s*guide|prep|packet|pre-?lab|corrections?|re-?do|extra\s*credit|syllabus|warm-?up|outline|sample)\b"
    r"|\b(test|exam|midterm|final|quiz|assessment)\s+(review|notes)\b",
    re.IGNORECASE,
)

MODAL_FLIP_THRESHOLD = 0.65
MIN_COMMUNITY_REJECTIONS = 3


@dataclass(frozen=True)
class TestDecision:
    is_test: bool
    confidence: float
    show_probability: float
    modal_mode: str  # "not_a_test" or "ask_is_test"


def is_assessment_title(title: str) -> bool:
    if NOT_ASSESSMENT_RE.search(title):
        return False
    return bool(ASSESSMENT_RE.search(title))


def prior_for(category_is_test: bool, title: str) -> tuple[float, float]:
    if category_is_test:
        return (7.0, 0.5)
    if is_assessment_title(title):
        return (4.0, 0.5)
    return (0.5, 3.0)


def evaluate_test_signal(
    title: str,
    category_is_test: bool,
    up: int,
    down: int,
    user_vote: int | None = None,
    bucket: float = 0.5,
) -> TestDecision:
    alpha, beta = prior_for(category_is_test, title)
    effective_down = 0 if down < MIN_COMMUNITY_REJECTIONS else down
    confidence = (alpha + up) / (alpha + beta + up + effective_down)
    if down < MIN_COMMUNITY_REJECTIONS:
        prob = 1.0
    else:
        raw = 1.0 / (1.0 + math.exp(-9.0 * (confidence - 0.52)))
        prob = max(0.02, min(1.0, raw))

    base_is_test = category_is_test or is_assessment_title(title)
    if user_vote == 1:
        is_test = True
    elif user_vote == -1:
        is_test = False
    elif base_is_test:
        is_test = bucket < prob
    else:
        # Unflagged items need at least 1 upvote and >= 0.50 confidence
        # (3 upvotes with 0 downvotes for the (0.5, 3.0) prior).
        is_test = up > 0 and confidence >= 0.50 and bucket < prob

    flip_to_ask = confidence <= MODAL_FLIP_THRESHOLD and (
        not base_is_test or down >= MIN_COMMUNITY_REJECTIONS
    )
    modal_mode = "ask_is_test" if flip_to_ask else "not_a_test"
    return TestDecision(
        is_test=is_test,
        confidence=confidence,
        show_probability=prob,
        modal_mode=modal_mode,
    )
```
