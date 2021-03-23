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

# Jacoco Code Coverage
![image](uploads/9e29659b23349c1d84a7c1bb149f3c6a/image.png)
![image](uploads/82cc46c45a6b7e4b5c51767d765fd58e/image.png)
![image](uploads/042aef831fdcfb01d52bcdbc1649fc39/image.png)