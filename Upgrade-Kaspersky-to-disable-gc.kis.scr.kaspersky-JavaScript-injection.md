How to stop http://gc.kis.scr.kaspersky-labs.com messages in the JavaScript console.

![](https://raw.githubusercontent.com/bobbingwide/react-SB/master/public/images/Kaspersky%20Network%20settings%20v17.0.0.611.jpg)

If you search for `disable gc.kis.scr.kaspersky` you are most likely to find 
http://superuser.com/questions/981959/how-to-disable-kaspersky-antivirus-javascript-injection.
The first answer says "There is a setting to disable script injection in the newest Kaspersky version ( > 16.0.1 )
".

When I tried to update my Kaspersky Total Security using the Update menu item the version became/remained at 16.0.0.614 (g).
I found I needed to download a new executable, from http://products.kaspersky-labs.com/english/homeuser/kav2016/kav16.0.1.445en-gb_full.exe

When I installed it, I let it search for more recent updates. The version that was installed was 17.0.0.611.
This had the **Inject script into web traffic to interact with web pages** checkbox. 
Deselecting the checkbox prevented Kaspersky from injecting the Javascript that sent requests to http://gc.kis.scr.kaspersky-labs.com

Jan 2019. I’ve got a new PC and new version of Kaspersky. And it’s reared its ugly head again. Deselecting the checkbox has been unsuccessful so far.
Note: it’s a new URL. Gc.kis.v2.whatever or some variation.




