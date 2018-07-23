Steps to send email for the day:

1. Drop image folder into Documents -> _headshot-emailer. This is where all of the headshots for that day need to be. Name the folder CONFERENCE_NAME_Output_DATE, where DATE is today's date. For example, ssn2018_Output_July25.

2. Open Terminal app from your taskbar

3. type:

`    cd Documents`

`    cd _headshot-emailer`

4. There are now CONFERENCE-SPECIFIC scripts to run. For ssn2018, run ssn2018. For planforward18, run planforward18. First, try a dry run. The general form is:

`    ./<conference_name> CONFERENCE_NAME_Output_DATE -d`

For example:

`    ./ssn2018 ssn2018_Output_July25 -d`

5. If you are satisfied with that, run it without -d. The general form is:

`    ./<conference_name> CONFERENCE_NAME_Output_DATE`

For example:

`    ./ssn2018 ssn2018_Output_July25`

6. Enter email password when prompted

That should be it!
