# US Squad 2

## Team Members
* [Gunnar Mills](https://github.com/gtmills) (Engineering Project Lead)
* [Derick Montague](https://github.com/derick-montague) (Design Project Lead)
* [Nicole Conser](https://github.com/nicoleconser) (Design Researcher)
* [Jandra Aranguren](https://github.com/jandraa) (User Experience Designer)
* [Ryan Arnell](https://github.com/ryanarnell) (User Experience Designer)
* [Dixsie Wolmers](https://github.com/dixsie) (Front-end Developer)
* [Yoshie Muranaka](https://github.com/yoshiemuranaka) (Front-end Developer) 
* [Mira Murali](https://github.com/miramurali23) (Front-end Developer) 

## Expertise
* Design Research
* User Experience Design
* Front End Development

## Social Contract
* We use ZenHub to create transparency and track the progress of our work
* We use a 15 minute time boxed daily scrum to discuss progress towards our sprint goal and most importantly any barriers impeding our progress.
* We share our work bi-weekly in the middle of the sprint with each other to reach alignment and create transparency in the work being completed.
* Communication about a story is documented in the Github issue. 
* Any important information discussed outside of the Github issue, e.g. via slack, scrum, or face to face conversation, the story owner will update the Github issue.
* Front End Developers will allocate an hour a day to code reviews.
* Front End Developers will review screens designed by community members with the design team to assure design consistency.

### Design Story Workflow
#### Story Creation
* Find the GUI and/or Feature Epic the story will be associated with
* Create a new story using the `New Design Story` template (using the template will create the story with the `GUI` and `UI Design` labels)
* Add the Release Milestone
* Change the pipeline to `In Plan`
* Assign the Researcher and UX Designer (if known)

#### Story Progress
* New stories will start in the `In Plan` pipeline with the tag `GUI`
  * If the milestone is unknown or requires discussion, it should start in the `New` pipeline to be discussed during a future Sprint Planning session.
  * UX Design stories need the `UX Design` tag
  * UI Development stories need the `UX FED` tag
* Stories being *actively* worked on will be in the `Current Sprint` pipeline
* Stories that were pulled in to the current sprint during sprint planning, but are not yet **in progress** should remain in the `Sprint +1` pipeline until they are actively being worked on.
* If a design story has enough information that client-side development can begin, it will be closed and a new story will be created (if it doesn't already exist) with the tags `UI FED` and `Design Sign-off Needed` and moved to the `In Plan` for the next Sprint Planning session.
* When the FED work is complete, the story is moved to the `Under Review` pipeline waiting until Design has reviewed the completed work and the story has passed a code review.
* The design story will be moved to `Closed` following the code review and design sign-off

#### Blocked Stories
* A story that cannot move forward should reference the story it is dependent on
* Any blocker information needed by the team should be added to the story
* We will add the tag `User Feedback Needed` to indicate what is blocking the story from moving forward

### phosphor-webui Story Workflow
* Stories that are in the `ibm-openbmc` `Current Sprint` pipeline will be created in `phosphor-webui` repo:
  * When the story is ready for community feedback It will be added to the `Design Review` lane by a Repo maintainer. The designer should make that request after creating the story.
  * Design stories will not be added to the `phosphor-webui` repo if they do not require design feedback from the community. The goal of having the design story in `phosphor-webui` is to create transparency around IBM's design work and changes to the user interface.
* The story should contain:
  * Use case
  * InVision prototype link
  * Any specific information the community needs to understand to provide feedback
  * The information should be concise and easy to scan and consume
* The story creator will manage the story, adding and editing any information that a non-maintainer cannot. This information includes:
  * Tagging
  * Description updates after story creation

### Definition of Done
Our work is considered complete and can be closed when:
1. A design story has been researched and a valid use case has been defined
2. A prototype has been created and tested with real users and subject matter experts
3. The prototype has been shared with the OpenBMC community
4. A developer has coded the work and presented the finished product to the design team for sign-off
