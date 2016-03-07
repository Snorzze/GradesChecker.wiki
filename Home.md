## Welcome to the GradesChecker wiki!

### What is GradesChecker?
GradesChecker was developed especially for the University Heilbronn. It is possible that it runs with other institutions which runs the HIS Online-Portal **but was never tested**!
The script checks for you if there is a new grade inserted in your transcript of records. For that it connects to the HIS Online-Portal (currently available at [https://stud.zv.hs-heilbronn.de/](https://stud.zv.hs-heilbronn.de/), download your transcript of records and saves it locally on your hard drive as an XML-File.

### How does the notification works?
GradesChecker uses the [PushBullet](https://www.pushbullet.com/) service. For that you have to create an account at their website and download the App wherever you want to receive the notification. After that you have to create an accesstoken for the script (see Installation). The script doesn't provide a functionality to choose a special device to receive the notification. So please be aware that every device you've registered will receive it!

### Installation
GradesChecker needs three things from you. Your **username** (normally your LDAP), your **password** (don't worry, it's just saved on your loacal machine and isn't used for anything else than the login process for the HIS Online-Portal) and your **accesstoken** from your PushBullet account.

    # Edit these information with your credentials and your accesstoken from PushBullet
    username="username"
    password="password"
    accessToken="accesstoken"