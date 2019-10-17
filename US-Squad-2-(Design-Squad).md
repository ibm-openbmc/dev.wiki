# US Squad 2

## Team Members
* [Gunnar Mills](https://github.com/gtmills) (Engineering Project Lead / Software Engineer)
* [Derick Montague](https://github.com/derick-montague) (Design Project Lead / Front-end Developer)
* [Nicole Conser](https://github.com/nicoleconser) (Design Researcher)
* [Jandra Aranguren](https://github.com/jandraa) (User Experience Designer)
* [Ryan Arnell](https://github.com/ryanarnell) (User Experience Designer)
* [Jen Spatz](https://github.com/jspatz1)(User Experience Designer / Design Researcher)
* [Dixsie Wolmers](https://github.com/dixsie) (Front-end Developer)
* [Yoshie Muranaka](https://github.com/yoshiemuranaka) (Front-end Developer) 
* [Mira Murali](https://github.com/miramurali23) (Front-end Developer) 

## Expertise
* Design Research
* User Experience Design
* Front-end Development

## Social Contract

* We share our work bi-weekly in the middle of the sprint with each other to reach alignment and create transparency in the work being completed.

* We will have weekly research synthesis meetings that all team members will attend.

* Github stories will have enough information for anyone to understand the problem being solved, references to how the solution was determined and any dependencies.
  * Any information defined above that is created or determined through communication in other methods, e.g. slack, email, sametime, should be added to the Github issue

* Code reviews are discussed first in the daily scrum (stand up) and developers will volunteer for a review and commit to a timeline for when it should be completed.

* Story owner (person assigned to story) is responsible for resolving merge conflicts in their code reviews. Team members will ask permission prior to handling any merge conflicts or pushing any changes to another developers patchset. 

* Front End Developers will will help design team members access screens designed by community members to assure the UI implementation is consistent with existing patterns.

## Definition of Done
Our work is considered complete and can be closed when:
1. A design story has been researched and a valid use case has been defined

2. A prototype has been created and tested with real users and subject matter experts

3. The prototype has been shared with the OpenBMC community

4. A developer has coded the work and presented the finished product to the design team for sign-off

5. The code has been reviewed and merged to either the downstream or upstream branch

## Design Story Workflow
### Story Creation
* Find the GUI and/or Feature Epic the story will be associated with
* Create a new story using the `New Design Story` template (using the template will create the story with the `GUI` and `UI Design` labels)
  * If the story is a UI development story, the `UI Design` tag should be replaced with the `UI FED` tag
* Add the Release Milestone
* Change the pipeline to `In Plan`
    * If the milestone is unknown or requires discussion, it should start in the `New` pipeline to be discussed during a future Sprint Planning session.
* Assign the Researcher and UX Designer (if known)

### Story Progress
* Stories that were pulled in to the current sprint during sprint planning, but are not yet **in progress** should live in the `Sprint +1` pipeline until they are actively being worked on.
* Stories being *actively* worked on will live in the `Current Sprint` pipeline
* If a `UI Design` story has enough information that UI development can begin, it will be closed and a new story will be created (if it doesn't already exist) with the tags `UI FED` and `Design Sign-off Needed` and moved to the `In Plan` pipeline for the next Sprint Planning session.
* When the FED work is complete, the story is moved to the `Under Review` pipeline waiting until Design has reviewed the completed work and the story has passed a code review.
* The design story will be moved to `Closed` following the code review and design sign-off

### Blocked Stories
* A story that cannot move forward should reference the story it is dependent on
* Any blocker information needed by the team should be added to the story
* We will add the tag `User Feedback Needed` to indicate when user feedback is blocking a story from moving forward

## phosphor-webui Story Workflow
* Design stories that are in the `ibm-openbmc` `Current Sprint` pipeline will:
  * Be created in `phosphor-webui` repo when the story is read for community feedback
  * Be added to the `Design Review` lane by a Repo maintainer. The designer should make that request after creating the story.
  * Not be added to the `phosphor-webui` repo if they do not require design feedback from the community. The goal of having the design story in `phosphor-webui` is to create transparency around IBM's design work and changes to the user interface.

* The story should contain:
  * Use case
  * InVision prototype link
  * Any specific information the community needs to understand to provide feedback
  * The information should be concise and easy to scan and consume
* The story creator will manage the story, adding and editing any information that a non-maintainer cannot. This information includes:
  * Tagging
  * Description updates after story creation
