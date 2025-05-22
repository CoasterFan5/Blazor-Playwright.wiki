# Install and Setup

## BUnit
Setup [bUnit](https://bunit.dev/docs/getting-started/create-test-project.html?tabs=xunit) first, we can use this for unit testing

## Add Playwright
Either follow the [docs](https://playwright.dev/dotnet/docs/intro) or the instructions below

Next, we need to install [Playwright for Dotnet](https://playwright.dev/dotnet/). You can do this by running
```bash
dotnet add package Microsoft.Playwright.Xunit
```
in the tests project directory. We don't need to create a new project for playwright since we have one with xUnit and bUnit already for our other tests. This setup allows both end to end and unit tests.

Now build the project to generate some necessary playwright files:
```bash
dotnet build
```
Now, Playwright has done the useful task of adding a powershell script. If for some reason you have powershell installed, you can run the following:
```bash
pwsh bin/Debug/net8.0/playwright.ps1 install
```
However, most people don't have powershell installed. Rather than something clever, just install Powershell.
```bash
# Windows
winget install --id Microsoft.PowerShell --source winget
# MacOS
brew install --cask powershell
```
Wait but what if I use Linux? [You can figure it out](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-linux)

That concludes our installation and setup! Now we can begin writting tests!
