# Grade calculations

StudentVUE's official grade is always authoritative. Raven uses its own grade calculator—matching Synergy's calculation rules—for **what-if (hypothetical) mode**, the **Grade Trend chart**, and the **target-grade solver**.

## 1. Assignment scoring

### Score recognition

A score string is recognized if either:

- JavaScript-style `parseFloat` reads a leading number (for example, `"85"`, `"85%"`, `"17 / 20"`, `"8.5 out of 10"`), or
- for a rubric/custom score type, the string matches one of that score type's defined labels (for example, `"M"` → `3`).

Display words such as `"Not Graded"`, `"Exempt"`, `"Excused"`, `"N/A"`, or blank text are treated as **ungraded**, never `0`. An unscored assignment marked **missing** is treated as a score of **`0`**.

### Percentage value (`calc_value`) and late penalty

Each scored assignment $j$ is first converted to a 0–100+ percentage value $v_{j,\text{raw}}$ according to its score type:

$$
v_{j,\text{raw}} = \begin{cases}
s_j & \text{percentage score type} \\
\dfrac{s_j}{m_{j,\max}} \times 100 & \text{raw score type, } m_{j,\max} > 0 \\
\dfrac{d(s_j)}{M_{\text{type}}} \times 100 & \text{rubric/custom score type, } m_{j,\max} > 0 \\
0 & \text{otherwise}
\end{cases}
$$

where $s_j$ is the parsed score, $m_{j,\max}$ is the assignment's `max_value` (which can differ from `points_possible` on scaled assignments), $d(s_j)$ is the rubric label's numeric value (falling back to the parsed number if numeric, or `0`), and $M_{\text{type}}$ is the score type's maximum.

If a late penalty $\text{pen}_j \in (0, 100]$ (percent) applies, it multiplies $v_{j,\text{raw}}$:

$$
v_j = v_{j,\text{raw}} \cdot \frac{100 - \text{pen}_j}{100}
$$

### Points earned, point basis, and denominator

Each assignment has a point basis $b_j$:

$$
b_j = \begin{cases}
\text{weight}_j & \text{if extra credit and } \text{weight}_j > 0 \\
m_j & \text{otherwise}
\end{cases}
$$

where $m_j$ is `points_possible`. For regular assignments, `weight` is *not* a multiplier. (In hypothetical mode, if a student enters extra credit with no stated `weight` or `points_possible`, the typed score itself is used as $b_j$.)

Earned points $e_j$ and denominator points $d_j$ are then:

$$
e_j = \begin{cases}
b_j \cdot \dfrac{v_j}{100} & \text{if } v_j > 0 \\
0 & \text{otherwise}
\end{cases}
\qquad
d_j = \begin{cases}
0 & \text{if extra credit} \\
m_j & \text{otherwise}
\end{cases}
$$

### Counting eligibility and status

An assignment affects the grade (`affects = true`) if and only if all of the following hold:

1. `is_for_grading` is `true`,
2. `is_excused` is `false`,
3. the assignment is scored (recognized score or missing-as-zero), and
4. $e_j > 0$ (for extra credit) or $d_j > 0$ (for regular assignments).

Every assignment ends with one status, checked in order: `not_for_grading`, `excused`, `ungraded`, `dropped`, `counted`, or `no_points` (for example, a scored `0`-point regular item or `0`-point extra credit).

## 2. Dropped lowest scores

For each category $c$ with $k_c = \text{drop\_scores}_c > 0$:

- Only regular, counted assignments in category $c$ (not extra credit, not excused, not `not_for_grading`, with $v_j \ge 0$) are eligible to be dropped. Missing `0`s *are* eligible.
- Eligible assignments are sorted ascending by the tuple:

$$
\left(v_j,\; -d_j,\; \text{due\_date}_j,\; \text{id}_j\right)
$$

  That is: lowest calculated percentage first; ties break by **larger** `points_possible`, then **earlier** `due_date` (`None` sorts earliest), then **lower** assignment ID.
