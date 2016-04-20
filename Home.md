Survey reader application written in ruby
=================================


Design of this application
-----------------------------------

This console application is written in **ruby**. This application follows the **command design pattern**. I chose this pattern because reading (or writing) survey's are more like real world actions/commands. For example: Read Survey Command takes an receiver which in our case is SurveyCSVAnalyser and then command executes a method on this receiver. This gives us the flexibility of generating new commands and use these commands with different receivers (such as JSON file reader etc)

Instructions to execute this application
-----------------------------------------------------
### Software requirements:


>- ruby 2.1 or above
>- bundler (bundler.io)


### Execution:

> - Unzip the project folder into a local folder.
> - Open a console and navigate (cd) into above project folder.
> - Type the following commands in order. **Note:** Please wait until the previous commands finishes successfully before typing next command otherwise program might not run as expected.
>  - bundle install
>  - ruby run.rb
		>  -- On prompt, Enter questions file path eg: example-data/survey-1.csv
		>  -- On prompt, Enter survey file path eg: example-data/survey-1-responses.csv
		> -- **Important Note:** The path to files should be relative to the project directory. Best way is to copy the files into example-data folder in this project directory and test from there.

####Sample output:
```
Total number of survey submitted 5
Participant percentage is at 84%
Average of rating Question 1: I like the kind of work I do.  is 4.6
Average of rating Question 2: In general, I have the resources (e.g., business tools, information, facilities, IT or functional support) I need to be effective.  is 5.0
Average of rating Question 3: We are working at the right pace to meet our goals.  is 5.0
Average of rating Question 4: I feel empowered to get the work done for which I am responsible.  is 3.6
Average of rating Question 5: I am appropriately involved in decisions that affect my work.  is 3.6
```

### Test Runner:
This application is using rspec for unit tests. To run tests type the following in the console inside the project directory:
```
rspec
```

###Test Coverage:

In this application for test coverage, simplecov gem has been used. After the tests runs successfully, the simplecov gem generates a code coverage report under /coverage folder. Go into /coverage (via windows explorer or browser) and open index.html.

###Code analyzer

I am using rubocop as code analyzer for my application. 

**Please note:** I am totally aware of the couple of issues rubocop raises with my code. It is something to do with couple of methods complexity. These methods are not that complex to be honest. We need to keep in mind that these tools are there for our help, and these settings can be adjusted in .rubocop.yml file, so even though the rubocop complained about my methods, I have left these (2) methods refactoring for next time as exercise.

To run rubocop, simply type the following in the console inside the project directory:
```
rubocop
```

