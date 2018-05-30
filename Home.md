Steps to send email for the day:

1. Create a sub-directory of headshot-emailer/ where all headshot images for that day reside.
2. Open Terminal.app
3. cd headshot-emailer/
4. ./headshot_emailer dirname -d
In above, replace dirname with the name of the directory for that day
-d is a "dry run" that will show you what will happen if run against the directory named "dirname"
5. If you are satisfied with that, run it without -d:
./headshot_emailer dirname
6. Enter email password when prompted