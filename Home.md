Steps to send email for the day:

1. Drop image folder into Documents -> _headshot-emailer. This is where all of the headshots for that day need to be. Name the folder Output_DATE, where DATE is today's date.

2. Open Terminal app from your taskbar

3. type:

`    cd Documents`

`    cd _headshot-emailer`

4. see what will happen by issuing a dry run of the command:

`    ./headshot_emailer Output_DATE -d`

In above, replace DATE with today's date

5. If you are satisfied with that, run it without -d:

`    ./headshot_emailer Output_DATE`

6. Enter email password when prompted

That should be it!