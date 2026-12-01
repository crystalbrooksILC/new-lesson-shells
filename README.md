# Maryland IA1 New Lesson Shells

Automated creation of lesson shells for Maryland Integrated Algebra 1 (IA1) on IL Classroom (im2-md.ilclassroom.com).

## Overview

This repository tracks the creation of **site-unlinked** lesson shells for Maryland IA1 lessons. Each lesson requires 4 shell copies:

1. **Parent Lesson Plan** - from template 970988
2. **Digital Student Task Statements (DSTS)** - from template 1371770
3. **Digital Cool-down** - from template 1344143
4. **Digital Practice Problems** - from template 1338284

## Completed Lessons

All resource IDs are tracked in [`lesson_shell_ids.txt`](./lesson_shell_ids.txt).

**10 lessons completed (40 shells total):**

- Row 13: IA1.1 Lesson 11 - Rigid Transformations and Congruence
- Row 24: IA1.2 Lesson 1 - Parallel Lines and Angle Pairs
- Row 34: IA1.2 Lesson 11 - Hypotenuse-Leg and Angle-Angle-Side
- Row 81: IA1.5 Lesson 10 - Parallelograms on the Plane
- Row 87: IA1.6 Lesson 4 - Random Sampling and its Representativeness
- Row 94: IA1.6 Lesson 10 - Designing a Statistical Investigation
- Row 119: IA1.8 Lesson 15 - Vertical and Horizontal Shifts
- Row 128: IA1.9 Lesson 3 - Solving Exponential Equations
- Row 140: IA1.9 Lesson 14 - Shifting exponential functions
- Row 149: IA1.9 Lesson 21 - Systems with Exponentials

## Naming Conventions

### Parent Lessons
```
IA1.{unit} Lesson {lesson}: {title}
Example: IA1.8 Lesson 15: Vertical and Horizontal Shifts
```

### Digital Activities
```
DSTS: IA1.{unit}.{lesson} Student Task Statements (digital)
Cool-down: IA1.{unit}.{lesson} Digital Cool-down
Practice: IA1.{unit}.{lesson} Practice problems
```

## Process

1. Navigate to template on im2-md.ilclassroom.com
2. Click Actions → Copy
3. Select **Site unlinked copy**
4. Click Create new
5. When copy completes, click "Go to copy"
6. Click "Edit lesson info" or "Edit activity info"
7. Update title field with correct naming convention
8. Click Save
9. Record Resource ID from URL
10. Repeat for all 4 shell types

## Templates

| Type | Template ID | Template Name |
|------|-------------|---------------|
| Parent Lesson | 970988 | [HS lesson template] course.unit Lesson #: title |
| DSTS | 1371770 | [HS Template] X.X.X Student Task Statements (digital) |
| Cool-down | 1344143 | x.x.x Digital Cool-down TEMPLATE |
| Practice Problems | 1338284 | X.X.X Practice problems TEMPLATE |

## Important Notes

- **All shells are site-unlinked copies** (not site-linked)
- Resource IDs are captured from the URL after shell creation
- Tracker file is READ ONLY - do not modify the source tracker
- Future automation: Python script using Playwright for browser automation

## Files

- `lesson_shell_ids.txt` - Complete tracking of all created resource IDs
- `README.md` - This file
