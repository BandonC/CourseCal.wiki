# Conflict Detection

Source of truth: [module README](https://github.com/BandonC/CourseCal/blob/main/apps/coursecal/lib/conflict-detection/README.md) and [`COURSECAL.md` §12.4](https://github.com/BandonC/CourseCal/blob/main/COURSECAL.md#124-conflict-detection-algorithm).

`detectConflicts(deliverables, semester)` is a pure function. The semester page calls it with the user's dated deliverables and draws the result on the timeline. Only layers 1 and 2 exist; layer 3, start-early recommendations, is out of scope.

## Workload score

Each deliverable is scored in grade-weight points. If its `weight_percent` is known, that's the score (a 30% midterm scores 30). If not, it gets a default based on its type:

| exam | project | presentation | assignment | quiz | reading | other |
| --- | --- | --- | --- | --- | --- | --- |
| 25 | 20 | 15 | 10 | 5 | 3 | 5 |

## Layer 1: heavy weeks

![Heavy weeks with one cluster banner and high-weight exams emphasized](images/timeline.png)

Deliverables are grouped into consecutive 7-day weeks starting from the semester start. A week whose scores add up to at least `heavyWeekThreshold` is flagged as a heavy week (a "hell week" in the UI).

## Layer 2: clusters

Deliverables are sorted by date and grouped greedily: a group keeps adding items while they're within `clusterWindowDays` of the group's first item. A group with at least `clusterSizeThreshold` items is a cluster. Only items scoring at least `clusterMinScore` (2) count: recurring small items like a 0.64% weekly lab would otherwise form a cluster almost every week. They still count toward the week's load. If a cluster spans more than one course, its severity is multiplied by `crossCourseMultiplier` to account for switching between courses.

The trade-off: this greedy approach is deterministic, and the clusters it produces don't overlap, which keeps the UI simple. But it can miss a dense run of deadlines that crosses a group boundary. A sliding-window maximum would catch those, at the cost of overlapping clusters.

## Parameters

All four live in [`constants.ts`](https://github.com/BandonC/CourseCal/blob/main/apps/coursecal/lib/conflict-detection/constants.ts), and there's no UI for tuning them.

| Parameter | Default |
| --- | --- |
| `heavyWeekThreshold` | 30 |
| `clusterWindowDays` | 5 |
| `clusterSizeThreshold` | 3 |
| `crossCourseMultiplier` | 1.5 |
| `clusterMinScore` | 2 |

The unit tests fix the behaviour for a heavy week, a clean week, and a cross-course cluster. Changing a default means updating those tests.
