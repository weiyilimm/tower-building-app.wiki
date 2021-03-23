[[_TOC_]]

# SpringBoot - Database Tests

## About The Tests
A test directory contains unit tests for the application. These tests can be run from the configuration in intellij, or can be run using `mvn test` in command line.

### Format
Roy Osherove's naming strategy:  
`MethodName_StateUnderTest_ExpectedBehavior`

For the most part, the tests follow the format:
 - create mock data, e.g a mock user. This user does not actually get inserted into the database.
 - create a when condition, so when a function is called, your mock data can be returned.
 - test for either, the correct data is recieved, and or, the correct http response.

## Overview of Tests Included
Overall, 19 tests were included. The majority of these tests check for the correct http response from the controller methods.
Each test is linked specifically to a method and to a specific tests. If these tests did not check the http response, they would be checking the body - the data - of the response, for example, if you request a list of all users, then does it return a list of all users.

# Jacoco Code Coverage
The following was added to the pom.xml file to generate code coverage data.

```
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.6</version>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>prepare-package</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

Intellij can display the coverage data by  
`Run > Show Code Coverage Data`

![image](uploads/82cc46c45a6b7e4b5c51767d765fd58e/image.png)  
![image](uploads/042aef831fdcfb01d52bcdbc1649fc39/image.png)

Intellij can also generate an html report by  
`Run > Generate Coverage Report`

![image](uploads/babaad26703b52ac56c6fb78c97df3c2/image.png)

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