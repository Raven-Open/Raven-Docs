# Grade calculations

StudentVUE's official grade is always authoritative. Raven uses its own grade calculator—matching Synergy's calculation rules—for **what-if (hypothetical) mode**, the **Grade Trend chart**, and the **target-grade solver**.

## 1. Assignment scoring rules

- **Excused** and **not-for-grading** assignments are excluded.
- **Missing, unscored** assignments count as **`0`**.
- **Ungraded** assignments (no score, not missing, or display words like `"Not Graded"`, `"Exempt"`, `"N/A"`) are excluded.
- **Late penalty:** `penalty_pct` reduces the calculated percentage score by `(100 - penalty_pct) / 100`.
- **Extra credit:** uses `weight` as its point basis (falling back to `points_possible` when `weight` is absent or non-positive) and adds **`0`** to the denominator. For normal assignments, `weight` is *not* a multiplier.

## 2. Dropped lowest scores

Inside each category with `drop_scores > 0`:

- Only regular, counted assignments (not extra credit, not excused, not not-for-grading) can be dropped.
- Assignments are sorted lowest-first by calculated percentage (`calc_value`).
- **Tie-breakers:** larger `points_possible` first, then earlier `due_date`, then lower assignment ID.
- The first `drop_scores` eligible assignments are marked `dropped`.

## 3. Weighted vs. unweighted totals

Only categories with at least one counted assignment participate (`active_weights`):

- **Weighted mode:**

$$
G = \frac{\sum_{i} w_i \, p_i}{\sum_{i} w_i}
$$

  where $w_i$ is the active category weight and $p_i$ is that category's percentage. *(Synergy quirk: an extra-credit-only category with `points_earned > 0` and `points_possible == 0` contributes a flat `100`.)*

- **Unweighted mode:**

$$
G = \frac{\sum_j e_j}{\sum_j m_j} \times 100\%
$$

  where $e_j$ is points earned and $m_j$ is points possible across all counted assignments.

### Rounding

- When `percentage_rounding_on` is `true`, percentages are rounded to `percentage_rounding_places` decimal places (standard half-away-from-zero `toFixed` semantics).
- When `false`, they are truncated to `percentage_rounding_places` decimal places.

### Letter grades (fallback scale)

When a class provides its own mark scale, Raven uses it. Otherwise it falls back to:

`A >= 93`, `A- >= 90`, `B+ >= 87`, `B >= 83`, `B- >= 80`, `C+ >= 77`, `C >= 73`, `C- >= 70`, `D+ >= 67`, `D >= 63`, `D- >= 60`, `F < 60`.

## 4. Official-grade mismatch check

Raven compares StudentVUE's official percent against **both** the rounded and unrounded calculated percent using:

```text
MISMATCH_TOLERANCE_PCT = 0.05
```

If both exist and the official percent is within **`0.05`** percentage points of either one, they agree. A mismatch is flagged when:

$$
\left|G_{\text{calc}} - G_{\text{official}}\right| > 0.05\%
$$

for both the rounded and unrounded calculated values. Otherwise:

- What-if mode labels itself **Estimate** and shows a quiet notice that StudentVUE's math differs.
- The Grade Trend chart labels itself **Estimate** and omits the computed latest value.
- The target-grade solver returns **`uncertain`** with no number.

## 5. Assignment-date cumulative trend

Raven does not store grade history snapshots. Instead, your device builds the **Grade Trend** curve directly from your current assignments sorted by `due_date` (falling back to `assigned_date`), recalculating the running class grade after each date group using the exact same rules above.

## 6. Target-grade solver (`"What do I need?"`)

To find the minimum score needed on an assignment (existing or hypothetical) to reach a target percent:

1. If the baseline grade check has a `mismatch`, return **`uncertain`**.
2. Search scores from **`0.00`** to **`max_points`** in **`0.01`-point** steps.
3. Because drop rules can cause the grade to dip slightly as a score rises, Raven identifies drop-boundary intervals where the dropped set can change and binary-searches for the lowest score $s^* \in [0, m]$ (in `0.01`-point steps) from which **every higher score up to full points** reaches the target $G_{\text{target}}$:

