Boundary Test Data  
 All A’s Possible – Boundary and Edge Testing

---

Logic Point A — Time Management / Daily Schedule Slots  
 Players can assign tasks (study, sleep, hang out, school, etc.) into a limited number of schedule blocks per day.

## Boundary Inputs

Boundary Input | Why It’s a Boundary  
 0 tasks assigned | Minimum possible input (empty schedule)  
 Maximum schedule filled (all blocks assigned) | Tests the upper limit of list/grid size  
 Task placed in a slot that does NOT exist | Invalid index / out-of-range input

## Test Data

Boundary Input | Test Data Example  
 0 tasks | Player leaves all 8 schedule blocks blank  
 Max tasks | Player fills all 8 blocks with activities  
 Out-of-range slot | Player tries to place “Study Math” into block index 9

## Expected Outcomes

Boundary Input | Test Data | Expected Outcome  
 0 tasks | Empty schedule | Game should warn the player they will lose academic progress and increase stress; game does not crash  
 Max tasks | 8 full blocks | Game accepts the schedule normally; no overflow  
 Out-of-range slot | Block index \= 9 | Game rejects the action with an error message; game does not modify the schedule and does not crash

---

Logic Point B — Stress System (0–100)  
 Stress affects grades, performance, and special events.

## Boundary Inputs

Boundary Input | Why It’s a Boundary  
 Stress \= 0 | Lowest valid value  
 Stress \= 100 | Maximum allowed stress  
 Stress \< 0 or \> 100 | Invalid state that can break game balance

## Test Data

Boundary Input | Test Data Example  
 Stress \= 0 | Player sleeps early and meditates  
 Stress \= 100 | Player skips study and stays up all night  
 Stress \= 120 | Debug/cheat/bug sets stress too high

## Expected Outcomes

Boundary Input | Test Data | Expected Outcome  
 Stress \= 0 | Stress becomes 0 | Game clamps stress to 0; player may receive calm bonus  
 Stress \= 100 | Stress becomes 100 | Game applies penalties but never allows stress to exceed 100  
 Stress \= 120 | Invalid value | Game clamps stress to 100 or rejects the input; system does not break or crash

---

Logic Point C — Assignment Score Calculation  
 Assignments generate scores from 0 to 100\.

## Boundary Inputs

Boundary Input | Why It’s a Boundary  
 Score \= 0 | Minimum score  
 Score \= 100 | Maximum score  
 Score \< 0 or \> 100 | Invalid score (logic/calculation error)

## Test Data

Boundary Input | Test Data Example  
 Score \= 0 | Player skipped studying and class  
 Score \= 100 | Player studied fully and used boosts  
 Score \= 150 | Bonus applied incorrectly (overflow bug)

## Expected Outcomes

Boundary Input | Test Data | Expected Outcome  
 Score \= 0 | Failing work | Game records the failing grade and updates GPA correctly  
 Score \= 100 | Perfect work | Game records perfect score and calculates GPA normally  
 Score \= 150 | Invalid score | Game clamps the value to 100 or rejects it safely; game must not crash

---

## Reflection

Which logic point feels most fragile?  
 The daily schedule system, because it involves list indexing and player input that can easily go out of range.

What should I watch out for when coding?  
 • Clamp values like stress and grades  
 • Validate indexes before accessing lists  
 • Prevent any negative or over-max values  
 • Ensure all input is checked before applying changes

Which boundary case surprised me?  
 How a single invalid schedule index (like placing a task in block 9 when only 0–7 exist) could break the entire day’s simulation if not handled.

