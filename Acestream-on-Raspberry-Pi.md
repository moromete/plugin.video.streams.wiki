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