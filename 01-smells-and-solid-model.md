# Deliverable 2.1: Code-Smell Diagnosis & SRP / OCP / LSP Design Model

- **Module:** SE506 — Object Oriented Development and Agile Practices
- **Domain:** CAD-Track (QA Platform for Teacher Activities, Attendance Scores, Student Feedback and Certificates — Academic Year 2026–2027)
- **Team Members:** Sana Tahsim Majeed, Lanja Saman
- **Reference:** Textbook Chapter 5 (Sections 5.1–5.7)

## 1. Change-Pressure & Smell Analysis (Section 5.1)

The starter is the single class `CadTracker` (Milestone 1 baseline): it stores an entry in a list, prints a message, validates nothing, detects no conflicts, and exposes its list. Five independent reasons to change collide inside it, and each shows up as a different smell.

| # | Change Pressure (Reason to Change) | Structural Smell in Starter Design | Impact on Maintainability & Verification |
| --- | --- | --- | --- |
| 1 | **Day-exclusivity rules change** (which kinds block a day: `CR-1`, `CR-15`) | **Divergent Change** | The same class is edited for unrelated reasons (rules, output, storage), so one rule change risks breaking the others. |
| 2 | **Date rules change** (academic-year window `[2026-07-01, 2027-07-01)` under `CR-17`, or "no past dates") | **Long Method** | Permission, window, length, limit, seat and conflict checks (`CR-19`) end up in one nested method; adjacent `[start, end)` periods vs. overlaps become easy to get wrong. |
| 3 | **Rank limits change each year** (`CR-13`: 5 vs. 7 presented seminars, and so on) | **Primitive Obsession** | Activity kind, rank and dates travel as raw strings and loose date pairs, so limits would be hardcoded and reversed or zero-day periods can slip through if `ActivityPeriod` is bypassed. |
| 4 | **Output channel changes** (console text today, a real notification later) | **God Class / Low Cohesion** | Rules, storage and printing live together, so a rule cannot be tested without console output. |
| 5 | **Storage changes** (in-memory today, a database later: `ADR-001`) | **Exposed Mutable State (encapsulation leak)** | The public getter returns the internal list, so any caller can add, remove or reorder records and bypass every rule. |

## 2. SRP & OCP Refactoring Model (Sections 5.2–5.3 & 5.7)

### Responsibility Allocation Table

| Responsibility | Before (in `CadTracker`) | After (owner) |
| --- | --- | --- |
| Coordinate an availability check (`US-02`) or a booking request (`US-01`) | One method mixes everything | `ScheduleCoordinator`: delegates to injected policies, repository, clock and notifier; contains no rule branches |
| Decide whether a request is allowed (OCP extension point) | Not done (no validation, no conflict check) | `BookingPolicy` (interface) |
| Day-exclusive kinds: no overlap with existing course records (`CR-1`, `CR-15`) | Not done | `DayExclusiveCoursePolicy` |
| Non-exclusive kinds may share a day with a course (`CR-15`) | Not done | `NonExclusiveActivityPolicy` |
| A valid `[start, endExclusive)` period and its overlap test (`FC-3`, `ADR-002`) | Loose start/end values, reversed or zero-day accepted | `ActivityPeriod` |
| One stored activity entry | Entry strings in a list | `ActivityRecord` (immutable), `ActivityKind` (enumeration) |
| Store and read records | Public getter exposes the internal list | `ScheduleRepository` (details in document 02) |
| Current date | No date check | `ClockProvider` (details in document 02) |
| Report the result | Console printing inside the rules | `BookingOutcome` returned to the caller; `NotificationSender` for the confirmation message (document 02) |

### Before UML Class Diagram (Starter)

```mermaid
classDiagram
    direction LR

    class CadTracker {
        -List~String~ entries
        +scheduleOrPrint(teacherId, kind, start, end) void
        +getEntries() List~String~
    }
    note for CadTracker "God Class: validation, rules, storage and console output in one method. getEntries() leaks the mutable internal list."
```

### After UML Class Diagram (SRP / OCP)