- The first $k_c$ eligible assignments are marked `dropped` and excluded from category totals. If dropping removes every counted assignment in a category, that category becomes empty and its weight is rescaled out in weighted mode.

## 3. Category totals & overall class grade

Let $A_c$ be the set of counted, non-dropped assignments in category $c$. (Assignments referencing an undeclared category are placed in a category with weight `0` and `0` drops.)

$$
E_c = \sum_{j \in A_c} e_j, \qquad P_c = \sum_{j \in A_c} d_j
$$

The category's display percentage (before rounding) is $p_c = \dfrac{E_c}{P_c} \times 100$ when $P_c > 0$, or `None` when $P_c = 0$.

Its weighted area contribution $W_c$ follows Synergy's `area_percentage` rule:

$$
W_c = \begin{cases}
0 & \text{if } P_c = 0 \text{ and } E_c = 0 \\
100 & \text{if } P_c = 0 \text{ and } E_c > 0 \quad (\text{Synergy extra-credit-only category quirk}) \\
\dfrac{E_c}{P_c} \cdot w_c & \text{if } P_c > 0
\end{cases}
$$

Only **active** categories $C_+ = \{ c : |A_c| > 0 \}$ participate in the class totals:

$$
E_{\text{total}} = \sum_{c \in C_+} E_c, \qquad P_{\text{total}} = \sum_{c \in C_+} P_c, \qquad W_{\text{total}} = \sum_{c \in C_+} w_c
$$

In weighted mode with $W_{\text{total}} > 0$, each active category's effective share of the grade is its normalized weight:

$$
\hat{w}_c = \frac{w_c}{W_{\text{total}}} \times 100\%
$$

### Overall percentage ($G_{\text{raw}}$)

If $P_{\text{total}} = 0$ (no graded regular points possible, even if extra credit exists), the overall grade is **`None` (`N/A`)**.

Otherwise:

- **Weighted mode:**

$$
G_{\text{raw}} = \begin{cases}
\dfrac{\sum_{c \in C_+} W_c}{\sum_{c \in C_+} w_c} \times 100 & \text{if } W_{\text{total}} > 0 \\
0 & \text{if } W_{\text{total}} = 0
\end{cases}
$$

  When every active category has $P_c > 0$, $W_c \cdot 100 = w_c \, p_c$, so this simplifies to the standard weighted average:

$$
G_{\text{raw}} = \frac{\sum_{c \in C_+} w_c \, p_c}{\sum_{c \in C_+} w_c}
$$

  *(Synergy quirk: if an active category has only extra credit, it contributes a flat $100$ to $\sum W_c$ rather than $100 \cdot w_c$; and if weighted mode is on while every active category has $w_c = 0$, the result is $0$, not the total-points average.)*

- **Unweighted (total points) mode:**

$$
G_{\text{raw}} = \frac{E_{\text{total}}}{P_{\text{total}}} \times 100
$$

## 4. Rounding and letter grades

Decimal places $n$ are clamped to $0 \le n \le 10$.

- **Rounding (`toFixed` semantics):** $\operatorname{round}_n(x)$ rounds the exact IEEE-754 binary value of $x$ to $n$ decimal places, with exact halfway ties going away from zero (for example, `12.5` → `13`, while `1.005`, whose binary value is slightly below `1.005`, rounds to `1.00`).
- **Truncation:**

$$
\operatorname{trunc}_n(x) = \frac{\operatorname{trunc}(x \cdot 10^n)}{10^n}
$$

Synergy applies a two-stage helper (`round_value`, then `mark_value`) to category percentages, the overall percentage, and mark lookups:

$$
\operatorname{round\_value}(x) = \begin{cases}
\operatorname{round}_{n_p}(x) & \text{if } \text{percentage\_rounding\_on} \\
\operatorname{trunc}_{n_p}(x) & \text{otherwise}
\end{cases}
$$

