Currently we're only providing instructions for installing R on Mac OS X, but if you are using Windows or Linux, please let us know and we can add instructions for you, too!

# Mac OS X

Installing R and RStudio should be fairly straightforward, all you have to do is follow the steps below. In short, we will download the R programming language onto our machines, followed by the RStudio development environment, and finally install some wonderful packages.

And if you run into any issues, feel free to reach out to Chris (@chriscardillo) in the Code For Philly Slack.

## Step 1: Install R

You can install R for Mac OS X from The [Comprehensive R Archive Network (CRAN)](https://cran.r-project.org/bin/macosx/). I recommend installing the latest possible version (R 4.x), but if your OS is older (less than 10.13), then you will need to install R 3.6.3.

Simply click the link (e.g. `R-4.0.2.pkg`) to download the package, then open the .pkg on your machine and follow instructions to download R.

## Step 2: Install RStudio

RStudio is the standard development environment for writing R code. You can download the latest version of RStudio from [RStudio](https://rstudio.com/products/rstudio/download/#download). There should be a large blue button that says "DOWNLOAD RSTUDIO FOR MAC", but if not, if you look down the page a bit further, you should see an installer for `macOS 10.13+`. Click either of those two things to download the .dmg onto your machine. Next, open the .dmg and drag the RStudio icon into your Applications folder.

You should now be all set up to use R and RStudio! Search for RStudio in your Applications folder and open it up, you should see something similar to this:

![RStudio Example](https://rstudio-education.github.io/hopr/images/hopr_aa01.png)

## Step 3: Install Packages

Now that you are in RStudio, it should be easy to install packages. There is a small chance you will run into an issue here, but we will tackle it if you do.

In RStudio, there is a little `>`, this is where you can input your code. For fun, if you've never done this before, type `2 + 2` and hit Enter. You will get a result of 4. Fun.

We are going to try and install a package called `devtools`. We do this with the command `install.packages("devtools")`. So type `install.packages("devtools")` and hit Enter. If all goes well, once everything's done running, you should see the little `>` again. Now try to import the `devtools` package using the command `library(devtools)`.

If you have an error message, you most likely don't have openssl installed on your machine. See the section **`brew install openssl`** below to fix your issue, then come back here to install the rest of the packages we'll use.

If you see no error messages, you are good to go, and we will download a few more packages now.

Let's install some more packages with the following commands.

- `install.pacakges("tidyverse")`
- `install.pacakges("janitor")`
- `install.pacakges("rio")`

There are lots of R packages, but these are enough to get us started.

### `brew install openssl`

If you are reading this section because you could not install the `devtools` package, read on. Otherwise skip to the next section.

It's likely you don't have openssl installed, so you'll have to install [Homebrew](https://brew.sh/), then run the command `brew install openssl` to get openssl. The good news is you only have to run two commands **IN YOUR TERMINAL**, the install command from [Homebrew](https://brew.sh/), then the `brew install openssl` command. The bad news is that it can take some time, so be patient and make a cup of tea.

After you have successfully run `brew install openssl`, go back to RStudio and try to run `install.packages("devtools")` again. If it runs and you can successful import the package with the command `library(devtools)`, install the other R packages above. If you are still having trouble, reach out to Chris (@chriscardillo) in the Code For Philly Slack.

## Bonus: Some Better RStudio Configurations

Congratulations on making it to the end of the installation process! I wanted to briefly include some settings that I find make RStudio a lot more enjoyable. You will have to access the Global Options in RStudio by clicking "Tools" in the top navbar (*all* the way at the top), and then clicking "Global Options" (the last option available in Tools). After clicking it, you should now be looking at something like this.

![RStudio Global Options](https://blog.rstudio.com/2020/02/18/rstudio-1-3-preview-configuration/global-options.png)

Here are some settings I like. I will use the format `[Right-hand menu] -> [Top menu]` to refer to each section/subsection of preferences.

- General -> Basic (This is what you first see in Global Options by default, as displayed above)
    - Untick every box except maybe "Restore most recently opened project at startup" and "Automatically notify me of updates to RStudio"
    - Set "Save workspace to .RData on exit" to "Never"
    - Click Apply!

- Code -> Display
    - Untick "Show margin"
    - Click Apply!

- R Markdown -> Basic
    - Untick "Show output inline for all R Markdown documents"
    - Click Apply!

- Appearance
    - Pick an editor theme that suits your style and preference. I prefer "Tomorrow Night 80s", because it is dark and easy on the eyes.
    - Click Apply!

--

Now you are really ready for the code-alongs! If you had any trouble with the instructions above, or have any other feedback, don't hesitate reach out to Chris (@chriscardillo) in the Code For Philly Slack.