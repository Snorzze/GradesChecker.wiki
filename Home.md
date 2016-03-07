## Welcome to the GradesChecker wiki!

### What is GradesChecker?
GradesChecker is a bash-script and was developed especially for the University Heilbronn. It is possible that it runs with other institutions which runs the HIS Online-Portal **but was never tested**!
The script checks for you if there is a new grade inserted in your transcript of records. For that it connects to the HIS Online-Portal (currently available at [https://stud.zv.hs-heilbronn.de/](https://stud.zv.hs-heilbronn.de/), download your transcript of records and saves it locally on your hard drive as an XML-File.

### How does the notification works?
GradesChecker uses the [PushBullet](https://www.pushbullet.com/) service. For that you have to create an account at their website and download the App wherever you want to receive the notification. After that you have to create an accesstoken for the script (see Installation). The script doesn't provide a functionality to choose a special device to receive the notification (yet). So please be aware that every device you've registered will receive it!

### Installation
First of all download the script to a folder on your machine (and if you want the MotD file. It looks great, i guarantee ^^).  
```shell
wget https://insertme.de
```
Now GradesChecker needs three things from you. Your **username** (normally your LDAP), your **password** (don't worry, it's just saved on your loacal machine and isn't used for anything else than the login process for the HIS Online-Portal) and your **accesstoken** from your PushBullet account. You have to insert them quite at the beginning of the script. For that edit the script with `vi`, `nano` or which editor you prefer and change the information below:
```shell
# Edit these information with your credentials and your accesstoken from PushBullet
username="username"
password="password"
accessToken="accesstoken"
```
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
  </grades>
```