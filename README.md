# selim_vuraloglu_YODA_OTONOM_YAZILIM

# 1. Git ve GitHub Kullanımına Giriş​ terimleri açıklama

Repository (Depo)
Projenin tüm dosyalarının ve bu dosyalar üzerinde en baştan beri yapılan değişikliklerin tutulduğu ana klasördür.


Stage (Hazırlık Alanı)
Dosyalarda yaptığımız değişiklikleri kalıcı olarak kaydetmeden önce topladığımız bir bekleme alanı gibi düşünebiliriz.



Commit (Kayıt Noktası)
Stage alanına aldığımız değişikliklerin o anki halini bir etiket ve açıklama mesajıyla proje geçmişine kalıcı olarak sabitleeme işlemidir.



Branch (Dal)
Ana projedeki düzgün çalışan kodları riske atmadan, kenarda yeni bir özellik denemek veya hata düzeltmek için açtığımız bağımsız çalışma alanıdır.


Merge (Birleştirme)
Farklı bir branch üzerinde geliştirdiğimiz ve artık çalıştığından emin olduğumuz kodları tekrar ana dala (main) dahil etme işlemidir.


Pull (Çekme)
GitHub üzerindeki uzak depoda yapılan güncel değişiklikleri veya takım arkadaşlarımızın eklediği yeni kodları kendi bilgisayarımıza indirme işlemidir


Push (Gönderme)
Bilgisayarımızdaki yerel depoda aldığımız commit'leri GitHub üzerindeki uzak depoya yükleme işlemidir.



Pull (Çekme)
GitHub üzerindeki uzak depoda yapılan güncel değişiklikleri veya takım arkadaşlarımızın eklediği yeni kodları kendi bilgisayarımıza indirme işlemidir





# 1.Aşama Terminal Çıktısı

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git init
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint: 
hint: 	git config --global init.defaultBranch <name>
hint: 
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint: 
hint: 	git branch -m <name>
Initialized empty Git repository in /home/selim-vuraloglu/selim_vuraloglu_YODA_OTONOM_YAZILIM/.git/

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ echo "maksimum_hiz = 15" > makshiz.py
git status
git add makshiz.py
git commit -m "makshiz.py dosyasi eklnedi"
On branch master

No commits yet
t pull origin main komutuyla bilgisayarımdaki dosyaları en son hale eşitledim.
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	makshiz.py

nothing added to commit but untracked files present (use "git add" to track)
[master (root-commit) 73c5309] makshiz.py dosyasi eklnedi
 1 file changed, 1 insertion(+)
 create mode 100644 makshiz.py
 
selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git branch -M main

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git checkout -b branch1
Switched to a new branch 'branch1'

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git checkout main
git merge branch1
Switched to branch 'main'
Already up to date.t pull origin main komutuyla bilgisayarımdaki dosyaları en son hale eşitledim.

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git log --oneline --graph --all
* 73c5309 (HEAD -> main, branch1)t pull origin main komutuyla bilgisayarımdaki dosyaları en son hale eşitledim. makshiz.py dosyasi eklnedi
selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git remote -v
origin	https://github.com/selimvurlogluu/selim_vuraloglu_YODA_OTONOM_YAZILIM.git (fetch)
origin	https://github.com/selimvurlogluu/selim_vuraloglu_YODA_OTONOM_YAZILIM.git (push)
selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git push -u origin main
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Writing objects: 100% (3/3), 255 bytes | 255.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/selimvurlogluu/selim_vuraloglu_YODA_OTONOM_YAZILIM.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.


# 2.Aşama Takımlar Neden Git ve GitHub Kullanır


a.Dosya karmaşasını önler
versiyon kontrolü olmadıgında projeler kaeışırr.örn:kod_sonhali,kod_final vs.
değişiklik takibi sağlar Her commit kaydı; hangi satırın, kim tarafından, ne zaman ve hangi gerekçeyle değiştirildiğini kayıt altına alır
.
Geri dönüş imkânı sunar.Yeni eklenen bir özellik sistemi bozduğunda, manuel olarak hatalı satırları aramak yerine git revert veya git reset gibi komutlarla çalışan son sürüme saniyeler içinde dönülebilir
.

b.git ve github farkı
Git: Bilgisayarınızda yerel (local) olarak çalışan, dosyaların geçmişini ve sürümlerini takip eden dağıtık bir versiyon kontrol sistemidir
. İnternet bağlantısı olmadan da çalışır.

