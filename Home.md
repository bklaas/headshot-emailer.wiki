Steps to send email for the day:

1. Create a sub-directory of Documents/_headshot-emailer/ where all headshot images for that day reside.

2. Open a command-line terminal, which on a Mac is called Terminal.app

3. type:

`    cd Documents`
`    cd _headshot-emailer/`

4. see what will happen by issuing a dry run of the command:

`    ./headshot_emailer dirname -d`

In above, replace dirname with the name of the directory for that day

5. If you are satisfied with that, run it without -d:

`    ./headshot_emailer dirname`

6. Enter email password when prompted

That should be it!