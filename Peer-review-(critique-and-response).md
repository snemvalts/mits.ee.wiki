## Critique
Hey! We had a looksie at your repo and did a review, here are the results. :slightly_smiling_face:<br>
**Code review.** Some friendly remarks and suggestions. :blush:
* Project lacks structure, e.g. src/views folder has plenty of files that could be categorized into subfolders.
* adminController.js is very hard to read, file is waay too large (728 lines!). It would be much better if it was divided into multiple files.
* adminController.js such lines as 9, 21 and 22, try to avoid such comments in production code.
* admin.js names of endpoints could be in one language (now some in english and some in estonian).
* Commented code should be deleted if not used. E.g mits.ee/website/src/views/blog.hbs. It creates a big amount of unused code and makes harder to debug.
* Static content on the pages is hard-coded, e.g labels, buttons - that is not very good. It would be better to use config files with content pages => read next
* We could see i18n in the dependencies, it lets you add multi-language support to the project. It would be very nice if all static content was described in config files!
* ENV varialbes - all variables, which are used to set up connections or listening ports, should be defined in an independent .env file - that's a good practice (that you are using) but variables are not always read from it, for example in docker production docker-compose file webpage port (8080) is hard-coded. <br>
* Es-lint should work in order to prevent bugs and unused variables in the code. At the moment a lot of files contains es-lint ignore comments.
* Good practice is to end files with a new empty line - read here.<br>

**Installation test.** <br>
Installation process went smoothly and no issues were encountered. The only thing left unclear is why it was impossible to somehow create the mongo-data folder if it does not exist.<br>
**Acceptance test.** <br>
All the CMS functionality that has been implemented by now is working like described in the detailed functional requirements.<br>
**Repository structure** <br>
_Branches_<br>
First thing that we noticed was that there is no separation between develop branch and the master, so all new changes which have been approved go directly into master branch. Also, judging by branch names it is not clear what task the branch is related to (makes more difficult to track the progress).<br>
_Commits_<br>
Commit messages are in most cases meaningless. For example small fixes for deployment or tests hopefully fixed are not self-descriptive. Commit messages should describe what changes have been made in this particular commit.<br>

## Response
1. Project lacks structure, e.g. src/views folder has plenty of files that could be categorized into subfolders.
    * As we were not the creators of the original project and the customer did not specify that he wants to change to project structure, we have not changed it.
2. 
    * adminController.js is very hard to read, file is waay too large (728 lines!). It would be much better if it was divided into multiple files.
    * adminController.js such lines as 9, 21 and 22, try to avoid such comments in production code.
    * Commented code should be deleted if not used. E.g mits.ee/website/src/views/blog.hbs. It creates a big amount of unused code and makes it harder to debug.
        * We are not the creators of the original files, we did not start to change the structure, which may have led to bugs. We only added our CMS code. We also did not delete commented out code, as we do not know if the code is needed in the future.
3. Static content on the pages is hard-coded, e.g labels, buttons - that is not very good. It would be better to use config files with content pages => read next
    * Most of the website layout is not created by us, but by the original project creators.
4. We could see i18n in the dependencies, it lets you add multi-language support to the project. It would be very nice if all static content was described in config files!
    * It was installed before we started working on the project. The client has not specified about old dependencies.
5. ENV variables - all variables, which are used to set up connections or listening ports, should be defined in an independent .env file - that's a good practice (that you are using) but variables are not always read from it, for example in docker production docker-compose file webpage port (8080) is hard-coded.
    * Noted, we fixed this.
6. Es-lint should work in order to prevent bugs and unused variables in the code. At the moment a lot of files contain es-lint ignore comments.
    * es-lint ignore comments are only present where es-lint is unnecessary. It was only in couple of places, so it was easier to add the comment than config it.
7. Good practice is to end files with a new empty line - read here.
    * Most of the files end with a new line, otherwise the es-lint would yell at us. <br>

**Installation test** <br>
It was, because maybe someone wanted to put the mongo-data folder into a different directory, but we will add it to our build script. <br>
**Acceptance test** <br>
Everything is ok. 
<br>
**Repository structure** <br>
_Branches_ <br>
Since this is not the main branch/project, we forked it, so you could say that our whole project is the development branch. We mostly orientate around pull requests, branch names are not that important to us.<br>
_Commits_ <br>
Most of the time, only one person is working on one task, so it is not so important what commit messages we use and like we said above, we orientate mostly around pull requests. <br>
