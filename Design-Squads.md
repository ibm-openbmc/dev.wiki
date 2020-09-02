* [Gunnar Mills](https://github.com/gtmills) (Engineering Lead / Software Engineer)
* [Derick Montague](https://github.com/derick-montague) (Design & FED Lead / Front-end Developer)

## US Squad 

* [Nicole Conser](https://github.com/nicoleconser) (Design Researcher)
* [Ben Bacon](https://github.com/benabacon) (UX / Visual Designer) _until end of Sprint 2020-18_
* [Dixsie Wolmers](https://github.com/dixsie) (Front-end Developer)
* [Yoshie Muranaka](https://github.com/yoshiemuranaka) (Front-end Developer) 

## India Squad

* [Parishrut Bhatia](https://github.com/ParishrutB) (User Experience Designer)
* [Priyanka Pillai](https://github.com/priyanka-pillai97) (User Experience Designer)
* [Sukanya Pandey](https://github.com/Srisuk) (Front-end Developer)
* [Surendra Neware](https://github.com/SurenNeware) (Front-end Developer)

## Expertise
* Design Research
* User Experience Design
* Visual Design
* Front-end Development

## Social Contract

### General Team

1. We have a casual design team playback every week to reach alignment and create transparency in the work being completed.

1. No visual - No meeting
    - Need a visual to test with users or we don't schedule the session
    - Always have an ugly wire or visual to easily convey complex problems or solutions

1. We will use open Slack channels that contain more team members when discussing or asking questions about the GUI to provide transparency into the GUI work to the broader team
    - Post new story kick-off announcements
    - Post any topic that woud be relevant to the larger team
    - Limit use of private team slack channel to design team only focused conversations

1. We will use GitHub at the primary source of truth whenever possible to minimize where a team member must look to find pertinent information about a GUI feature
    - Internal conversation in Slack channels will be added with a short description and a link to the thread
    - Intellectual property or proprietary information will be added to a Box note, which we will provide a link to in the GitHub story, along with a short description
    - Stories need to have enough information for anyone to understand the problem being solved, references to how the solution was determined and any dependencies

1. The primary way to communicate design changes with the community is through the email list. Any information that is relevant to the story should be added to the GitHub story, (see item #4 above).

### Front-end Developers (FEDs)
1. We will dedicate time daily to the code review needs of their scrum team as well as to the community in order to keep the code fresh and minimize merge conflicts that bottle-neck the development process.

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
### Story Creation
1. Find the GUI and/or Feature Epic the story will be associated with
1. Create a new story using the `New Design Story` template (using the template will create the story with the `GUI` and `UI Design` labels)
    - If the story is a UI development story, use the `New FED story` template
1. Add the Release Milestone
1. Change the pipeline to `In Plan`
    - If the milestone is unknown or requires discussion, it should start in the `New` pipeline to be discussed during a future Sprint Planning session.

### Story Progress
1. Stories that were pulled in to the current sprint during sprint planning, but are not yet **in progress** should live in the `Sprint +1` pipeline until they are actively being worked on.
1. Stories being *actively* worked on will live in the `Current Sprint` pipeline
1.  If a `UI Design` story has enough information that UI development can begin, it will be closed and a new story will be created (if it doesn't already exist) with the tags `UI FED` and `Design Sign-off Needed` and moved to the `In Plan` pipeline for the next Sprint Planning session.
1. When the Design story is being reviewed or awaiting feedback from users, the story is moved to the `Under Review` pipeline until the feedback has been received.
1. When a FED story has a pending Gerrit review, the story is moved to the `Under Review` pipeline until Design has reviewed the screens and the story has passed a code review.
1. Stories are closed when all requirements have been met and sign-off has been received by stakeholders

### Blocked Stories
* A story that cannot move forward should reference the story it is dependent on
* Any blocker information needed by the team should be added to the story
* We will add the tag `User Feedback Needed` to indicate when user feedback is blocking a story from moving forward

## Invision workflow 
WIP


#### Iteration version history
WIP

### Naming policy

#### Projects
Project names will mirror the release name. For example, `Rainier` is the name of our current project.

#### Sections
WIP


#### Screens
The screen naming convention will follow this naming pattern
WIP

### Comments and feedback
Comments and feedback on the workflows will be in a related GitHub story. Comments left in Invision that are relevant to the feature design and development efforts will be added to the related GitHub story.

## OpenBMC [webui-vue repo](https://www.github.com/openbmc/webui-vue) design review story
1. [Create a story](https://github.com/openbmc/webui-vue/issues/new?assignees=&labels=enhancement&template=design-review.md&title=) when the design has a use case and is ready for community feedback
1. Add the story the the [`Design Review` project](https://github.com/openbmc/webui-vue/projects/1)
1. Each iteration of the design should be in a new comment and include:
    - A title with the feature name and iteration number. For example, `Date and Time - Iteration 2`
    - Any description or information required to help clarify the changes to the community
    - A screenshot for each screen in the workflow
1. When the design has been implemented by the front-end developer, add the GitHub story link to the Gerrit review
1. The story stays in the `In Progress` column of the `Design Review` project until the story has met our [`Definition of Done`](#definition-of-done).

