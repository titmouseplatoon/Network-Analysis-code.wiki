Coding for this project will be done on the version of R Studio you've downloaded on your computer then updates will be pushed into the repository.
To do this, you need to 
1. download R Studio onto your computer
2. Create a GitHub account
3. Link our GitHub Repository to your R Studio Application

OK, How To:

**1. Download R Studio Here: **
https://posit.co/download/rstudio-desktop/
*** Note: R (the actual code language) and R Studio (The UI you code in) are tow diffrent files- be sure to download both
**** you will work/code in R Studio NOT "R"

**2. Create a GitHub account Here: **
https://github.com/signup

You will need to be added to the Repository to push files to it, so....
when you have a username send it to Dr. Murphy **(tmurphy@trinity.edu)** and/or Hannah Baetge (hbaetge@trinity.edu) to be added as a collaborator
*** you should still be able to do step 3 before you are a collaborator... 

**3. Link our GitHub Repository to your R Studio Application** (steps explained by ChatGPT:)

a. Install Git on your computer (if not already)
> Windows → install Git: https (search “Git download”)
> Mac → Git is usually already installed

> > To check, open Terminal and run:
> > > git --version

b. Connect RStudio to GitHub

In RStudio:
> Open Tools → Global Options → Git/SVN
> > Make sure Git is detected
> > > If not, browse and set the Git executable path

c. Clone the Repo to Your Computer
Instead of creating files directly in GitHub…
In RStudio:
> File → New Project → Version Control → Git
> Paste your repo URL from GitHub (Our Link: https://github.com/titmouseplatoon/Network-Analysis-code)
> Choose a folder on your computer → Create Project
> > This makes a local RStudio project linked to GitHub.


d. Work Normally in R

You can now:
> make scripts like analysis.R
> create RMarkdown, notebooks, etc.
> run code in RStudio on your computer


***


Later: To Push Your Changes to GitHub:
> In RStudio → top right pane → Git tab

> Steps:
> > 1. Click Stage next to changed files
> > 2. Write a Commit Message
> > 3. Click Commit
> > 4. Click Push

Your work is now updated on GitHub

