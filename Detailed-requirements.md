## Functional requirements

## Use case #1

**Related requirements:** [Functional requirement #1](https://github.com/snemvalts/mits.ee/wiki/Project#1-as-an-admin-i-want-to-be-able-to-change-the-contents-of-the-text-on-the-mits-website-so-that-i-can-update-the-constantly-changing-info)

**Related mockups:** [CMS](https://github.com/snemvalts/mits.ee/wiki/Mockups#cms)

**Initiating Actor:** Admin

**Actor’s Goal:** Adding a paragraph of text to a certain section of the page.

**Participating Actors:** Admin

**Preconditions:**
* The system is up and running.
* The initiating actor has admin account access.
* The section exists on the webpage.

**Postconditions:**
* The section has an additional paragraph of text.

**Flow of Events for Main Success Scenario:**
1. Login as admin.
2. Open up CMS.
3. Add desired paragraph.
4. Save changes.

**Flow of Events for Extensions (Alternate Scenarios):**
1. Actor does not have access to the admin account.
2. Admin discards the changes.


## Use case #2

**Related requirements:**
[Functional requirement #2](https://github.com/snemvalts/mits.ee/wiki/Project#2-as-an-admin-i-want-to-be-able-to-customize-html-for-some-pieces-of-textcontent-so-that-i-can-change-the-information-on-the-website-when-the-underlying-info-changes)

**Related mockups:** [CMS](https://github.com/snemvalts/mits.ee/wiki/Mockups#cms)

**Initiating Actor:**
Admin

**Actor’s Goal:**
Adding or changing a section of a website’s HTML code

**Participating Actors:**
Admin

**Preconditions:**
* System is up and running.
* Have admin account access.

**Postconditions:**
* New HTML tags have been added to the website.

**Flow of Events for Main Success Scenario:**
1. Login as admin.
2. Open up CMS.
3. Three options:
4. Add desired HTML code.
5. Delete desired HTML code.
6. Change desired HTML code.
7. Save changes.

**Flow of Events for Extensions (Alternate Scenarios):** 
1. Actor does not have access to admin account.
2. Admin discards the changes.

## Use case #3

**Related requirements:** 
[Functional requirement #3](https://github.com/snemvalts/mits.ee/wiki/Project#3-as-an-admin-i-want-to-be-able-to-change-the-pictures-and-names-of-our-team-so-that-when-the-team-changes-we-can-easily-change-the-info-on-the-website)

**Related mockups:** [CMS](https://github.com/snemvalts/mits.ee/wiki/Mockups#cms)

**Initiating Actor:**
Admin

**Actor’s Goal:**
Changing the staff pictures and names.

**Participating Actors:**
Admin
Preconditions:
* The system is up and running.
* The initiating actor has admin account access.

**Postconditions:**
* The new staff’s names and images are up on the website.

**Flow of Events for Main Success Scenario:**
1. Login as admin.
2. Open CMS.
3. Find the section with staff info.
4. Replace old names and images with new ones.
5. Save changes.

**Flow of Events for Extensions (Alternate Scenarios):** 
1. Actor does not have access to admin account.
2. Admin discards the changes.

## Use case #4

**Related requirements:**
[Functional requirement #4](https://github.com/snemvalts/mits.ee/wiki/Project#4-as-an-admin-i-want-to-be-able-to-change-the-sponsors-so-that-when-the-sponsors-change-we-can-change-them-out-on-the-website-as-well)

**Related mockups:** [CMS](https://github.com/snemvalts/mits.ee/wiki/Mockups#cms)

**Initiating Actor:**
Admin

**Actor’s Goal:**
Editing sponsors from the sponsor list.

**Participating Actors:**
Admin

**Preconditions:**
* The system is up and running.
* The actor has admin account access.

**Postconditions:**
* The new sponsor is on the list of sponsors’ logos.
* The old sponsor is not on the list of sponsors’ logos.

**Flow of Events for Main Success Scenario:**
1. Login as admin.
2. Open up CMS.
3. Three options:
4. Add desired sponsor logo and name
5. Delete desired sponsor logo and name
6. Change desired sponsor logo and name
7. Save changes

**Flow of Events for Extensions (Alternate Scenarios):**
1. Actor does not have access to admin account.
2. Admin discards the changes.

## Use case #5

**Related requirements:**
[Functional requirement #5](https://github.com/snemvalts/mits.ee/wiki/Project#5-as-an-admin-i-want-to-change-and-add-events-to-the-website-so-that-people-are-up-to-date-with-our-events)

**Related mockups:** [Events](https://github.com/snemvalts/mits.ee/wiki/Mockups#events)

**Initiating Actor:**
Admin

**Actor’s Goal:**
Adding, changing or deleting an event to the webpage.

**Participating Actors:**
Admin

**Preconditions:**
* The system is up and running.
* Initiating actor has admin account access.

**Postconditions:**
* Event has been added.
* Event has been deleted.

**Flow of Events for Main Success Scenario:**
1. Login as admin.
2. Open up CMS.
3. Three options:
4. Add desired events.
5. Delete desired events.
6. Change desired events.
7. Save changes.

**Flow of Events for Extensions (Alternate Scenarios):** 
1. Actor does not have access to admin account.
2. Admin discards the changes.

## Use case #6

**Related requirements:**
[Functional requirement #6](https://github.com/snemvalts/mits.ee/wiki/Project#6-as-a-developer-of-the-website-i-want-deployments-to-be-automated-so-that-they-can-be-deployed-faster-and-more-safely)

**Initiating Actor:**
Admin

**Actor’s Goal:**
System is deployed without admin’s input.

**Participating Actors:**
Admin

**Preconditions:**
* System is up and running.
* System is configured correctly.

**Postconditions:**
* System is deployed.

**Flow of Events for Main Success Scenario:**
1. Make a pull request to the master branch.
2. Merge the branches.

**Flow of Events for Extensions (Alternate Scenarios):** 
1. Make a pull request to the master branch.
2. Pull request is not approved due to incorrect code.

## Use case #7

**Related requirements:**
[Functional requirement #7](https://github.com/snemvalts/mits.ee/wiki/Project#7-as-an-admin-i-want-there-to-be-a-test-environment-so-that-i-can-test-out-changes-i-make-to-the-website-from-the-admin-portal)

**Initiating Actor:**
Admin

**Actor’s Goal:**
Testing changing contents of the website

**Participating Actors:**
Admin

**Preconditions:**
* System is up and running.
* Initiating actor has admin access.

**Postconditions:**
* The website with new content is displayed in a test environment but not on the actual online website.

**Flow of Events for Main Success Scenario:**
1. Login as admin.
2. Open up CMS.
3. Change content on the website.
4. Choose ‘test’.

**Flow of Events for Extensions (Alternate Scenarios):** 
1. Actor does not have access to admin account.
2. The new content is displayed on the online website.

## Non-functional requirements

## Use case #8

**Related requirements:**
[Non-Functional requirement #1](https://github.com/snemvalts/mits.ee/wiki/Project#1-as-an-admin-i-want-the-project-to-stay-written-in-nodejs-so-that-i-dont-need-to-rewrite-the-project)

**Initiating Actor:**
Admin

**Actor’s Goal:**
Write code in NodeJS.

**Participating Actors:**
Admin

**Preconditions:**
* Has have repository on their machine.
* Has installed Node dependencies.
* Has built the project.

**Postconditions:**
* Admin has written code in NodeJS.

**Flow of Events for Main Success Scenario:**
1. Open editing tool.
2. Write code.

**Flow of Events for Extensions (Alternate Scenarios):**
1. Written code is not in NodeJS.

## Use case #9

**Related requirements:**
[Non-Functional requirement #2](https://github.com/snemvalts/mits.ee/wiki/Project#2-as-an-admin-i-want-the-database-to-continue-to-be-mongodb-so-that-i-dont-need-to-relearn-the-project-structure)

**Initiating Actor:**
Admin

**Actor’s Goal:**
Manage database in MongoDB.

**Participating Actors:**
Admin

**Preconditions:**
* Actor has repository on their machine.
* Has installed Node dependencies.
* Has built the project.

**Postconditions:**
* Admin has managed database in MongoDB.

**Flow of Events for Main Success Scenario:**
1. Open the project.
2. Open the database.
3. Options:
4. Add items to the database.
5. Delete items from the database.
6. Change items in the database.

**Flow of Events for Extensions (Alternate Scenarios):** 
1. Errors on building the project.
2. Admin does not use MongoDB.

## Use case #10

**Related requirements:**
[Non-Functional requirement #3](https://github.com/snemvalts/mits.ee/wiki/Project#3-as-an-admin-i-want-my-edited-content-to-appear-on-the-site-5-seconds-after-confirming-changes-at-least-95-of-the-time-so-that-the-website-doesnt-stay-outdated)

**Initiating Actor:**
Admin

**Actor’s Goal:**
Changed content appears on website within 5 seconds.

**Participating Actors:**
Admin

**Preconditions:**
* System is running
* Initiating actor has access to admin account

**Postconditions:**
* Website contents have changed.

**Flow of Events for Main Success Scenario:**
1. Login as admin.
2. Open up CMS.
3. Change the contents of the website.
4. Save changes.

**Flow of Events for Extensions (Alternate Scenarios):** 
1. Actor does not have access to admin account.
2. Admin discards the changes.
3. Updated website was not displayed after 5 seconds.

## Use case #11

**Related requirements:**
[Non-Functional requirement #4](https://github.com/snemvalts/mits.ee/wiki/Project#4-as-a-developer-i-want-the-backend-code-of-the-server-to-be-transformed-by-babel-so-that-i-can-enable-newer-features-in-the-future)

**Initiating Actor:**
Admin

**Actor’s Goal:**
Enable a new feature.

**Participating Actors:**
Admin

**Preconditions:**
* User has the repository on their machine.

**Postconditions:**
* The new feature is added.

**Flow of Events for Main Success Scenario:**
1. User writes a new feature.
2. The user has Babel transform the back-end code.

**Flow of Events for Extensions (Alternate Scenarios):**
1. The user did not have Babel transform the code, the feature cannot be added.

## Use case #12

**Related requirements:**
[Non-Functional requirement #5](https://github.com/snemvalts/mits.ee/wiki/Project#5-as-a-developer-i-want-the-project-to-use-a-linter-so-that-the-programming-errors-are-found-and-fixed-as-quickly-as-possible)

**Initiating Actor:**
Admin

**Actor’s Goal:**
Linter shows if code is written correctly and well.

**Participating Actors:**
Admin

**Preconditions:**
* Actor has repository on their machine.
* Has installed Node dependencies.
* Has built the project.

**Postconditions:**
* Linter shows error/warnings if there are any.

**Flow of Events for Main Success Scenario:**
1. Open project.
2. Make changes to the code.
3. Lint the project.

**Flow of Events for Extensions (Alternate Scenarios):** 
1. User did not lint the project to see errors/warnings.

## Use case #13

**Related requirements:**
[Non-Functional requirement #7](https://github.com/snemvalts/mits.ee/wiki/Project#7-as-an-admin-i-want-the-hosting-provider-to-continue-to-be-university-of-tartus-virtual-servers-so-that-we-do-not-have-to-find-another-provider)

**Initiating Actor:**
Admin

**Actor’s Goal:**
Website is hosted by University of Tartu.

**Participating Actors:**
Admin

**Preconditions:**
* Admin has access to the university server.

**Postconditions:**
* Website is deployed on university server.

**Flow of Events for Main Success Scenario:**
1. Get access to UT server.
2. Deploy website on server.

**Flow of Events for Extensions (Alternate Scenarios):**
1. Actor does not have access to UT server.




