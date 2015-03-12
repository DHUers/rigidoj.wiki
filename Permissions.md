The user can be separated by 4 types.

- Not logged in.
- Normal user.
- Moderator:
  - Create problem and contests.
  - Can set visibility of problems(in the problem list).
- Admin: succeed to the moderator role.
  - Can create and update group.
  - Can touch site settings(deployments, site assets).

## Problem

Restricted to: moderator

Can set only visible to a group.

## Contest

Restricted to: moderator

Contest has 2 kinds of roles(judger should be a group):
- Judger
  - Can see the problems, but not before the contest begins.
  - Can submit, but won't in the solution lists.
  - Can check the source code & ranklist.
  - Can rejudge specific solution.
  - View & reply to posts
  - If the judger is moderator, he can also:
    - Rejudge the contest.
    - Rejudge solutions of specific problem
    - Edit the contest.
    - Can see the problems (before the contest begins).
    - Send notification.
- Users

Has different permissions:
- Newly object
  - new?
  - create?
- Existed object
  - show?
  - show_problems?
  - update?
  - edit?
  - destroy?
  - create_solution?
  - show_solution?
  - rejudge_solution?
  - rejudge_all_solution?
  - manage_topic?
  - send_notification?