```mermaid
classDiagram
    direction LR

    class ScheduleCoordinator {
        -Map~ActivityKind, List~BookingPolicy~~ policiesByKind
        -ScheduleRepository repository
        -ClockProvider clock
        -NotificationSender notifier
        +checkAvailability(teacherId, kind, period) boolean
        +requestBooking(teacherId, kind, period) BookingOutcome
        +recordsSnapshot() List~ActivityRecord~
    }

    class BookingPolicy {
        <<interface>>
        +isSatisfiedBy(teacherId, period, existingRecords, today) boolean
    }

    class DayExclusiveCoursePolicy {
        +isSatisfiedBy(teacherId, period, existingRecords, today) boolean
    }

    class NonExclusiveActivityPolicy {
        +isSatisfiedBy(teacherId, period, existingRecords, today) boolean
    }

    class ActivityPeriod {
        -LocalDate start
        -LocalDate endExclusive
        +of(start, endExclusive) ActivityPeriod$
        +overlaps(other) boolean
    }

    class ActivityRecord {
        -String recordId
        -String teacherId
        -ActivityKind kind
        -ActivityPeriod period
        +kind() ActivityKind
        +period() ActivityPeriod
    }

    class ActivityKind {
        <<enumeration>>
        COURSE_ATTENDED
        COURSE_TAUGHT
        SEMINAR_ATTENDED
        SEMINAR_PRESENTED
        WORKSHOP_ATTENDED
        WORKSHOP_PRESENTED
    }

    class ScheduleRepository {
        <<interface>>
    }
    class ClockProvider {
        <<interface>>
    }
    class NotificationSender {
        <<interface>>
    }
    class BookingOutcome

    ScheduleCoordinator --> BookingPolicy : delegates by ActivityKind
    ScheduleCoordinator --> ScheduleRepository
    ScheduleCoordinator --> ClockProvider
    ScheduleCoordinator --> NotificationSender
    ScheduleCoordinator ..> BookingOutcome : returns
    BookingPolicy <|.. DayExclusiveCoursePolicy
    BookingPolicy <|.. NonExclusiveActivityPolicy
    BookingPolicy ..> ActivityPeriod : reads
    BookingPolicy ..> ActivityRecord : reads
    DayExclusiveCoursePolicy ..> ActivityPeriod : checks overlap
    ActivityRecord *-- ActivityPeriod
    ActivityRecord --> ActivityKind
    ScheduleRepository ..> ActivityRecord : stores
```

`recordsSnapshot()` returns an unmodifiable copy, so the encapsulation leak of the starter is closed.

### OCP in Practice

Adding a new rule never edits `ScheduleCoordinator`. In Sprint 2, the counted-activity limit by rank (`CR-13`) and the seat limit (`CR-18`) become two new `BookingPolicy` classes that are added to the list for the relevant kinds in the Composition Root (document 02). The coordinator runs the policies of a kind in the registered order and rejects at the first policy that returns `false`, which keeps the `CR-19` check order.

### Where We Stopped Abstracting (Avoiding Premature Over-Engineering — Section 5.7)

We **stopped** at one `BookingPolicy` interface with two focused implementations, registered per `ActivityKind`. We deliberately did **not** build:

- strategy factories, rule-engine pipelines, or a `TeacherId` value type (teacher IDs stay `String` until a second ID format exists);
- a rich rejection object: `isSatisfiedBy` returns `boolean`, which is enough for the Sprint 1 outcomes Available / Unavailable. **Revisit trigger:** wireframe View B must show which rule failed, then the return type becomes a small `PolicyDecision`;
- database or ORM abstractions (`ADR-001`);
- final grading, 12-criterion feedback aggregation, and certificate policies (`US-05`, `TA-10`), which still have open decisions.

Adding these now would create speculative complexity without Sprint 1 value.

## 3. Behavioural Contracts & Liskov Substitution (LSP) Specification (Sections 5.4–5.5)

### Contract for `boolean BookingPolicy.isSatisfiedBy(teacherId, period, existingRecords, today)`

- **Preconditions:**
  - `teacherId` is non-null and non-blank.
  - `period` is non-null. Its validity (`start` before `endExclusive`) is already guaranteed by `ActivityPeriod` (`ADR-002`), so the policy does not re-check it.
  - `existingRecords` is non-null, contains only the records of `teacherId`, may be empty, may be in any order, and has no null elements.
  - `today` is a non-null `LocalDate` supplied by the `ClockProvider`; a policy never reads the system clock.
- **Postconditions:**
  - Returns `true` if the request satisfies every rule of this policy, otherwise `false`. It never returns a value other than these two and never throws for inputs that meet the preconditions.
  - `DayExclusiveCoursePolicy` returns `false` when `period` overlaps, in `[start, endExclusive)` terms, any existing record of a day-exclusive kind. A period that only touches the boundary (new start equals an existing end) is allowed, and records of non-exclusive kinds are ignored (`CR-15`).
  - Both policies return `false` when `period` is outside the academic-year window (`CR-17`) or starts before `today` (`TA-11`, assumption).
  - The result depends only on the four arguments (same inputs, same result).
- **Invariants:**
  - A call never mutates `existingRecords`, `period`, repository state or any field of the policy; it performs no console output, storage access or notification.
  - Every subtype accepts all inputs the base contract accepts (no stronger preconditions) and keeps every postcondition above (no weaker results).

### Concrete LSP Violation Example & Contract Prevention

- **Concrete Subtype Violation:** A developer adds `StrictNewTeacherPolicy implements BookingPolicy` that **strengthens a precondition**: it throws `IllegalArgumentException` when `existingRecords` is empty, because it wants history to compare with. `ScheduleCoordinator` holds only a `BookingPolicy` reference and, for a teacher's first activity (acceptance example `AQ-01`, empty schedule), expects `true`. The coordinator crashes instead, so the subtype is not substitutable.
- **How Our Contract Prevents It:** The contract states that `existingRecords` may be empty and that valid inputs never throw. A shared contract test runs the empty-schedule case (`AQ-01`) and the adjacent-boundary case against every `BookingPolicy` implementation, so `StrictNewTeacherPolicy` fails the test before it is registered. (A second typical violation, sorting or clearing `existingRecords`, is excluded by the read-only invariant, and `ScheduleCoordinator` passes an unmodifiable copy.)