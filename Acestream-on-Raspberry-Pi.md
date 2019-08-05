**Update 05/08/2019**

Since acestream engine will work only on a subscription base account. A new engine was modified to skip that:
https://t.me/s/AceStreamMOD .
I tested with [acestream_3.1.46](https://moromete.github.io/repository.moromete.addons/plugin.video.streams/acestream_3.1.46_Py2.7.16+_LinaroNDK_webUI_ARMv7.tar.gz) and it works OK on a raspberry pi 2
so you can download it directly from this repo if you don't want to use telegram. But new versions will be available only by telegram.

The steps to install are the same:
* wget https://moromete.github.io/repository.moromete.addons/plugin.video.streams/acestream_3.1.46_Py2.7.16+_LinaroNDK_webUI_ARMv7.tar.gz
* tar -xzf  acestream_3.1.46_Py2.7.16+_LinaroNDK_webUI_ARMv7.tar.gz
* nano .config/autostart.sh
* add the line:
* /storage/acestream.engine/acestream.start --client-console &
* save file by pressing Ctrl+x

***

Puteti instala pentru Raspberry Pi o varianta de acestream engine portata de pe Android.
https://github.com/sshmanko/acestream-armv7
Ssh pe Raspberry Pi apoi executati urmatoarele comenzi:

 wget https://github.com/sshmanko/acestream-armv7/archive/v3.1.24.tar.gz

tar -xzf  v3.1.24.tar.gz
 
Pentru pornirea automata a engine-ului  acestream

nano .config/autoexec.sh

adaugati urmatoarea linie :
/storage/acestream-armv7-3.1.24/acestream.start --client-console &

salvati fisierul Ctrl+x

In setarile addon-ului se alege la acestream engine external cu host 127.0.0.1 port 62062 