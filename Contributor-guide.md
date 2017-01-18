## Introduction
The goal of the DMPRoadmap project is to provide the community with a reliable and stable platform for managing data management plans. This means that all development efforts should adhere to some basic tenets to ensure that the system remains stable and provides functionality for the community as a whole.

These guidelines are an attempt to ensure that we are able to provide the community with a reliable system, stable APIs, a clear roadmap, and a predictable release schedule. 

A contribution consists of any work that is voluntarily submitted to the project. This includes bug fixes, enhancements and documentation that is intended as an improvement to the DMP Roadmap system.

Any individual with a GitHub account may propose a Contribution by submitting a Pull Request (PR) to this project's '_**contributions**_' branch. The project team will evaluate each PR as time permits and communicate with the contributor via comments on the PR. We will not accept a contribution until it adheres to the guidelines outlined in this document. The team will then merge your contribution into the project and schedule it for the next upcoming release. 

## GitHub workflow
![GitHub Workflow ](https://github.com/DMPRoadmap/roadmap/blob/master/public/github-contributor-infographic-final.png)

* When you are ready to begin work on an enhancement or bug fix:
  * Fork the project (if you have not already) or rebase your fork so that it is up to date with the current repository's '_**master**_' branch
  * Create a new branch in your fork. This will ensure that you are able to work at your own pace and continue to pull in any updates made to this project. For example: ```> git checkout -b fix-plan-creation-js```
  * Make your changes in the new branch
  * When you have finished your work, make sure that your version of the '_**master**_' branch is still up to date with this project. Then merge your new branch into your '_**master**_' branch.
  * Then create a new Pull Request (PR) to this project's '_**contributions**_' branch in GitHub 
  * The project team will then review your PR and communicate with you to convey any additional changes that would ensure that your work adheres to our guidelines.

## Testing
First and foremost, all of the existing tests must pass before we accept your contribution. If your work has made a change to an object that results in failed tests then you should update those tests so that they are accurate. 

If you are adding a new feature to the system you must build out the appropriate tests before we will accept your contribution. For example, if I add a new field to the User table that stores the user's Twitter id, I should update the test/unit/users_test.rb Unit test. If my contribution included changes to the User Profile page that allowed the user to enter this new Twitter id then I should update the test/functional/registrations_controller_test.rb Functional controller test.

DMP Roadmap uses the Travis CI framework to verify that are tests are passing. When you create your PR you will see a note stating that the tests are pending. Check back after a few minutes to give the Travis system time to run its tests. 

**Please Note:** We will not review your PR until the tests are passing and GitHub notes that there are no merge conflicts

The original DMP Roadmap codebase did not include a full suite of tests. The project team team has been busy adding them in when we can but we still have a long way to go. The requirements mentioned above are in place for pieces of the system that already have tests. For example, if your work involves an enhancement to an existing controller that has no functional test in the current codebase, we do not expect you to write tests for the entire controller (although we would welcome the help!). In cases like this, we only ask that you write tests for the endpoints that you have updated.

We do not currently have testing for the UI components. We plan to add tests for these in the near future using a headless browser like PhantomJS. We welcome any contributors who are willing to begin work in this area!

Unit tests:
* The model can be Created, Read/Loaded, Updated and Deleted (CRUD)
* Required fields are required and that the model cannot be saved without those fields 
* Any other validations are working as expected (e.g. email address is in the email format)
* Associations are functioning properly. Use the helper methods in test/test_helper.rb
* All other functions that are defined within the model are tested 
* You should update or create the corresponding fixtures for the model you are testing

Functional Controller tests:
* The correct HTTP response was received (200 success, 302 redirect, 401 unauthorized, etc.)
* The user was redirected to the correct page (if applicable)
* All of the instance variables set within the controller were properly defined
* All flash messaging is correct

Integration tests:
* Complex workflows that involve multiple pieces of the system should have an integration test. This can include interaction with gem dependencies or external services. For example email, login/logout, etc. 

Helper/Service tests:
* Each method within the helper or service should be tested for both success and failure conditions

Routing tests:
New controller/API endpoints should have tests within the test/routing_test.rb 

General Notes and Advice:
* You should use the Rails URL and Path helpers instead of hard-coding them in your tests. (e.g. edit_plans_path(@plan) instead of '/plans/123/edit'
* You should use the I18n.t method to validate flash messaging rather than hard-coding messages in your tests
* You should include assertions that test both success and failure conditions

## Coding style/guidelines
We realize that every developer has their own style and we encourage a bit of individuality. However, we do impose some of the following rules to contributions to this project.

* Always look through the existing code to make sure you are not reinventing something that has already been done
* You do not need to comment every line of your code but we do expect to see inline comments explaining the intent of your if blocks and loops.
* We do not want to see Tab characters. Tabs should be converted to a double space. If you are working on a file that has Tabs already, please convert them for us before making your Pull Request
* If a line is going to go beyond 100 characters please break it out onto multiple lines. For example:
```ruby
# This is preferable 
users = [{email: @user.email, password: 'bAd_pas$word1', remember_me: true},
             {email: 'unknown@institution.org', password: 'password123', remember_me: true}]
# to this long line that requires scrolling
users = [{email: @user.email, password: 'bAd_pas$word1', remember_me: true}, {email: 'unknown@institution.org', password: 'password123', remember_me: true}]
```
* Method definitions should have a comment with a line separator like the example below that explains the purpose of the method and helps to create a visual separation within the code
```ruby
# My method does X
# ---------------------------------------------
def my_method

end
```