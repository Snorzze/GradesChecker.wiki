### Automation
After installing the script and running the initial download you can just run the script manually to compare your grades by inserting
```shell
./checkGrades.sh
```
A much more pleasant way to get your grades checked automatically is using Cronjobs (for more information see [here](https://de.wikipedia.org/wiki/Cron)). These jobs are running time controlled. So for example you can define your machine to check your grades every hour. To setup, simply log in to your local machine and type
```shell
crontab -e
```
to create a new cronjob for your local user.
Now insert the information you want to. **But please note:** The HIS Online-Portal at the University Heilbronn is shut down over night. For that we will define our machine to check just between 6 and 22 o'clock. Another problem is, that the HIS Online-Portal could be reeeeaaaaly slow! So I recommend to not check your grades more than every five minutes! So for example we will create a cronjob for checking every 15 minutes:
```shell
# m h  dom mon dow   command
*/15 6-22 * * * /home/pi/checkGrades/checkGrades.sh >> /home/pi/checkGrades/checkGrades.log
```
A short explanation:  
`*/15` says we want to check every 15 minutes  
`6-22` says we want to check between 6 and 22 o'clock  
`*` says we want to check every day of month, every month and every day of a week  
`/home/pi/checkGrades/checkGrades.sh >> /home/pi/checkGrades/checkGrades.log` runs the command and saves the output in a log file. So we can look that everything works fine. **Please be sure** to change the paths to your installation! Note: It will not display the MotD in the log file which is not bad because we don't need it there ;)

Now just wait till you got a quarter of an hour. You will now see that there is a new file in the directory called checkGrades.log. Show it with `cat` on the terminal and you will see, that the script is working. Wait for it to get finished (After the cleanup) and you can see what the script did.

Now your machine is fully set up for checking your Grades and will notify you if you got a new one.

If you have any problems with the automation feel free to open an Issue!