GitHub: Git ile yönetilen depoları (repository) bulut ortamında barındıran, ekip arkadaşlarının kodlarını birleştirmesini ve yönetmesini sağlayan web tabanlı bir platformdur
.
c.ekip çalışmasına katkıları
t pull origin main komutuyla bilgisayarımdaki dosyaları en son hale eşitledim.
Her ekip üyesi main dalındaki çalışan kodu bozmadan kendi dalında  bağımsız olarak geliştirme yapar
.
Ana koda ekleme yapmadan önce diğer ekip üyelerinn konrtol etmesini sağlar.


GitHub'ın proje yönetimi özellikleri
Issues: Yazılımdaki hataları (bug), eksiklikleri ve yapılacak görevleri kayıt altına alıp ilgili kişilere atamaya yarar
.Projects: Görevleri "Yapılacaklar", "Devam Ediyor" ve "Tamamlandı" gibi sütunlarda gösteren takip panosudur
.t pull origin main komutuyla bilgisayarımdaki dosyaları en son hale eşitledim.
README.md projenin vitrinidir (kurulum ve temel kullanım bilgilerini içerir); Wiki ise projenin detaylı teknik dokümantasyonunun ve mimari açıklamalarının tutulduğu alandır
.GitHub Actions: Kod depoya her gönderildiğinde (push) veya PR açıldığında otomatik testlerin çalıştırılmasını, kodun derlenmesini ve hata kontrolü yapılmasını sağlayan otomasyon (CI/CD) aracıdır.

d.Kulüp ve Öğrenci Takımları İçin Önemi

Kurumsal hafıza: Öğrenci takımlarında üyeler mezun olup ayrıldığında, kodların kişisel bilgisayarlarda kaybolmasını önler; tüm birikim ortak GitHub organizasyonunda kalır
.

Hızlı adaptasyon (Onboarding): Takıma yeni katılan bir üye, geçmiş commit mesajlarını, açık Issues kayıtlarını ve README/Wiki dokümanlarını okuyarak projenin nasıl çalıştığını kısa sürede kavrar

Birimler arası eşgüdüm: Algılama (sensör/kamera/LiDAR), karar verme (planlama) ve kontrol birimleri aynı proje üzerinde farklı dallarda eşzamanlı çalışıp modüllerini tek bir ana yapıda birleştirebilir
.

Sürüm işaretleme (Tag ve Release):t pull origin main komutuyla bilgisayarımdaki dosyaları en son hale eşitledim. Saha testlerinde sorunsuz çalıştığı doğrulanan yazılım sürümleri v1.0-saha-testi gibi etiketlerle (tag) işaretlenir; böylece araç bilgisayarına her zaman kararlı ve test edilmiş doğru sürüm aktarılır
. .

f.Dikkat Edilmesi Gerekenler ve .gitignore

Büyük dosyalar: Eğitim veri setleri, ROS bag kayıtları veya yapay zekâ model ağırlıkları (.pt, .onnx vb.) repoya eklenmemelidir; aksi halde depo boyutu şişer ve indirme/yükleme işlemleri kilitlenir.
Gizli bilgiler: API anahtarları, şifreler ve erişim token'ları asla repoya yüklenmemelidir; public (veya sızan) bir repoda bu bilgiler herkesin eline geçebilir.
Doğrudan main üzerinde çalışmak: Test edilmemiş kodları doğrudan main dalına göndermek tüm takımın çalıştığı ana yapıyı bozar..
gitignore rolü: Derleme çıktıları (build/, install/, log/), büyük veri dosyaları ve gizli yapılandırma dosyalarının Git tarafından takip edilmesini engelleyerek deponun temiz ve güvenli kalmasını sağlar.

# 5. Dokümanınızı Repo'ya Yükleme aşaması terminal çıktısı

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git checkout -b odev_2
Switched to a new branch 'odev_2'

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ mkdir odev_2

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ touch odev_2/ogrenciNo_odev_2.md

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git add odev_2/

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git commit -m "Ödev2 eklendi"
[odev_2 2c2d2c3] Ödev2 eklendi
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 odev_2/ogrenciNo_odev_2.md
 
selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git push -u origin odev_2
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 20 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (4/4), 386 bytes | 386.00 KiB/s, done.
Total 4 (delta 0), reused 0 (delta 0), pack-reused 0
remote: 
remote: Create a pull request for 'odev_2' on GitHub by visiting:
remote:      https://github.com/selimvurlogluu/selim_vuraloglu_YODA_OTONOM_YAZILIM/pull/new/odev_2
remote: 
To https://github.com/selimvurlogluu/selim_vuraloglu_YODA_OTONOM_YAZILIM.git
 * [new branch]      odev_2 -> odev_2
branch 'odev_2' set up to track 'origin/odev_2'.

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ 
​



