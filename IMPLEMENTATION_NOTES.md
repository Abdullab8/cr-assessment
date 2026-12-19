# Implementation Notes

> Fill this in as part of your submission. 1–2 pages, bullet points are fine. Delete these
> instructions before submitting.

## 1. What I changed
<!-- Grouped by task: bugs fixed and features implemented (component + template). -->

### Task 0: 
- no changes

### Task 1: 
- fix change-detection in (`diff.spec.ts`) by add missing fields.
- fix permisions in `cr-detail.component.ts` by adding `canApprovePolicy` checking to (`canReject`, `canApprove`)

### Task 2:
- fix filters rows in (`cr-detail.component.ts` and `cr-detail.component.html`)
- hide approve button for view only users 
- add placeholder massage when cr table is emoty

### Task 3:
- fix visible categories in `cr-detail.component.ts`
- add chronological order

### Task 4:
- hide approve button if cr is closed
- fix otherOrg view error component

### Task 5:
- add test `cr-list.component.spec.ts`
- fix test `cr-detail.component.spec.ts`



## 2. Component & state model
<!-- The screens, the view-state each component exposes, and how data flows from the mock API into the
template. -->

The application uses two main components:
- Cr List component: displays change requests, handles status filtering
- CrDetail component: Displays the selected request, field differences, and approval/rejection actions.

view-states: both compenent use viewstate to manage updates 

## 3. Invariants I keep
<!-- Which properties the UI guarantees, and where in the component/template each is enforced. -->

| Invariant | How / where |
|---|---|
| Users only see requests from their own organization. | Mock API filters data by organization. /cr-api.service.ts |
| Loading, error handling| ViewState model in list |
| Invalid forms reasons cannot submitted | from validation |
## 4. Testing strategy
<!-- What you tested (component/DOM vs pure) and why; what you deliberately skipped given the budget. -->

- DOM test: testing buttons and visible elements example: ensure approve button is hidden for users with read permission
- unit test: test componenet output: test computeDiff with empty list 

## 5. Assumptions
<!-- Where the requirements left room for interpretation, the calls you made and why. -->

- Assumed invalid or empty action reasons should prevent submission
- Assumed users should only see change requests belonging to their own organization.

## 6. Where I used AI
- I use it for initial setup, task planning, code searching, code writing, code autocomplete, code review, bug hunting

## 7. What I'd improve with more time
- UI needs some updates
- spacing between cr details history
