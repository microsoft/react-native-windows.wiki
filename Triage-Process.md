# Assignee

If an issue is assigned to someone it is assumed that that person is currently working on that issue, they plan to in the next couple weeks, or they have the next "action" on that issue. In short:

> "I'm working on this", 
or
"I want to be prominently displayed as the point of contact for this, and if anyone else wants to work on it they should talk to me first".

Contact the current assignee before working on an issue to prevent duplicated effort. If you are no longer working on one of your assigned issues you should unassign yourself (leave a note so that the next person can pick up where you left off).

To find issues assigned to you across _all_ your repros, visit [here](https://github.com/issues/assigned).

# Milestone

The milestone field communicates when an issue will be fixed and what release that fix is associated with.

- [Release (X.XX)](https://github.com/microsoft/react-native-windows/milestones): The issue must be fixed before that release (`is:open`), or that the fix has already been made for that release (`is:closed`)
- [Next](https://github.com/microsoft/react-native-windows/milestone/34): Someone is working on this or intends to work on it soon (e.g. in the next few weeks) but the fix isn't _required_ for a specific release 
- [Backlog](https://github.com/microsoft/react-native-windows/milestone/21): The issue has been triaged but isn't yet on anyone's near and upcoming workload.
- Unassigned: The issue has not been triaged

# Triage Process

### Goals

What are our goals for triaging incoming issues?

1) Groom a backlog of actionable issues
2) Engage with the community and respond to feedback
3) Make connections between efforts/engineers
4) Grow knowledge that spans the entire product (bring teams together) and related products (macOS etc.)