$$
s^* = \min \left\{ s \in [0, m] \;\middle|\; \forall s' \in [s, m],\; G(s') \ge G_{\text{target}} \right\}
$$

4. Returns one of: **`reached`** (even 0 works), **`needed`** (`required_points` & `required_percent`), **`impossible`** (even full points fall short), **`uncertain`**, or **`unavailable`**.

## Reference snippet

```python
from dataclasses import dataclass
from decimal import Decimal, ROUND_HALF_UP
import math

MISMATCH_TOLERANCE_PCT = 0.05


@dataclass(frozen=True)
class Assignment:
    id: int
    category_id: int
    earned: float | None
    possible: float
    is_missing: bool = False
    is_excused: bool = False
    is_for_grading: bool = True
    is_extra_credit: bool = False
    weight: float = 0.0
    penalty_pct: float = 0.0
    due_date: str | None = None


@dataclass(frozen=True)
class Category:
    id: int
    weight: float
    drop_scores: int = 0


def round_pct(value: float, places: int = 2, rounding_on: bool = True) -> float:
    if rounding_on:
        q = Decimal(10) ** (-places)
        return float(Decimal(str(value)).quantize(q, rounding=ROUND_HALF_UP))
    factor = 10 ** places
    return math.trunc(value * factor) / factor


def area_percentage(points: float, possible: float, weight: float) -> float:
    if possible == 0 and points == 0:
        return 0.0
    if possible == 0:
        return 100.0  # Synergy extra-credit-only category quirk
    return (points / possible) * weight


def calculate_grade(
    categories: list[Category],
    assignments: list[Assignment],
    is_weighting_on: bool = True,
    rounding_on: bool = True,
    rounding_places: int = 2,
) -> float | None:
    items = []
    for a in assignments:
        scored = a.earned is not None or a.is_missing
        raw_score = a.earned if a.earned is not None else (0.0 if a.is_missing else None)
        if raw_score is None or not a.is_for_grading or a.is_excused:
            continue
        basis = (a.weight if a.weight > 0 else a.possible) if a.is_extra_credit else a.possible
        calc_val = (raw_score / basis * 100.0) if basis > 0 else 0.0
        if a.penalty_pct > 0:
            calc_val *= (100.0 - a.penalty_pct) / 100.0
        points = basis * (calc_val / 100.0) if calc_val > 0 else 0.0
        possible = 0.0 if a.is_extra_credit else a.possible
        if (points > 0 if a.is_extra_credit else possible > 0):
            items.append([a, calc_val, points, possible, False])

    # Drop lowest regular counted scores per category.
    for cat in categories:
        if cat.drop_scores <= 0:
            continue
        elig = [
            it for it in items
            if it[0].category_id == cat.id and not it[0].is_extra_credit and it[1] >= 0
        ]
        elig.sort(key=lambda it: (it[1], -it[3], it[0].due_date or "", it[0].id))
        for it in elig[: cat.drop_scores]:
            it[4] = True

    total_earned = 0.0
    total_possible = 0.0
    total_weighted = 0.0
    total_weight = 0.0

    for cat in categories:
        cat_items = [it for it in items if it[0].category_id == cat.id and not it[4]]
        if not cat_items:
            continue
        pts = sum(it[2] for it in cat_items)
        poss = sum(it[3] for it in cat_items)
        total_earned += pts
        total_possible += poss
        total_weighted += area_percentage(pts, poss, cat.weight)
        total_weight += cat.weight

    if total_possible == 0:
        return None
    if is_weighting_on:
        raw = (total_weighted / total_weight) * 100.0 if total_weight > 0 else 0.0
    else:
        raw = (total_earned / total_possible) * 100.0
    return round_pct(raw, rounding_places, rounding_on)


def check_official_mismatch(
    official: float | None,
    rounded: float | None,
    raw: float | None = None,
) -> bool:
    if official is None and rounded is None:
        return False
    if official is None or rounded is None:
        return True
    unrounded = rounded if raw is None else raw
    agrees = (
        abs(rounded - official) <= MISMATCH_TOLERANCE_PCT + 1e-9
        or abs(unrounded - official) <= MISMATCH_TOLERANCE_PCT + 1e-9
    )
    return not agrees
```
