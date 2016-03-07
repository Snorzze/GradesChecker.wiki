First of all download the script to a folder on your machine (and if you want the MotD file. It looks great, i guarantee ^^).  
```shell
wget https://raw.githubusercontent.com/Findus1994/GradesChecker/master/Script/checkGrades.sh https://raw.githubusercontent.com/Findus1994/GradesChecker/master/Script/MotD.txt
```
Now GradesChecker needs four things from you. Your **username** (normally your LDAP), your **password** (don't worry, it's just saved on your loacal machine and isn't used for anything else than the login process for the HIS Online-Portal), your **accesstoken** from your PushBullet account and the **installation path** where you downloaded the script. To receive an accesstoken from PushBullet, just log in into PushBullet, go to _My Account_ and press the Button _Create Access Token_. You have to insert the information quite at the beginning of the script. For that edit the script with `vi`, `nano` or which editor you prefer and change the information below:
```shell
# Edit these information with your credentials and your accesstoken from PushBullet
username="username"
password="password"
accessToken="accesstoken"
installationPath="${HOME}/CheckGrades/"
```
Please be sure to add the last `/` by your installation path. Otherwise the script will produce errors!
Now make it executable with
```shell
chmod +x ./checkGrades.sh
```
and run it with 
```shell
./checkGrades.sh
```
You should get an output like this and receive your first notification on your device:
```
Author: Maximilian Westers (mwesters@stud.hs-heilbronn.de)
Version: 2.0

Keine Ältere Datei gefunden! Initialer Download wird durchgeführt!

-------------------Daten hohlen-------------------
Login wird durchgeführt...[DONE]
ASI wird extrahiert...[DONE] (4BYKFIaxG3fHzj4MErz4)
Lade Noten...[DONE]
Session wird invalidiert...[DONE]

-------------------Daten Formatieren------------------
Extrahieren der Daten in XML-File...[DONE]
Initialer Download abgeschlossen!
```
  
Congratulation! Your installation is now ready to be used. As you can see if you type in `ls` there is a new XML-file with the actual date. It saves your grades converted in an XML-format. If you want to you can use it for whatever you want ^^ The format looks like the example below:

```xml    
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
  <grades>
    <exam>
      <number>
        11111
      </number>
      <grade>
        2.0
      </grade>
      <name>
        Examname
      </name>
    </exam>
  </grades>
```

Continue with [Automation](Automation)