$$
\operatorname{mark\_value}(x) = \begin{cases}
\operatorname{round}_{n_m}\!\big(\operatorname{round\_value}(x)\big) & \text{if } \text{mark\_rounding\_on} \\
\operatorname{round\_value}\!\big(\operatorname{round\_value}(x)\big) & \text{otherwise}
\end{cases}
$$

where $n_p = \text{percentage\_rounding\_places}$ (default `2`) and $n_m = \text{mark\_rounding\_places}$ (default `0`). For example, `89.6` at $n_p = 2$ with `mark_rounding_on = true` and $n_m = 0$ becomes `90` before looking up the letter grade.

### Mark-scale lookup

When a class supplies a mark scale with maximum $M = \min(\text{scale.max}, 100)$:

$$
v_{\text{mark}} = \begin{cases}
\operatorname{mark\_value}\!\left(G \cdot \dfrac{M}{100}\right) & \text{if } M = 100 \\
\operatorname{mark\_value}\!\left(\operatorname{round}_2\!\left(G \cdot \dfrac{M}{100}\right)\right) & \text{if } M < 100
\end{cases}
$$

1. The first band with $\text{low\_score} \le v_{\text{mark}} \le \text{high\_score}$ wins.
2. If no band matches and $v_{\text{mark}} > M$:
   - `alpha` mark type returns the band with the highest `high_score`.
   - `numeric` or `both` returns $\operatorname{round}_0(v_{\text{mark}})$.
3. If no band matches and $v_{\text{mark}} \le M$, no mark is shown.

When a class has no mark scale, Raven falls back to a standard 10-point scale:

`A >= 93`, `A- >= 90`, `B+ >= 87`, `B >= 83`, `B- >= 80`, `C+ >= 77`, `C >= 73`, `C- >= 70`, `D+ >= 67`, `D >= 63`, `D- >= 60`, `F < 60`.

## 5. Official-grade mismatch check

Raven compares StudentVUE's official percent $G_{\text{official}}$ against **both** the rounded calculated percent $G_{\text{calc}}$ and the unrounded $G_{\text{raw}}$ using:

```text
MISMATCH_TOLERANCE_PCT = 0.05
EPSILON = 1e-9
```

- If both $G_{\text{official}}$ and $G_{\text{calc}}$ are absent (`None`), they agree (`mismatch = false`).
- If exactly one side is absent, `mismatch = true` (with `mismatch_delta = None`).
- If both exist, they agree when:

$$
\left|G_{\text{calc}} - G_{\text{official}}\right| \le 0.05 + \varepsilon \quad \lor \quad \left|G_{\text{raw}} - G_{\text{official}}\right| \le 0.05 + \varepsilon
$$

  with $\Delta_{\text{mismatch}} = G_{\text{calc}} - G_{\text{official}}$.

When `mismatch` is `true` (for example, a hidden teacher curve, manual adjustment, or unexposed drop rule):

- What-if mode labels itself **Estimate** and shows a quiet notice that StudentVUE's math differs.
- The Grade Trend chart labels itself **Estimate**.
- The target-grade solver returns **`uncertain`** with no number.

## 6. What-if mode & assignment-date cumulative trend

### What-if edits

In hypothetical mode, edits and added assignments are layered over the real assignments without mutating them. Entering a hypothetical score replaces `is_missing` and clears any late penalty on that assignment. The shown delta is:

$$
\Delta G = G_{\text{hyp}} - G_{\text{real}}
$$

### Assignment-date cumulative trend

Raven does not store grade history snapshots. Instead, your device builds the **Grade Trend** curve directly from your current scored, non-excused, non-dropped, for-grading assignments that have a `due_date` (falling back to `assigned_date`).

Let $t_1 < t_2 < \dots < t_m$ be the distinct assignment dates in chronological order. For each date $t_i$, Raven runs the exact same grade calculator over the cumulative subset $S(t_i) = \{ a : \text{date}(a) \le t_i \}$ to obtain $G(t_i)$, with per-date step change:

$$
\Delta_i = \begin{cases}
\text{None} & \text{if } i = 1 \\
G(t_i) - G(t_{i-1}) & \text{if } i > 1
\end{cases}
$$

