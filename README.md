# Bison

Bouffalant! is a web application where users share observations of birds, and comment on them or propose another species.

## Link to web:
Azure link: https://bdsagroup01bison-gpbkd4aeeja0begf.denmarkeast-01.azurewebsites.net/

## Ethics:

### Week 1:
We promise not to copy any source code, nor documentation from any other groups, without the proper permission.
We also promise not to copy anything from other sources without being allowed, and if we get permission, we promise to link, where we got the resources from.

If we generate code from an AI, we promise to set the model as a co-author, understand the code fully and test if the generated code, is .NET 8 code.

### Week 2:
We have come to the conclusion, that we don't mind sharing our telemetry data with microsoft.
We collectively came to this conclusion, by asking eachother if we are comfortable with sharing their data, and not just  by a lazy decision.

### Week 3:
We came to the same conclusion with our test data, as last week's conclusion.

## 2.c Reflection:
How did the refactoring in 2.b affect adding tests compared to 2.a?

Since CSVDatabase became a singleton, we could no longer just create a fresh instance per test with "new CSVDatabase(path)". Instead, every test calls "GetInstance(path)", which returns the same shared instance regardless of which type/path was used before. GetInstance rebinds the current file path on each call, so tests stay isolated as long as each test uses its own temporary file. This made test isolation slightly less obvious than in 2.a, since the "one shared instance" behavior needs to be understood to trust that tests won't leak state into each other.

### Week 4:
There were no ethic decisions this week. : )


# Branch Protocol

When we are done with a new week, delete the old branches from current week - 1 week. Ie. Week 4 done, delete branches Week 3 and behind. 


## End-to-end tests (Playwright)
The end-to-end tests in test/BisonE2ETest use Playwright and run in a headless Chromium browser (no window is shown).
Playwright and Chromium are installed automatically the first time the tests run, so no manual setup is needed. 
An internet connection is required for that first download.

Run them with:
  ```bash
    dotnet test test/BisonE2ETest
  ```
If the automatic install fails, install the browser manually after building:
  ```bash
    pwsh test/BisonE2ETest/bin/Debug/net8.0/playwright.ps1 install chromium
  ```

## Run locally
Requires the .NET SDK 8.0

Download the zip file for your system (win, linux...) from the Releases page and unzip it. Then run the program.

```bash
cd Bison/src/Bison.Web
dotnet run
```
## Run all tests
Run this in the root of the repository.

```bash
dotnet test
```
