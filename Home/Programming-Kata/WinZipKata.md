# WinZipKata - An Exercise in Clean Code

Project: https://github.com/egnomerator/WinZipKata

This document is supplemental--it's purpose is to provide some explanation of the work throughout this project.

## Commit history

- [2666a30](https://github.com/egnomerator/WinZipKata/commit/2666a30ace734bd9ea339fcfcf325e10b74703c6) - Initial setup
- [0466930](https://github.com/egnomerator/WinZipKata/commit/04669304b1cb7ac35c5ce11cc98507e0bdb1e3d5) & [e401931](https://github.com/egnomerator/WinZipKata/commit/e401931357781318a6762538ba29cd0c156d4b61) - in both of these commits i'm experimenting with Project "Renaming"
    - **[add notes on what i learned]**
- [f5defb8](https://github.com/egnomerator/WinZipKata/commit/f5defb848eee32065f7f327f2e0054c1917aa9ed) - Added first failing test
    - here the test calls a method that doesn't even exist yet, `ValidateParentPath();`
    - (also in this commit i added a directory structure with test data in the test project)
- [e41f080](https://github.com/egnomerator/WinZipKata/commit/e41f08008f6ebe06eba98db4e85220a963d7b6cf) - i created the method simply returning true
- [201a9a0](https://github.com/egnomerator/WinZipKata/commit/201a9a0aa3ac5309dc47eef0f33606cf6e5ad789) - i added the second failing test
    - this test expects false, since the path doesn't exist
- [0bc6232](https://github.com/egnomerator/WinZipKata/commit/0bc62327b9fef1dc06006ddfb7c99c0eb036ae1c) - now all tests pass: i updated the method to actually return wether the directory exists
- [18a22bd](https://github.com/egnomerator/WinZipKata/commit/18a22bdfd540da75f1ccebdba3acfa881ece4611) - added 3rd test which fails: this test expects false, because an "Output" child folder exists within the given folder path
    - in this commit i also did a little bit of clarifying variable renaming and test renaming
- [a9c4a07](https://github.com/egnomerator/WinZipKata/commit/a9c4a070d2363d0e7b25fa8a31134f794a25a93d) - made all tests pass
    - here i updated the method to ensure that BOTH
        - the given directory exists AND
        - the directory Doesn't contain a child folder called "Output"
    - the point of this test is to show that we won't process a given ParentPath if it contains an "Output" folder
        - this would indicate that processing has already been done on this path
        - (this is a "business rule" for this app)
- [6f6213f](https://github.com/egnomerator/WinZipKata/commit/6f6213ff64130612dfab47e39596844dbc907ba2) - in this commit i simply decided to add the OpenCover NuGet library for observing code coverage
    - I also installed the VS Extension AxoCover which integrates OpenCover into VS in a nice way
- [5bfacca](https://github.com/egnomerator/WinZipKata/commit/5bfacca99d1e6db1bb9e9e18aa8f49a06d666c3e) - **REFACTORING**
    - this commit was about refactoring while maintaining my passing tests
    - I created a `ParentPathValidator` class to encapsulate the validation behavior I defined with my tests
    - I created a new test class file for this class (`ParentPathValidatorTests`)
    - I moved the existing tests (along with setup/teardown) from my placeholder/sandbox test class into `ParentPathValidatorTests`
        - I updated these tests to use `ParentPathValidator` as SUT
    - I removed the validation code that was in my placeholder static `Zipper` class, since it's now where it should be
- [b3c1e73](https://github.com/egnomerator/WinZipKata/commit/b3c1e735376d499cc3bde4f500840bb1096df221) - added new failing test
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
- [e402bac](https://github.com/egnomerator/WinZipKata/commit/e402bac71695c754f064f2c35245a75380114794) - here i implemented the method so the test could pass
- [0e23a6a](https://github.com/egnomerator/WinZipKata/commit/0e23a6aed534b475ce6b22dbd01d16d9fbc3e2f0) - here i realized my mistake in moving the test data, so i put it back where it was
- [ae3762c](https://github.com/egnomerator/WinZipKata/commit/ae3762c8b08a8c35b060a848d1c1bedae2216d21) - i added a new test and it passed immediately
    - note: this showed that i didn't technically follow Uncle Bob's flavor of TDD to the letter when i wrote the method being tested
- [a69f172](https://github.com/egnomerator/WinZipKata/commit/a69f172bac5af59adc0944c537e7429e5022135d) - **REFACTORING**
    - this commit was about refactoring while maintaining my passing tests
    - similar to the earlier refactoring commit (5bfacca9)
    - i created a new `ZipValidator` class to encapsulate the behavior i had defined in testing
    - i created a new test class and made this new `ZipValidator` class the SUT
    - added new helper methods in the test Support class
    - renamed the `ValidateParentPath` method to `ParentPathIsValid` which seemed to be more readable as intuitively returning a boolean
    - renamed the not helpful `result` variable names to `isValid` in the parent path validation tests
- [b6f184b](https://github.com/egnomerator/WinZipKata/commit/b6f184b70dcba43914bed3a5d0d43aa17ff6bd9f) - added new failing test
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
- [da6f68b](https://github.com/egnomerator/WinZipKata/commit/da6f68b325fb738a7f51338206a3287419caf578) - made the failing test pass
    - and another refactoring step:
        - after making the failing test pass, i saw that the method i had just implemented could be reused in an existing method, so i refactored that method to use it
- [f13a544](https://github.com/egnomerator/WinZipKata/commit/f13a54479516306fa14d337a4b24e45e3a7fb92f) - added new failing test for zip functionality
    - i'd been using the `Zipper` class as a placeholder so far while i drafted tests until i had a group of tests that felt like a class, then move these tests into that new class
    - at this point i was ready to actually use the `Zipper` class, so i moved it to the Core project
        - and to this class i added my new method (not implemented) that i wanted to test
    - i also created a dedicated `ZipperTests` class with my new failing test
    - i also did a couple other odds-and-ends like variable renaming and adding the zip NuGet DotNetZip
- [89029dd](https://github.com/egnomerator/WinZipKata/commit/89029dd89d76a42d584b290000bd078afc4e66d2) - made the failing test pass
    - implemented the method, and renamed the test for clarity (made it match the method being tested)
- [f4bed1d](https://github.com/egnomerator/WinZipKata/commit/f4bed1dac4a4e01d83bc097579b3fd59396ce11e) - **REFACTORING**
    - this commit was about refactoring while maintaining my passing tests
    - the `Zipper` class was still static and i didn't want that
    - i updated the `Zipper` class to be instantiable and updated the test to instantiate it as SUT
- [a481e1d](https://github.com/egnomerator/WinZipKata/commit/a481e1dd56846c3f0c0bcc9cbc2397cd1eaccd10) & [5f58787](https://github.com/egnomerator/WinZipKata/commit/5f58787f9295020b678859c9300036f6f9669a15) - created new ParentPath class and failing tests
    - also updated a method name for clarity
- [b049495](https://github.com/egnomerator/WinZipKata/commit/b049495b14128285da71eac0c7cff938d27e6b4e), [6dd9724](https://github.com/egnomerator/WinZipKata/commit/6dd97245e0d583b2cf89a15f71b1fc0f8833cd89), [2d28e98](https://github.com/egnomerator/WinZipKata/commit/2d28e9810f645afe6cc4c335ac4da2cba8a38019) - made ParentPath tests pass
    - also added a UI update method, but this was prematurely written, and I remove it in later commit
- [a7e916a](https://github.com/egnomerator/WinZipKata/commit/a7e916adac39404a2fa55cf0f9cec19751dd61a3) - **REFACTORING**
    - moved tests to a new test class that was made specifically for testing the ParentPath class as SUT
- [7846316](https://github.com/egnomerator/WinZipKata/commit/784631606e03c0a5479d8800496172c7bdbfcf17)
    - removed unnecessary code including a method for updating the UI that was prematurely written


### Additional notes for last commits - need to clean this up and associate with the specific commits

- my `SubFolderTracker` class doesn't have a way to pass in SubFolders
- i started writing a test like this
```cs
[Test]
public void ShouldDetermineIsSubFolderProcessed()
{
    // setup
    var parentPath = Support.Fixture.ParentPath;
    var tracker = new SubFolderTracker();
    tracker.FindSubFolders(parentPath);

    // run
    var SUT = tracker;
    var isProcessed = SUT.IsSubFolderProcessed(1);

    // assert
    Assert.That(isProcessed, Is.True);
}
```
- but this is bad because i'm calling an SUT method that's being tested in another test
    - some future change to `FindSubFolders` could cause the method meant to test it to fail (good), but it could also cause this test to fail which we would never want since this test is meant to test `IsSubFolderProcessed`
- in the end i decided that my `SubFolderTracker` class shouldn't be responsible for finding the sub folders in the first place, it should be given a list of sub folders to track
    - this meant deleting the test for finding sub folders and updating the class


- and then a few more things occurred to me
    - i didn't want to pass in a list of `SubFolder` objects to the tracker, i'd rather pass in a list of `DirectoryInfo` objects or paths and have the tracker convert those internally to its list of `SubFolder` objects
    - i couldn't setup a test for the `IsSubFolderProcessed` method, because i couldn't setup the class's internal data (`SubFolder` list)
    - i just hadn't given sufficient thought to this class design yet, and probably was BDUF'ing (Big Design Up Front) trying to do to much designing ahead of time rather than starting with dirty code and then refactoring to something that more naturally made sense
- so i removed the `SubFolderTracker` class and its test class altogether


- a not on using new-is-glue for zip validator and zipper
    - these are used only in one method in the presenter
    - could still make sense to inject into Presenter
        - could still make sense to create interface to inject into Presenter
    - the parent path validator could have also just been new-is-glued bc it's used only in one place
    - the used-only-in-one place argument isn't strong, i'd normally inject, and create an interface
        - but this project is a side project and i just didn't take the additional steps
