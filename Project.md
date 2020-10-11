## Project vision

**Why the system will be built. What problem it will solve or what opportunity is it meant to exploit?**
The system will be built to enable administrators to change content on the MITS website easily. We're also looking to automate deployments with a CI system, to modernise the codebase, and to create a test environment for the administrators to test changes to the MITS website.

**Who is going to use the system?**
The system is going to be used by administrators of MITS, who are looking to change content on the MITS website, without having to edit any templates and then having to create a pull request.

**What type of system will it be?**
It will be some additions to an already developed website server. 

**What will the system allow its users to achieve?**
It will allow the users to skip manually updating the changed info and appearance to the website.

## Functional requirements

[Detailed requirements](https://docs.google.com/document/d/1ZvTcbUpeJ5jdANBSIxkgGVnI5hapevXj90xp8szn_uw) Pages 1-7

### Editing the webpage
#### 1. As an admin, I want to be able to change the contents of the text on the MITS website, so that I can update the constantly changing info.
#### 2. As an admin, I want to be able to customize HTML for some pieces of text/content, so that I can change the information on the website when the underlying info changes.	 
#### 3. As an admin, I want to be able to change the pictures and names of our team, so that when the team changes, we can easily change the info on the website.
#### 4. As an admin, I want to be able to change the sponsors, so that when the sponsors change we can change them out on the website as well. 		
#### 5. As an admin, I want to change and add events to the website, so that people are up to date with our events.

### Systems
#### 6. As a developer of the website I want deployments to be automated, so that they can be deployed faster and more safely.
#### 7. As an admin, I want there to be a test environment, so that I can test out changes I make to the website from the admin portal. 

## Non-functional requirements

[Detailed requirements](https://docs.google.com/document/d/1ZvTcbUpeJ5jdANBSIxkgGVnI5hapevXj90xp8szn_uw) Pages 8-13

### Engineering
#### 1. As an admin, I want the project to stay written in NodeJS, so that I don't need to rewrite the project.
#### 2. As an admin, I want the database to continue to be MongoDB, so that I don't need to relearn the project structure.
#### 3. As an admin, I want my edited content to appear on the site 5 seconds after confirming changes at least 95% of the time, so that the website doesn't stay outdated.
#### 4. As a developer, I want the backend code of the server to be transformed by Babel, so that I can enable newer features in the future.
#### 5. As a developer, I want the project to use a linter, so that the programming errors are found and fixed as quickly as possible.

## Mockups



### Operations
#### 6. As an admin, I want the project to continue to use Docker for dev and live environments, so that it is easier to deploy on other machine.
#### 7. As an admin, I want the hosting provider to continue to be University of Tartu's virtual servers, so that we do not have to find another provider.
#### 8. As a developer, I want the template rendering system not to interact directly with the database, but to use an API to fetch needed values, so that the system is more modular.


## Project plan
### Roles
**Leader:** Sander Nemvalts

**Developers:** Magnus Paal, Eduard Rudi, Rasmus Lellep, Sander Nemvalts

**Technical contact within the project:** Jaagup Kümmel

We are all going to manage the project & issues equally 

### Communication means
We communicate with our customers through Facebook Messenger. We regularly discuss issues and questions that come up during our development.

### Work process

* The customer is going to understand what we build and how we're building it via communication, and our open GitHub repo (the customer has enough technical skill).
* We've already discussed the project, and we will present the requirements to them.
* Internally, we will build the software as a flat organization. The tasks will be assigned to others depending on whether it's their area of expertise, consulting with the assignee beforehand. The tests won't be written at first (the code won't be used extensively enough for this), though it may change. The code will be verified by co-developers with pull request reviews, at least 1 review from another person is required before merging the change.
* The project will be presented when we've completed at least one of the deliverables, and when we complete any more from them.
* We will gather feedback from the technical customer via active communication.
* Task will be done when it's merged to master.  

### Scope
* Create README highlighting the structure of the project, and guidelines how to build it.
* Use ESLint to lint the backend code.
* Use Babel to transpile the backend code.
* Setup GitHub Actions to build the project in CI.
* Setup CI to publish the project.
* Setup model for storing the HTML for the content (id, name, html).
* Setup admin portal UI for adding, editing the content.
* Setup an additional CSS system. 
* Setup test environment for being able to test changes.

