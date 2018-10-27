Apache Tomcat/Coyote JSP engine 1.1
8080 portunda Tomcat’in çalıştığı görülmektedir. Login ekranına brute-force saldırısı ile username ve password öğrenilebilir. Bunun için msfconsole ‘ da yer alan auxiliary/scanner/http/tomcat_mgr_login yardımcı modülünü kullanacağız.
 
Yukarıdaki resimde de görüldüğü gibi username : tomcat , password : tomcat olarak bulunmuştur. Şimdi ki aşama 8080 portuna gidip bulduğumuz username ve password ile login olmak.
 
Giriş yaptıktan sonra http://192.168.1.104:8080/manager/html/list adresine gidiyoruz. ( IP adresini kendinize göre düzenlemeniz gerekmektedir. ) Açılan sayfada aşağıya indiğimizde WAR file deploy edebildiğimiz görülmektedir. 
 
Şimdi yapmamız gereken msfvenom ile bir yük oluşturup buraya deploy etmek. Daha sonra ilgili portu dinlemeye alıp deploy ettiğimiz yükün tetiklenmesini sağlayarak shell almak. Hemen msfvenom ile bir yük oluşturalım.
 
Şimdi exploit/multi/handler ile 7007 portunu dinleyelim.

NOT : exploit/multi/handler ‘ a msfvenom ile hangi payload’ı kullandıysak, LHOST olarak hangi hostu ve LPORT olarak hangi portu ayarladıysak o verilmelidir!
 
Şimdi dinleme işlemini gerçekleştiriyoruz. Bir sonraki adım oluşturduğumuz war uzantılı dosyayı deploy edip tetiklemek olacaktır.
 
Yukarıda da görüldüğü gibi tetikleme sonucunda Shell almış olduk. Şuanda düşük yetkili bir kullanıcı ile sistemde Shell aldığımız görülmektedir. Sıradaki işlem Local Privilege Escalation’dur.
 
Uname -a yaptığımızda 3.13.0-32-generic görülmektedir. İnternette yapılan araştırma sonucunda bir adet Local Privilege Escalation exploit’i bulunmuştur.
https://www.exploit-db.com/exploits/37292/
 
Yukarıdaki resimde yaptıklarımı sırasıyla anlatayım. Uygun bir exploit’i bulmuştuk bunu download etmek ve çalıştırmak için /tmp dizinine geçtim. Peki neden /tmp dizinine geçtim onu açıklayayım.
/tmp dizini özel bir dizindir. Bu dizine her kullanıcı indirme işlemi yapabilir ve her kullanıcı kendi indirdiği dosyadan sorumludur ve kendi indirdiği dosyayı çalıştırabilir. İşimi şansa bırakmamak için direkt olarak o dizine geçip Local Privilege Escalation exploit’ini oraya indirdim. 
Exploit c dili ile yazılmıştı ve çalıştırabilmem için derlemem gerekiyordu bunu da gcc ile halletmiş oldum. Daha sonra chmod ile çalıştırma yetkisi vererek ./37292 ile çalıştırdım ve ROOT oldum.