We also do our best to align with [issue management practices](https://github.com/facebook/react-native/wiki/Triaging-GitHub-Issues) from Facebook's react-native repo (and we participate in both) so that people have a consistent experience moving between RN and RNW.

### Process 

For every issue labeled [Needs Triage](https://github.com/microsoft/react-native-windows/issues?q=label%3A%22Needs%3A+Triage+%3Amag%3A%22) we apply this process:

> Note: Unless operating as part of the team triage meeting, please do not remove the [Needs Triage](https://github.com/microsoft/react-native-windows/issues?q=label%3A%22Needs%3A+Triage+%3Amag%3A%22) label yourself.

1. Is the issue unclear?
    - Didn't specify version/environment information? [Needs: Environment Info](https://github.com/microsoft/react-native-windows/issues?q=label%3A%22Needs%3A+Environment+Info%22)
    - On an older version? [Needs: Verify on Latest Version](https://github.com/microsoft/react-native-windows/issues?q=label%3A%22Needs%3A+Verify+on+Latest+Version%22+)
    - A general Windows question? [Resolution: For Stack Overflow](https://github.com/microsoft/react-native-windows/labels/Resolution%3A%20For%20StackOverflow) (this will close the issue)
    - Need other fundamental information?
      - @ mention the author and ask clarifying questions
      - Add [Needs: Author Feedback](https://github.com/microsoft/react-native-windows/labels/Needs%3A%20Author%20Feedback) label (these will return as [Needs: Attention](https://github.com/microsoft/react-native-windows/labels/Needs%3A%20Attention%20%3Awave%3A))
2. Labels
    - What is the category of issue?
      - [bug](https://github.com/microsoft/react-native-windows/labels/bug) | [enhancement](https://github.com/microsoft/react-native-windows/labels/enhancement)
      - Failing to assign one of these will trigger the [Invalid Triage](https://github.com/microsoft/react-native-windows/issues?q=is%3Aopen+is%3Aissue+label%3A%22Invalid+Triage%22) condition
      - (new) Also assign the [Type](https://docs.github.com/en/issues/tracking-your-work-with-issues/configuring-issues/managing-issue-types-in-an-organization) to "bug" | "task" | "feature" (why both? Type is what we're moving towards but we have bots that still work based on labels)
    - Assign at least one Area (e.g. [Area: Animation](https://github.com/microsoft/react-native-windows/labels/Area%3A%20Animation))
    - Is this a partner request? [Partner: AppConsult](https://github.com/microsoft/react-native-windows/labels/Partner%3A%20AppConsult), [Partner: Office](https://github.com/microsoft/react-native-windows/labels/Partner%3A%20Office), [Partner: Stream](https://github.com/microsoft/react-native-windows/labels/Partner%3A%20Stream), [Partner: Xbox](https://github.com/microsoft/react-native-windows/labels/Partner%3A%20Xbox), or [Partner: 3P](https://github.com/microsoft/react-native-windows/labels/Partner%3A%203P) (for all others)
    - Priority:
	  - Required for current release? Assign to that release's milestone
          - Consider for the next release? Assign to the Next milestone
	  - Low? Label [nice-to-have](https://github.com/microsoft/react-native-windows/labels/nice-to-have), Backlog milestone _or close as Not Planned_
	  - Normal? [Backlog](https://github.com/microsoft/react-native-windows/milestone/21) milestone
    - Community interaction labels
	   - [good first issue](https://github.com/microsoft/react-native-windows/labels/good%20first%20issue)
	   - [help wanted](https://github.com/microsoft/react-native-windows/labels/help%20wanted)
3. Milestone
    - All triaged issues should be assigned a milestone per the criteria defined above.
      - [Release (X.XX)](https://github.com/microsoft/react-native-windows/milestones)
      - [Next](https://github.com/microsoft/react-native-windows/milestone/34)
      - [Backlog](https://github.com/microsoft/react-native-windows/milestone/21)
    - Failing to assign a milestone will trigger the [Invalid Triage](https://github.com/microsoft/react-native-windows/issues?q=is%3Aopen+is%3Aissue+label%3A%22Invalid+Triage%22) condition
4. Assign
    - If someone should look at this immediately, in the next block of work (1-2 weeks), or they have the next action, assign to them
    - Leave unassigned otherwise
5. Remove [Needs Triage](https://github.com/microsoft/react-native-windows/labels/Needs%3A%20Triage%20%3Amag%3A) label
	
## Triage queries
1. [Needs Triage](https://github.com/microsoft/react-native-windows/issues?q=label%3A%22Needs%3A+Triage+%3Amag%3A%22)
1. [Needs Attention](https://github.com/microsoft/react-native-windows/issues?q=label%3A%22Needs%3A+Attention+%3Awave%3A%22).
1. Samples repo [Needs Triage](https://github.com/microsoft/react-native-windows-samples/labels/Needs%3A%20triage%20%3Amag%3A)
1. Samples repo [Needs Attention](https://github.com/microsoft/react-native-windows-samples/issues?q=is%3Aissue+is%3Aopen+label%3A%22Needs%3A+attention+%3Awave%3A%22)
1. Gallery repo [Needs Triage](https://github.com/microsoft/react-native-gallery/issues?q=is%3Aopen+is%3Aissue+label%3A%22Needs%3A+triage+%3Amag%3A%22)
1. react-native-xaml repo [Needs Triage](https://github.com/microsoft/react-native-xaml/issues?q=is%3Aopen+is%3Aissue+label%3A%22Needs+Triage+%3Amag%3A%22)
1. Dualscreen repo [Needs Triage](https://github.com/microsoft/react-native-dualscreen/issues?q=is%3Aopen+is%3Aissue+label%3A%22Needs%3A+triage+%3Amag%3A%22)
1. [Unanswered Discussions](https://github.com/microsoft/react-native-windows/discussions?discussions_q=is%3Aunanswered)
1. [Open PRs](https://github.com/microsoft/react-native-windows/pulls?page=1&q=is%3Apr+is%3Aopen) 
1. Look for issues on [supported community modules](https://microsoft.github.io/react-native-windows/docs/supported-community-modules)

### Triage Boards
There are GitHub [project boards](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects) to better facilitate going between the different repo queries, but are locked down to [organizational access](https://github.com/orgs/microsoft) for the moment. If you have access to that organization's progress boards, you can instead use these links (which should have the same content):
1. [Needs Triage](https://github.com/orgs/microsoft/projects/235/views/14)
1. [Needs Attention](https://github.com/orgs/microsoft/projects/235/views/16)
1. [Needs Answer](https://github.com/microsoft/react-native-windows/discussions?discussions_q=is%3Aunanswered)
1. [PR Triage](https://github.com/orgs/microsoft/projects/235/views/13)

# Bot Rules

- All new issues are labeled [Needs Triage](https://github.com/microsoft/react-native-windows/labels/Needs%3A%20Triage%20%3Amag%3A).
- If an issue with [Needs: Author Feedback](https://github.com/microsoft/react-native-windows/labels/Needs%3A%20Author%20Feedback) receives a comment from the author it changes to [Needs: Attention](https://github.com/microsoft/react-native-windows/labels/Needs%3A%20Attention%20%3Awave%3A).
- Issues without activity for 7 days with [Needs: Author Feedback](https://github.com/microsoft/react-native-windows/labels/Needs%3A%20Author%20Feedback) (or PRs with 'Changes Requested') receive a warning and are labeled [no-recent-activity](https://github.com/microsoft/react-native-windows/labels/no-recent-activity).
  - These will be closed after 14 days.
  - On any activity [no-recent-activity](https://github.com/microsoft/react-native-windows/labels/no-recent-activity) is removed
- Issues labeled [Needs: Environment Info](https://github.com/microsoft/react-native-windows/issues?q=label%3A%22Needs%3A+Environment+Info%22) will get a response with steps for how  to add environment information and will be labeled [Needs: Author Feedback](https://github.com/microsoft/react-native-windows/labels/Needs%3A%20Author%20Feedback).
- Issues labeled [Needs: Verify on Latest Version](https://github.com/microsoft/react-native-windows/issues?q=label%3A%22Needs%3A+Verify+on+Latest+Version%22+) will get a response with information on version compatibility and will be labeled [Needs: Author Feedback](https://github.com/microsoft/react-native-windows/labels/Needs%3A%20Author%20Feedback).
- Issues labeled [Resolution: For Stack Overflow](https://github.com/microsoft/react-native-windows/labels/Resolution%3A%20For%20StackOverflow) will get a response with a redirection link and will be closed.
- PRs labeled [AutoMerge](https://github.com/microsoft/react-native-windows/labels/AutoMerge) will be merged if all checks are met (minimum 60 minutes opened, squash merge, deletes branch).
- Issues that do not have Needs [Triage](https://github.com/microsoft/react-native-windows/labels/Needs%3A%20Triage%20%3Amag%3A)|[Attention](https://github.com/microsoft/react-native-windows/issues?q=label%3A%22Needs%3A+Attention+%3Awave%3A%22)|[Author Feedback](https://github.com/microsoft/react-native-windows/labels/Needs%3A%20Author%20Feedback) and also are not labeled [bug](https://github.com/microsoft/react-native-windows/labels/bug)|[enhancement](https://github.com/microsoft/react-native-windows/labels/enhancement)|[question](https://github.com/microsoft/react-native-windows/labels/question), or are not placed into a milestone, are labeled [Invalid Triage](https://github.com/microsoft/react-native-windows/labels/Invalid%20Triage)