A chart is rendered only when at least 2 valid points exist.

## 7. Target-grade solver (`"What do I need?"`)

To find the minimum score needed on an assignment (existing or newly added) with point basis $b > 0$ to reach a target class percentage $G_{\text{target}}$:

1. Validate the target (`is_for_grading = true`, $b > 0$, finite $G_{\text{target}}$; otherwise return **`unavailable`**). Solve the target as a raw score out of $b$ with no excuse, no missing flag, and `0%` late penalty.
2. If the real-grade baseline check has `mismatch = true`, return **`uncertain`**.
3. Discretize scores into `0.01`-point steps indexed by $k \in \{0, 1, \dots, K\}$:

$$
K = \max\!\left(0,\; \lceil 100\,b - \varepsilon \rceil\right), \qquad s(k) = \min\!\left(\frac{k}{100},\; b\right)
$$

   with reachability predicate (evaluated on the class's rounded percentage):

$$
R(k) \iff G\!\left(s(k)\right) \ge G_{\text{target}} - \varepsilon
$$

4. **Drop-boundary intervals:** When a category drops lowest scores, raising a score can cause the grade to *dip* temporarily (when the assignment stops being the dropped one and displaces a higher-point or lower-value item). Within any interval where the dropped set stays constant, $G(s(k))$ is monotonically non-decreasing. Breakpoints can occur only where the target's `calc_value` ($k / b$) crosses another counted or dropped regular assignment's `calc_value` $v_j$ in the same category:

$$
k_j = \lfloor v_j \cdot b \rfloor + \delta, \qquad \delta \in \{-1, 0, 1, 2\}
$$

   clamped to $[0, K]$ and merged with $0$.
5. Scan intervals from the top down (`K` toward `0`), checking the top of each interval and binary-searching inside the first interval where the low endpoint fails $R(\text{lo})$. This yields the exact lowest score from which **every** higher score up to full points reaches $G_{\text{target}}$:

$$
k^* = \min \left\{ k \in \{0, \dots, K\} \;\middle|\; \forall k' \in \{k, \dots, K\},\; R(k') \right\}
$$

$$
s^* = s(k^*), \qquad p^* = \frac{s^*}{b} \times 100\%
$$

6. Outcomes: **`reached`** ($k^* = 0$), **`needed`** ($k^* > 0$, returning $s^*$ and $p^*$), **`impossible`** ($R(K)$ is false), **`uncertain`**, or **`unavailable`**.

## Reference snippet

