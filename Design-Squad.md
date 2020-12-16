* [Gunnar Mills](https://github.com/gtmills) (Engineering Lead / Software Engineer)
* [Derick Montague](https://github.com/derick-montague) (Design & FED Lead / Front-end Developer)
* [Nicole Conser](https://github.com/nicoleconser) (Design Researcher)
* [Dixsie Wolmers](https://github.com/dixsie) (Front-end Developer)
* [Yoshie Muranaka](https://github.com/yoshiemuranaka) (Front-end Developer) 
* [Parishrut Bhatia](https://github.com/ParishrutB) (User Experience Designer)
* [Priyanka Pillai](https://github.com/priyanka-pillai97) (User Experience Designer)
* [Sukanya Pandey](https://github.com/Srisuk) (Front-end Developer)
* [Surendra Neware](https://github.com/SurenNeware) (Front-end Developer)

## Expertise
* Design Research
* User Experience Design
* Front-end Development

## Social Contract

### General Team
1. We work in two week sprints and scrum will be run by a different team member rotating on a sprint to sprint basis - [Sprint Schedule](https://github.com/ibm-openbmc/dev/wiki#sprint-schedule)

    | Sprint  | Scrum Owner  | Date |
    |---------|--------------|------|
    | ~~2020-20~~  | ~~Parishrut~~  | ~~9/30 - 10/06~~ |
    | ~~2020-21~~  | ~~Surendra~~  | ~~10/07 - 10/20~~ |
    | ~~2020-22~~  | ~~Derick~~  | ~~10/21 - 11/03~~ |
    | ~~2020-23~~  | ~~Yoshie~~  | ~~11/04 - 11/17~~ |
    | ~~2020-24~~  | ~~Dixsie~~  | ~~11/18 - 12/01~~ |
    | ~~2020-25~~  | Nicole  | ~~12/02 - 12/15~~ |
    | 2020-26  | Sukanya  | 12/16 - 12/29 |

1. Sprint planning will occur every other Tuesday from 8:00 AM - 10:00 AM Central (6:30 PM IST), the day before the sprint end, and will include three meetings. The separate meetings for designers and front-end developers will rotate every other sprint.

    | Duration| Who | Description |
    |---------|-----|-------------|
    | 30 minutes | Entire Team | Review current sprint item |
    | 45 minutes | Designers | Review prioritized design stories for next sprint |
    | 45 minutes | Front-end Developers | Review prioritized development stories for next sprint |

1. We have a casual design team playback every week to reach alignment and create transparency in the work being completed.

1. We will use open Slack channels that contain more team members when discussing or asking questions about the GUI to provide transparency into the GUI work to the broader team
    - Post new story kick-off announcements
    - Post any topic that would be relevant to the larger team
    - Limit use of private team slack channel to design team only focused conversations

1. We will use GitHub as the primary source of truth whenever possible to minimize where a team member must look to find pertinent information about a GUI feature
    - Internal conversation in Slack channels will be added with a short description and a link to the thread
    - Intellectual property or proprietary information will be added to a Box note, which we will provide a link to in the GitHub story, along with a short description
    - Stories need to have enough information for anyone to understand the problem being solved, references to how the solution was determined and any dependencies

### Designers

1. No visual - No meeting
    - Need a visual to test with users or we don't schedule the session
    - Always have an ugly wire or visual to easily convey complex problems or solutions

1. The primary way to communicate design changes with the community is through the email list. Any information that is relevant to the story should be added to the GitHub story.



### Front-end Developers (FEDs)
1. We will dedicate time daily to the code review needs of their scrum team as well as to the community in order to keep the code fresh and minimize merge conflicts that bottle-neck the development process.

1. We will acknowledge all comments in a code review either by responding or using the `ack` or `done` checkbox to let the reviewers know the comment was considered or acted upon. 

1. Story owner (person assigned to story) is responsible for resolving merge conflicts in their code reviews. Team members will ask permission prior to handling any merge conflicts or pushing any changes to another developers patchset. 

1. When a developer from outside of IBM has requested a change to the community agreed upon design, the we will set up time to review the changes with the UX designers during the weekly casual playback to assure the UI implementation is consistent with existing/agreed upon patterns.

1. We will show our work for design sign-off during the weekly playback once our story has is ready for review and moved to the under review pipeline.


## Definition of Done
Our work is considered complete and can be closed when:

1. A research story has been completed and an ugly wire is ready for the design phase

1. A design story has a prototype that has been tested with end-users and validated with Subject Matter Experts (SME)

1. The prototype has been shared with the OpenBMC community using the OpenBMC email list and as [Design Review Project story in the webui-vue repo](https://github.com/openbmc/webui-vue/projects/1)

1. A FED has coded the work and presented the finished product to the design team for sign-off

1. The code has been reviewed and merged to either the downstream or upstream branch

## Design Story Workflow

### Story Progress
1. Stories will be assigned and moved to the `Sprint +1` pipeline during bi-weekly sprint planning
    - Unassigned stories in Sprint +1 can be picked up by any team member if they have completed their sprint commitment

1. Stories will be added to the `Current Sprint` pipeline when the story is being actively worked and discussed at the daily scrum

1. When a `UI Research` or `UI Design` story is complete, it will be added to the `Under Review' pipeline until the stories for the next phase are created. Once that story has been created, the design story will be closed.

1. `FED` stories are added to the `Under Review` pipeline when:
    - The Gerrit review has been created
    - The `Resolved by <link to review>` has been added to the GitHub story
    - Reviewers have been assigned to the Gerrit review

### Blocked Stories
A story that cannot move forward will:
- Be associated the blocked story in ZenHub
- Have a`Blocked` label
- Contain relevant information about why the story is blocked

## Invision workflow
Details for each section can be found in the [Invision usage box note](https://ibm.box.com/s/8e575omkvlao2z4em0sqem7zlnpiysjg) 

### Style Guide
For documentation purposes, as FEDs implement updates to the BS library, they consult these screens using the Inspect feature to fulfill design updates to the products library of component

### Usability Testing
For testing purposes. All screens being user-tested should be added to this project so that the research team has a designated project to find each flow they are helping test. Each flow is broken out into a "section" populated with low-to-mid-fidelity screens.

### Release
This is for hand-off, final flows, and documentation purposes organized by features as "sections". All flows in this project are considered code-ready and high-fidelity. This is the standard the FED's will try to develop to, so try to cover all instances a user might see in this project.

### Concepts & Backlog
For storing future functionality and new ideas to explore or test at a later date.
Personal Scratchpad (Optional) - Use this for any quick ideas and anything you want to share and keep track of more than just a screenshot.

### Comments and feedback
- Comments and feedback on the workflows should be added to the GitHub story
- Invision comments will be added to the GitHub story if they have a historical value avoiding any unnecessary data entry

## OpenBMC [webui-vue repo](https://www.github.com/openbmc/webui-vue) design review story
1. [Create a story](https://github.com/openbmc/webui-vue/issues/new?assignees=&labels=enhancement&template=design-review.md&title=) when the design has a use case and is ready for community feedback
1. Add the story the the [`Design Review` project](https://github.com/openbmc/webui-vue/projects/1)
1. Each iteration of the design should be in a new comment and include:
    - A title with the feature name and iteration number. For example, `Date and Time - Iteration 2`
    - Any description or information required to help clarify the changes to the community
    - A screenshot for each screen in the workflow
1. When the design has been implemented by the front-end developer, add the GitHub story link to the Gerrit review
1. The story stays in the `In Progress` column of the `Design Review` project until the story has met our [`Definition of Done`](#definition-of-done).
