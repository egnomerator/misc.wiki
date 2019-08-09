# WinZipKata - An Exercise in Clean Code

Project: https://github.com/egnomerator/WinZipKata

This document is supplemental--it's purpose is to provide some explanation of the work throughout this project.

## Commit history

- 2666a30a - Initial setup
- 04669304 & e4019313 - in both of these commits i'm experimenting with Project "Renaming"
    - **[add notes on what i learned]**
- e4019313 - Added first failing test
    - here the test calls a method that doesn't even exist yet, `ValidateParentPath();`
    - (also in this commit i added a directory structure with test data in the test project)
- e4019313 - i created the method simply returning true
- 201a9a0a - i added the second failing test
    - this test expects false, since the path doesn't exist
- 0bc62327 - now all tests pass: i updated the method to actually return wether the directory exists
- 18a22bdf - added 3rd test which fails: this test expects false, because an "Output" child folder exists within the given folder path
    - in this commit i also did a little bit of clarifying variable renaming and test renaming
- a9c4a070 - made all tests pass
    - here i updated the method to ensure that BOTH
        - the given directory exists AND
        - the directory Doesn't contain a child folder called "Output"
    - the point of this test is to show that we won't process a given ParentPath if it contains an "Output" folder
        - this would indicate that processing has already been done on this path
        - (this is a "business rule" for this app)
- 6f6213ff - in this commit i simply decided to add the OpenCover NuGet library for observing code coverage
    - I also installed the VS Extension AxoCover which integrates OpenCover into VS in a nice way
- 5bfacca9 - **REFACTORING**
    - this commit was about refactoring while maintaining my passing tests
    - I created a `ParentPathValidator` class to encapsulate the validation behavior I defined with my tests
    - I created a new test class file for this class (`ParentPathValidatorTests`)
    - I moved the existing tests (along with setup/teardown) from my placeholder/sandbox test class into `ParentPathValidatorTests`
        - I updated these tests to use `ParentPathValidator` as SUT
    - I removed the validation code that was in my placeholder static `Zipper` class, since it's now where it should be
- b3c1e735 - added new failing test
    - a lot happens in this commit, but it boils down to 2 things
        1. added a new failing test
            - this test was put in the placeholder test class to start defining behavior related to zipping
        1. refactoring/rearranging of test support code and test data
            - i created a test utilities project and referenced OpenCover from here (and removed OpenCover from the other project--only need one project to reference OpenCover)
            - i moved the setup/teardown code into a new `Support` class in the test utilities project
            - i also did a decent bit of test refactoring to utilize the `Support` class to hopefully make the tests a little cleaner
            - i moved the test data into the test utilities project
                - this was a mistake that i reversed in a later commit
                - i realized that moving the test data caused the existing tests not to know where the files were anymore
                    - interesting note, i made it through one commit before noticing this
                    - would have caught it immediately if i had ran all tests before my commit
- e402bac7 - here i implemented the method so the test could pass
- 0e23a6ae - here i realized my mistake in moving the test data, so i put it back where it was
- ae3762c8 - i added a new test and it passed immediately
    - note: this showed that i didn't technically follow Uncle Bob's flavor of TDD when i wrote the method being tested
- a69f172b - **REFACTORING**
    - this commit was about refactoring while maintaining my passing tests
    - similar to the earlier refactoring commit (5bfacca9)
    - i created a new `ZipValidator` class to encapsulate the behavior i had defined in testing
    - i created a new test class and made this new `ZipValidator` class the SUT
    - added new helper methods in the test Support class
    - renamed the `ValidateParentPath` method to `ParentPathIsValid` which seemed to be more readable as intuitively returning a boolean
    - renamed the not helpful `result` variable names to `isValid` in the parent path validation tests
- b6f184b7 - added new failing test
    - i added the failing unit test--this time i created the method but just didn't implement it
        - earlier times, i would write the unit test and not even create the method so it wouldn't even compile but i would commit anyway
        - this way is probably preferable
        - although if you commit early and often, these slight differences may not be something to worry about
        - but it's definitely better to be in the habit of making the code compile before a commit
        - regardless, this whole commit history is focusing on showing a progression through the process of achieving some level of clean code
    - added a couple new support class methods
        - interesting notes on the new Support class method `GetFolderName(string folderPath)`
            - this method uses `Path.GetFileName()` passing in the `folderPath`
            - given the name `GetFileName` i think i'm perhaps shoehorning the method for an unintended use
            - i'm trying to make up for it with the clear method name and parameter name, but maybe this is still bad practice
            - but it was interesting to find out that the `Path.GetFileName()` works this way
- da6f68b3 - made the failing test pass
    - and another refactoring step:
        - after making the failing test pass, i saw that the method i had just implemented could be reused in an existing method, so i refactored that method to use it
- f13a5447 - added new failing test for zip functionality
    - i'd been using the `Zipper` class as a placeholder so far while i drafted tests until i had a group of tests that felt like a class, then move these tests into that new class
    - at this point i was ready to actually use the `Zipper` class, so i moved it to the Core project
        - and to this class i added my new method (not implemented) that i wanted to test
    - i also created a dedicated `ZipperTests` class with my new failing test
    - i also did a couple other odds-and-ends like variable renaming and adding the zip NuGet DotNetZip
- 89029dd8 - made the failing test pass
    - implemented the method, and renamed the test for clarity (made it match the method being tested)
- f4bed1da - **REFACTORING**
    - this commit was about refactoring while maintaining my passing tests
    - the `Zipper` class was still static and i didn't want that
    - i updated the `Zipper` class to be instantiable and updated the test to instantiate it as SUT


