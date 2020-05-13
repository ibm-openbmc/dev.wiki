* [Gunnar Mills](https://github.com/gtmills) (Engineering Lead / Software Engineer)
* [Derick Montague](https://github.com/derick-montague) (Design Lead / Front-end Developer)

## US Squad 

* [Nicole Conser](https://github.com/nicoleconser) (Design Researcher)
* [Ryan Arnell](https://github.com/ryanarnell) (User Experience Designer)
* [Ben Bacon](https://github.com/benabacon) (UX / Visual Designer)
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
* Front-end Development

## Social Contract

1. We share our work bi-weekly in the middle of the sprint with each other to reach alignment and create transparency in the work being completed.

1. We will have weekly research synthesis meetings that all team members will attend.

1. Github stories will have enough information for anyone to understand the problem being solved, references to how the solution was determined and any dependencies.
    - Any information defined above that is created or determined through communication in other methods, e.g. slack, email, SameTime, Invision comments, etc should be added to the Github issue
    - Any internal slack channels used for communicating about a specific story, should be added to the Github issue.

1. Code reviews are discussed in the daily scrum so that developers can volunteer for a review and commit to a timeline for when it will be completed.

1. Story owner (person assigned to story) is responsible for resolving merge conflicts in their code reviews. Team members will ask permission prior to handling any merge conflicts or pushing any changes to another developers patchset. 

1. When a developer from outside of IBM has requested a change to the community agreed upon design, the front-end developers will set up time to review the changes with the UX designers to assure the UI implementation is consistent with existing/agreed upon patterns.

1. The primary way to communicate design changes with the community is through the email list. Any information that is relevant to the story should be added to the Github story, (see item #3 above). An alternative is to add a link to the email list archive.

## Definition of Done
Our work is considered complete and can be closed when:
1. A design story has been researched and a valid use case has been defined

2. A prototype has been created and tested with real users and subject matter experts

3. The prototype has been shared with the OpenBMC community

4. A developer has coded the work and presented the finished product to the design team for sign-off

5. The code has been reviewed and merged to either the downstream or upstream branch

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
Each release will have a project folder to organize the release features. This folder will include the final design and iteration history.

### Feature sections
There will be a section for the current or final iteration and an archive section for each feature.

#### Current or Final Iteration
The current or final iteration sections should appear before the archive sections.

#### Iteration version history
To eliminate confusion, we will maintain the iteration history for each feature in an `archive` section. There should be a clear separation between the current iteration and previous iterations. Organizing the screens into separate feature sections helps to create this separation.

### Naming policy

#### Projects
Project names will mirror the release name. For example, `Rainier` is the name of our current project.

#### Sections
Section names will mirror the feature name and the iteration. For example, `Date and Time` is the section name for a feature focused on date and time settings. Each iteration will have its own section. The naming convention for sections is `Feature name` - `Iteration Number`. The first iteration of the Date and Time section would be named:

`Date and Time Settings - Iteration 1`

#### Screens
The screen naming convention will follow this naming pattern
1. `workflow sequence`
1. `feature name`
1.  `iteration number`

For example, the first screen in the third iteration for a feature titled date and time name would be named:

`01`-`date-and-time`-`03`.

### Comments and feedback
Comments and feedback on the workflows will be in a related Github story. Comments left in Invision that are relevant to the feature design and development should be present in the related Github story.

## OpenBMC [webui-vue repo](https://www.github.com/openbmc/webui-vue) design review story
1. [Create a story](https://github.com/openbmc/webui-vue/issues/new?assignees=&labels=enhancement&template=design-review.md&title=) when the design has a use case and is ready for community feedback
1. Add the story the the [`Design Review` project](https://github.com/openbmc/webui-vue/projects/1)
1. Each iteration of the design should be in a new comment and include:
    - A title with the feature name and iteration number. For example, `Date and Time - Iteration 2`
    - Any description or information required to help clarify the changes to the community
    - A screenshot for each screen in the workflow
1. When the design has been implemented by the front-end developer, add the Github story link to the Gerrit review
1. The story stays in the `In Progress` column of the `Design Review` project until the story has met our [`Definition of Done`](#definition-of-done).

