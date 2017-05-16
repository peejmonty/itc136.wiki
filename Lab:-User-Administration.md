1. Who has logged in?  (via ssh and via the terminal)

    sudo less /var/log/auth.log
       Once I give me password the authorization list pops up

2. Who is currently logged in?
    
    Simply type who.
              It will tell you the current user directory and date they logged in

3. Disable a user
   
    usermod --expiredate 
          This command will allow you to expire a users password disallowing them access. 

4. Log a user out of your machine (without disabling their account... pretend they left for vacation and forgot to log out.)

    A very simple way to do this is simple use the command

   who -u
    This will give you the pid. 
  then use command
     kill "pid"

5. Remove a user from the system along with their home dir
   
    Once you've found the user 
     sudo userdel username

    to remove their directory.
       sudo rm -r /home/username

6. Stop all processes run by a user

     killall --user username

7. If you wanted a file to be automatically copied to the home dir of every new user you create, where would you put it?
     
     home directory. /etc

8. If you wanted a script to execute each time a user logged in, where would you put it?

     @ reboot /path

      
