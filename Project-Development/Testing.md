[[_TOC_]]

# Unity - Logic Tests
[Unity Test Framework](https://docs.unity3d.com/Packages/com.unity.test-framework@1.1/manual/index.html) **(UTF)**

## Format

Roy Osherove's naming strategy:  
`MethodName_StateUnderTest_ExpectedBehavior`

| Assert Methods           |
|--------------------------|
| AreApproximatelyEqual    |
| AreEqual                 |
| AreNotApproximatelyEqual |
| AreNotEqual              |
| IsFalse                  |
| IsNotNull                |
| IsNull                   |
| IsTrue                   |

## Setup
You can install the package using Unity's built in Package Manager. Search for Test, in the Unity Registry, and install Test Framework.

To access the UTF in the Unity Editor, open the Test Runner window; go to `Window > General > Test Runner`.

![image](uploads/e2dddfb30ba38da7f21e06a2be2fa2e5/image.png)

In the **Test Runner** window, there is a tab for Edit Mode and Play Mode.

## Edit Mode
Edit Mode Tests are only run in the Unity Editor, not during runtime.

### Create a new Test
Before Creating a test, you need to create a test assembly.  
In the Edit Mode tab, click the **Create Test Assembly Folder** button.

![image](uploads/811662ed50c17942031a4c3fda746fc8/image.png)

Once created, you can create a new test by clicking the **Create Test Script in current folder** button in the same window  
You can also create test scripts by navigating to `Assets > Create > Testing > C# Test Script`  
Now you’ll see two sample tests in the Test Runner window:

![image](uploads/2bfe155092197364ae4df2897ca7e694/image.png)

### Running a Test

To run a test, you need to double-click on the test or test fixture name in the Test Runner window.

You can also use one of the buttons on the top bar, Run All or Run Selected. As a result, you’ll see the test status icon changed and a counter in the top right corner updated:

![image](uploads/867ae986db4b69a5368d5d092a72b26b/image.png)

You may also use a context menu option Run, right-click on any item in the test tree to have it run.

![image](uploads/9afb5825022b7daba1abad735a73b3b4/image.png)

### Overview of Tests Included
Empty

## Play Mode
Player Mode Tests can be run in a player or the editor and test code at runtime.

# SpringBoot - Database Tests

## About the framework

## Running the test

## Overview of Tests Included
*Testing all methods in the controller*

### User Tests
 - GET - get all users
   - OK - given a list of users, return all users with HTTP response OK
   - NO_CONTENT - given an empty list of users, return HTTP response NO_CONTENT
   - INTERNAL_SERVER_ERROR - If null is passed to the sever return HTTP response INTERNAL_SERVER_ERROR
 - GET - get user
   - OK - Given a UUID of a user, return that user
   - NOT_FOUND - Given another, unassigned, UUID, return HTTP response NOT_FOUND
 - POST - create user
   - CREATED
   - INTERNAL_SERVER_ERROR
 - PUT - update user
   - OK
   - NOT_FOUND
 - DELETE - delete user
   - ACCEPTED
   - INTERNAL_SERVER_ERROR
 - GET - get user buildings
   - OK
   - NO_CONTENT
 - POST - update user buildings
   - FORBIDDEN
   - OK
   - CREATED
   - INTERNAL_SERVER_ERROR

### Models tests
 - GET - get all models
   - OK
   - NO_CONTENT
   - INTERNAL_SERVER_ERROR
 - GET - get model
   - OK
   - NOT_FOUND
 - POST - create model
   - OK
   - INTERNAL_SERVER_ERROR
 - PUT - update user
   - OK
   - NOT_FOUND
 - DELETE - delete user
   - ACCEPTED
   - NOT_FOUND

### Friends
 - GET - get friends
   - OK
   - NOT_FOUND
 - POST - make friends
   - OK
   - NO_CONTENT
 - DELETE - delete friends
   - OK
   - NO_CONTENT