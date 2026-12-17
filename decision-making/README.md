# How Raven makes automatic decisions

Raven automates a few everyday chores so you spend less time sorting lists: matching StudentVUE classes and assignments to Google Classroom, spotting upcoming tests, and calculating what-if grades.

Every decision follows two rules:

1. **No black boxes.** Each page in this folder explains the exact factors, weights, cutoffs, and rules Raven uses, along with a short, readable Python version of the logic.
2. **You always have the final say.** Whenever a guess is uncertain, Raven asks instead of silently guessing—and if you override a call, your choice wins for your account every time.

## Pages in this folder

- [Course matching](course-matching.md): how StudentVUE classes are linked to Google Classroom classes.
- [Assignment matching](assignment-matching.md): how assignments inside linked classes are paired so nothing shows up twice.
- [Test detection](test-detection.md): how Raven flags quizzes, tests, exams, midterms, and finals—and when it asks `"Is this a test?"`.
- [Grade calculations](grade-calculations.md): weighted vs. unweighted math, dropped scores, extra credit, mismatch checks, and the target-grade solver.

## Community feedback & gradual suppression

When several students use the same school's courses and assignments, Raven can learn from simple yes/no feedback—like marking a false-positive `Test` pill as not a test, confirming a course link, or rejecting a bad assignment match. For a course or assignment match (prior $\alpha_0 = 3.5, \beta_0 = 0.5$), a single rejection would lower confidence to $3.5 / 5.0 = 0.70$ (below the `0.75` auto-link demotion cutoff), but community effects only begin once **3 or more students** have rejected the same thing. The first 2 students' rejections affect only themselves. No single student (or pair) can hide a suggestion for everyone or lock out overrides, and anything a student saved or manually approved always stays, regardless of community votes.

### How confidence is calculated

Every automatic decision starts with a **prior** (how strongly Raven trusts that kind of signal before any student votes). Student votes are then folded in using a Beta posterior average:

$$
c = \frac{\alpha_0 + u}{\alpha_0 + \beta_0 + u + d}
$$

where $u$ is the confirmation (upvote) count and $d$ is the rejection (downvote) count.

| Signal type | `alpha` | `beta` | Starting confidence |
|---|---:|---:|---:|
| StudentVUE Test/Quiz category | 7.0 | 0.5 | 93.3% |
| Title keyword test guess | 4.0 | 0.5 | 88.9% |
| Course or assignment match | 3.5 | 0.5 | 87.5% |
| Unflagged assignment (user claims it *is* a test) | 0.5 | 3.0 | 14.3% |

Because strong signals start with a higher `alpha`, it takes more downvotes to overturn a real `Test` category than to overturn a weak keyword guess. And for an unflagged assignment, a single upvote moves confidence from 14.3% to 33.3%—not enough to spam the whole school.

### Non-linear suppression (smooth A/B rollout)

Instead of a harsh cliff where one extra vote suddenly hides something for everyone, Raven turns confidence into a **show probability** with a smooth S-curve:

- If $d < 3$ (the first 2 rejections), the show probability is always **`1.0`** (100%): zero demotion or suppression for other students. The first 2 students' rejections affect only themselves. Manual dropdown ranking stays responsive to every rejection right away, whereas hiding or demoting suggestions (and demoting community-promoted tests) waits for $d \ge 3$.
- From $d \ge 3$ (`MIN_COMMUNITY_REJECTIONS = 3`) the S-curve applies:

$$
P_{\text{show}}(c, d) = \begin{cases} 1 & \text{if } d < 3 \\ \operatorname{clamp}\!\left(\dfrac{1}{1 + e^{-9(c - 0.52)}},\; 0.02,\; 1\right) & \text{if } d \ge 3 \end{cases}
$$

Each student gets a **deterministic bucket** $B \in [0, 1)$ computed from the SHA-256 hash of their raw 16-byte account UUID, the feedback kind, and the item's stable key. Taking the first 8 digest bytes as a big-endian 64-bit integer $H_{64}$ and keeping the top 53 bits gives an exact IEEE-754 float strictly below 1:

$$
B = \frac{\lfloor H_{64} / 2^{11} \rfloor}{2^{53}} \in [0, 1)
$$

The item is shown by default when $B < P_{\text{show}}(c, d)$.

That gives two useful properties:

- A contested call gradually fades out for a growing share of students rather than flickering on and off.
- Strong consensus drives the show probability smoothly down toward `0.02` (2%), effectively suppressing bad calls into oblivion.

Your own vote always overrides the community default: voting `+1` always shows it for you, and voting `-1` always hides it for you. A link or match you saved or manually approved is never altered by community votes.

### Reference snippet

```python
import hashlib
import math
import uuid
from dataclasses import dataclass


@dataclass(frozen=True)
class Prior:
    alpha: float
    beta: float


MIN_COMMUNITY_REJECTIONS = 3

PRIORS = {
    "sv_test_category": Prior(alpha=7.0, beta=0.5),
    "title_heuristic": Prior(alpha=4.0, beta=0.5),
    "match": Prior(alpha=3.5, beta=0.5),
    "unflagged": Prior(alpha=0.5, beta=3.0),
}


def posterior_confidence(prior: Prior, up: int, down: int) -> float:
    return (prior.alpha + up) / (prior.beta + prior.alpha + up + down)


def show_probability(confidence: float, down: int) -> float:
    if down < MIN_COMMUNITY_REJECTIONS:
        return 1.0
    raw = 1.0 / (1.0 + math.exp(-9.0 * (confidence - 0.52)))
    return max(0.02, min(1.0, raw))


def student_bucket(student_id: str, kind: str, subject_key: str) -> float:
    user_bytes = uuid.UUID(student_id).bytes
    digest = hashlib.sha256(
        user_bytes + f"|{kind}|{subject_key}".encode("utf-8")
    ).digest()
    # Use the top 53 bits so the result is exact in float64 and strictly below 1.
    value = int.from_bytes(digest[:8], "big")
    return (value >> 11) / float(1 << 53)


def should_show(
    user_id: str,
    kind: str,
    subject_key: str,
    prior: Prior,
    up: int,
    down: int,
    user_vote: int | None = None,
) -> tuple[bool, float, float]:
    """Returns (show, confidence, probability)."""
    confidence = posterior_confidence(prior, up, down)
    prob = show_probability(confidence, down)
    if user_vote == 1:
        return True, confidence, prob
    if user_vote == -1:
        return False, confidence, prob
    bucket = student_bucket(user_id, kind, subject_key)
    return bucket < prob, confidence, prob
```