```python
from dataclasses import dataclass, replace
from decimal import Decimal, ROUND_HALF_UP
import math
import re

SCORE_TYPE_PERCENTAGE = 1
SCORE_TYPE_RAW = 2
SCORE_TYPE_RUBRIC = 5

MAX_PLACES = 10
MISMATCH_TOLERANCE_PCT = 0.05
EPSILON = 1e-9

_JS_FLOAT_RE = re.compile(
    r"^\s*([+-]?(?:Infinity|(?:\d+(?:\.\d*)?|\.\d+)(?:[eE][+-]?\d+)?))"
)


@dataclass(frozen=True)
class ScoreTypeDetail:
    score: str
    value: float


@dataclass(frozen=True)
class ScoreTypeDef:
    id: int
    max: float
    details: tuple[ScoreTypeDetail, ...] = ()


@dataclass(frozen=True)
class MarkRange:
    score: str
    low_score: float
    high_score: float


@dataclass(frozen=True)
class MarkScale:
    max: float
    ranges: tuple[MarkRange, ...]


@dataclass(frozen=True)
class Category:
    id: int
    weight: float
    drop_scores: int = 0


@dataclass(frozen=True)
class Assignment:
    id: int
    category_id: int
    score: str | None
    max_value: float
    points_possible: float
    score_type_id: int = SCORE_TYPE_RAW
    weight: float = 0.0
    is_extra_credit: bool = False
    is_for_grading: bool = True
    is_excused: bool = False
    is_missing: bool = False
    penalty_pct: float = 0.0
    due_date: str | None = None


def js_parse_float(text: str) -> float:
    m = _JS_FLOAT_RE.match(text)
    return float(m.group(1)) if m else math.nan


def js_round_places(value: float, places: int) -> float:
    p = max(0, min(MAX_PLACES, places))
    if not math.isfinite(value) or abs(value) >= 1e21:
        return value
    # Decimal(float) uses the exact IEEE-754 binary value, matching JS toFixed().
    q = Decimal(10) ** (-p)
    out = float(Decimal(value).quantize(q, rounding=ROUND_HALF_UP))
    return 0.0 if out == 0.0 else out


def js_truncate_places(value: float, places: int) -> float:
    p = max(0, min(MAX_PLACES, places))
    if not math.isfinite(value):
        return value
    factor = 10 ** p
    out = math.trunc(value * factor) / factor
    return 0.0 if out == 0.0 else out


def round_value(value: float, rounding_on: bool, places: int) -> float:
    return js_round_places(value, places) if rounding_on else js_truncate_places(value, places)


def mark_value(
    value: float,
    rounding_on: bool,
    places: int,
    mark_rounding_on: bool = False,
    mark_places: int = 0,
) -> float:
    pre = round_value(value, rounding_on, places)
    if mark_rounding_on:
        return js_round_places(pre, mark_places)
    return round_value(pre, rounding_on, places)


def area_percentage(points: float, possible: float, weight: float) -> float:
    if possible == 0.0 and points == 0.0:
        return 0.0
    if possible == 0.0:
        return 100.0  # Synergy extra-credit-only category quirk
    return (points / possible) * weight


def score_is_recognized(
    score: str, score_type_id: int, score_types: list[ScoreTypeDef]
) -> bool:
    if not math.isnan(js_parse_float(score)):
        return True
    if score_type_id in (SCORE_TYPE_PERCENTAGE, SCORE_TYPE_RAW):
        return False
    defn = next((t for t in score_types if t.id == score_type_id), None)
    return defn is not None and any(d.score == score for d in defn.details)


def assignment_calc_value(
    score: str | None,
    score_type_id: int,
    max_value: float,
    penalty_pct: float,
    score_types: list[ScoreTypeDef],
) -> float:
    if not score:
        return 0.0
    if score_type_id == SCORE_TYPE_PERCENTAGE:
        out = js_parse_float(score)
    elif score_type_id == SCORE_TYPE_RAW:
        out = (js_parse_float(score) / max_value * 100.0) if max_value > 0 else 0.0
    else:
        defn = next((t for t in score_types if t.id == score_type_id), None)
        if defn is not None and max_value > 0:
            detail = next((d for d in defn.details if d.score == score), None)
            if detail is not None:
                out = detail.value / defn.max * 100.0
            else:
                parsed = js_parse_float(score)
                out = 0.0 if math.isnan(parsed) else parsed / defn.max * 100.0
        else:
            out = 0.0
    if penalty_pct > 0:
        out *= (100.0 - penalty_pct) / 100.0
    return out


def lookup_mark(
    base100: float,
    scale: MarkScale,
    mark_type: str,
    rounding_on: bool,
    places: int,
    mark_rounding_on: bool,
    mark_places: int,
) -> str | None:
    top = min(scale.max, 100.0)
    scaled = base100 / 100.0 * top
    val = mark_value(
        scaled if top == 100.0 else js_round_places(scaled, 2),
        rounding_on,
        places,
        mark_rounding_on,
        mark_places,
    )
    for r in scale.ranges:
        if r.low_score <= val <= r.high_score:
            return r.score
    if val > top:
        if mark_type in ("numeric", "both"):
            return f"{js_round_places(val, 0):g}"
        if scale.ranges:
            return max(scale.ranges, key=lambda r: r.high_score).score
    return None


def calculate_class_grade(
    categories: list[Category],
    assignments: list[Assignment],
    is_weighting_on: bool = True,
    rounding_on: bool = True,
    rounding_places: int = 2,
    mark_rounding_on: bool = False,
    mark_rounding_places: int = 0,
    score_types: list[ScoreTypeDef] | None = None,
    mark_scale: MarkScale | None = None,
    mark_type: str = "alpha",
) -> dict:
    st = score_types or []
    work = []
    for a in assignments:
        eff = (
            a.score
            if a.score is not None and score_is_recognized(a.score, a.score_type_id, st)
            else ("0" if a.is_missing else None)
        )
        cv = assignment_calc_value(eff, a.score_type_id, a.max_value, a.penalty_pct, st)
        basis = (a.weight if a.weight > 0 else a.points_possible) if a.is_extra_credit else a.points_possible
        pts = basis * (cv / 100.0) if cv > 0 else 0.0
        poss = 0.0 if a.is_extra_credit else a.points_possible
        scored = eff is not None
        kind_ok = (pts > 0) if a.is_extra_credit else (poss > 0)
        work.append({
            "a": a, "cv": cv, "pts": pts, "poss": poss, "scored": scored,
            "affects": kind_ok and a.is_for_grading and scored and not a.is_excused,
            "dropped": False,
        })

    # Declared categories first (first id wins), then undeclared referenced categories.
    cats: list[Category] = []
    seen: set[int] = set()
    for c in categories:
        if c.id not in seen:
            seen.add(c.id)
            cats.append(c)
    for a in assignments:
        if a.category_id not in seen:
            seen.add(a.category_id)
            cats.append(Category(id=a.category_id, weight=0.0, drop_scores=0))

    # Drop lowest regular counted scores per category.
    for c in cats:
        if c.drop_scores <= 0:
            continue
        members = [w for w in work if w["a"].category_id == c.id]
        members.sort(key=lambda w: (
            w["cv"], -w["poss"], w["a"].due_date is not None, w["a"].due_date or "", w["a"].id
        ))
        rem = c.drop_scores
        for w in members:
            a = w["a"]
            if rem > 0 and w["cv"] >= 0 and not a.is_excused and w["affects"] and not a.is_extra_credit:
                w["dropped"] = True
                rem -= 1

    cat_out = {}
    tot_earned = tot_possible = tot_weighted = tot_weight = 0.0
    for c in cats:
        counted = [w for w in work if w["a"].category_id == c.id and w["affects"] and not w["dropped"]]
        pts = sum(w["pts"] for w in counted)
        poss = sum(w["poss"] for w in counted)
        cat_pct = mark_value(
            area_percentage(pts, poss, 100.0), rounding_on, rounding_places, mark_rounding_on, mark_rounding_places
        ) if poss != 0 else None
        cat_out[c.id] = cat_pct
        if counted:
            tot_earned += pts
            tot_possible += poss
            tot_weighted += area_percentage(pts, poss, c.weight)
            tot_weight += c.weight

    if tot_possible == 0:
        raw_pct = None
    elif is_weighting_on:
        raw_pct = (tot_weighted / tot_weight * 100.0) if tot_weight > 0 else 0.0
    else:
        raw_pct = tot_earned / tot_possible * 100.0

    pct = mark_value(
        raw_pct, rounding_on, rounding_places, mark_rounding_on, mark_rounding_places
    ) if raw_pct is not None else None
    mark = (
        lookup_mark(pct, mark_scale, mark_type, rounding_on, rounding_places, mark_rounding_on, mark_rounding_places)
        if mark_scale is not None and pct is not None
        else None
    )

    statuses = {}
    for w in work:
        a = w["a"]
        if not a.is_for_grading:
            s = "not_for_grading"
        elif a.is_excused:
            s = "excused"
        elif not w["scored"]:
            s = "ungraded"
        elif w["dropped"]:
            s = "dropped"
        elif w["affects"]:
            s = "counted"
        else:
            s = "no_points"
        statuses[a.id] = (s, w["cv"] if math.isfinite(w["cv"]) else None)

    return {
        "percentage": pct,
        "raw_percentage": raw_pct,
        "mark": mark,
        "points_earned": tot_earned,
        "points_possible": tot_possible,
        "total_weight": tot_weight,
        "categories": cat_out,
        "statuses": statuses,
    }


def check_official_grade(official: float | None, calculated: dict) -> dict:
    o = official if (official is not None and math.isfinite(official)) else None
    rounded = calculated["percentage"]
    if o is None and rounded is None:
        return {"mismatch": False, "mismatch_delta": None}
    if o is None or rounded is None:
        return {"mismatch": True, "mismatch_delta": None}
    raw = rounded if calculated["raw_percentage"] is None else calculated["raw_percentage"]
    agrees = (
        abs(rounded - o) <= MISMATCH_TOLERANCE_PCT + EPSILON
        or abs(raw - o) <= MISMATCH_TOLERANCE_PCT + EPSILON
    )
    return {"mismatch": not agrees, "mismatch_delta": rounded - o}


def solve_class_target(
    categories: list[Category],
    assignments: list[Assignment],
    target_id: int,
    target_percent: float,
    baseline_mismatch: bool,
    **calc_kwargs,
) -> dict:
    work = list(assignments)
    idx = next((i for i, a in enumerate(work) if a.id == target_id), None)
    if idx is None:
        return {"status": "unavailable", "required_points": None, "required_percent": None, "max_points": 0.0}

    a = work[idx]
    basis = a.weight if (a.is_extra_credit and a.weight > 0) else a.points_possible
    basis = basis if math.isfinite(basis) else 0.0
    work[idx] = replace(
        a, score_type_id=SCORE_TYPE_RAW, max_value=basis,
        is_excused=False, is_missing=False, penalty_pct=0.0,
    )
    if not a.is_for_grading or basis <= 0 or not math.isfinite(target_percent):
        return {"status": "unavailable", "required_points": None, "required_percent": None, "max_points": max(0.0, basis)}
    if baseline_mismatch:
        return {"status": "uncertain", "required_points": None, "required_percent": None, "max_points": basis}

    last = max(0, math.ceil(basis * 100.0 - EPSILON))
    score_at = lambda k: min(k / 100.0, basis)

    # Drop-boundary interval starts.
    starts = {0}
    drops = next((c.drop_scores for c in categories if c.id == a.category_id), 0)
    if drops > 0 and not a.is_extra_credit:
        work[idx] = replace(work[idx], score="0")
        probe = calculate_class_grade(categories, work, **calc_kwargs)
        for j, other in enumerate(work):
            if j == idx or other.category_id != a.category_id or other.is_extra_credit:
                continue
            st_j, cv = probe["statuses"][other.id]
            if st_j in ("counted", "dropped") and cv is not None:
                at = math.floor(cv * basis)
                for step in (-1, 0, 1, 2):
                    if 0 <= at + step <= last:
                        starts.add(at + step)
    sorted_starts = sorted(starts)

    def reaches(k: int) -> bool:
        work[idx] = replace(work[idx], score=str(score_at(k)))
        p = calculate_class_grade(categories, work, **calc_kwargs)["percentage"]
        return p is not None and p >= target_percent - EPSILON

    if not reaches(last):
        return {"status": "impossible", "required_points": None, "required_percent": None, "max_points": basis}

    answer = hi = last
    for lo in reversed(sorted_starts):
        if lo > hi:
            continue
        if hi != answer and not reaches(hi):
            break
        if reaches(lo):
            answer = lo
            hi = lo - 1
            continue
        bad, good = lo, hi
        while good - bad > 1:
            mid = bad + (good - bad) // 2
            if reaches(mid):
                good = mid
            else:
                bad = mid
        answer = good
        break

    req = score_at(answer)
    return {
        "status": "reached" if answer == 0 else "needed",
        "required_points": req,
        "required_percent": req / basis * 100.0,
        "max_points": basis,
    }
```
