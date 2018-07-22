# Liputan Kegiatan 4rd Meetup Komunitas CDEF di Indonesia Cloud

Pada Meetup kali ini atau tepatnya meetup ke-4 komunitas cyber defense diselenggarakan pada tanggal 20 April 2018 bertempat di kantor Indonesia Cloud, Menara MTH, Jl. MT Haryono Kav.23. Meetup kali ini mengangkat topik mengenai "Wanita Dalam Dunia Keamanan Informasi Indonesia" karena sekaligus bertepatan dengan peringatan Hari Kartini yang jatuh pada tanggal 21 April 2018. Hal ini cukup menarik karena hampir sebagian besar orang mengenal bahwa dunia keamanan siber maupun keamanan informasi lebih identik dengan kaum Adam, namun ternyata persepsi hampir sebagian besar orang selama ini salah karena banyak juga pegiat keamanan siber dan informasi yang  berasal dari kaum hawa. Hal inilah yang coba digali dalam meetup kali ini dalam sesi diskusi panel, untuk berbagi pengalaman, wawasan dan informasi serta memotivasi para pegiat keamanan informasi dan siber khususnya kaum hawa.

![](https://github.com/cdefcomm/meetup/blob/master/4th%20Meetup%20-%2020%20April%202018/Foto/POSTER.jpeg)

Alhamdulillah pada meetup kali ini antusiasme publik terhadap kegiatan komunitas CDEF semakin besar, hal ini tercermin dari jumlah peserta kegiatan yang semakin meningkat, terlebih untuk pegiat keamanan siber dan informasi dari kaum hawa. Pada kegiatan kali ini dibuka oleh perwakilan ID Cloud yang mengapresiasi komunitas CDEF atas partisipasi aktifnya dalam menginisiasi meetup rutin guna berbagi informasi dan pengalaman di bidang keamanan siber. 


Kemudian dilanjutkan dengan 2 sesi materi presentasi yang sangat menarik yakni dari pihak tuan rumah disampaikan oleh Ahmad Zam Zami yang mengangkat topic mengenai "How My Website Got Hacked" dan Mas Atik Pilihanto atau yang dikenal dengan Don Anto dengan mengangkat tema "Red Teaming : Emulating Advanced Adversaries in Cyberspace". Berikut ulasan dari kedua sesi presentasi tersebut.

## Sesi Materi

### Ahmad Zam Zami - "How My Website Got Hacked"
Materi pada sesi pertama ini langsung dibawakan oleh Ahmad Zam Zami selaku tuan rumah dari Indonesian Cloud. Topik yang diangkat cukup menarik yakni mengenai  bagaimana sebuah situs dapat diretas. Pada pemaparannya ia menjelaskan mengenai komputer forensik sebagai salah satu langkah penting yang perlu dilakukan untuk melakukan analisis bagaimana sebuah situs dapat diretas. Hal ini sangat penting karena melalui digital forensik kita dapat merekonstruksi aktifitas yang dilakukan oleh penyerang, memperoleh informasi atau bukti bagaimana kebijakan keamanan dilanggar atau adanya aktifitas ilegal
yang dilakukan terhadap sistem.

![](https://github.com/cdefcomm/meetup/blob/master/4th%20Meetup%20-%2020%20April%202018/Foto/AHMAD%20ZAM%20ZAMI.jpeg)

Salah satu hal yang menarik dari presentasi ini adalah Mas Zami, sapaan akrab Ahmad Zam Zami, membuat skenario insiden keamanan yang terjadi pada sebuah perusahaan, kemudian dijelaskan secara gamblang tahapan yang harus dilakukan untuk melakukan proses investigasi. Hal pertama yang harus dilakukan adalah meminta izin dari pemilik sistem, kemudian menyiapkan pertanyaan investigasi, mengumpulkan informasi sebanyak mungkin dan menyusun skenario dalam menentukan siapa yang patut dicurigai dari insiden tersebut. Beberapa proses yang umum dilakukan dalam proses investigasi tersebut diantaranya mendapatkan salinan hasil forensik untuk melakukan analisis, kemudian melakukan analisis baik file sistem, kata kunci tertentu serta timeline analisis. Kemudian upayakan untuk memulihkan seluruh file, baik berupa logs, scripts, file konfigurasi. Namun hal yang tak kalah penting adalah memulihkan file yang telah terhapus, karena file yang telah terhapus akan sangat berharga untuk menuntun proses investigasi, karena umumnya penyerang melakukan proses penghapusan setelah melakukan aksinya untuk menghilangkan jejak.

### Simak Lengkap Paparannya di URL berikut
https://www.youtube.com/watch?v=BJMIqVUHrSY 

### Atik Pilihanto - "Red Teaming : Emulating Advanced Adversaries in Cyberspace"

Sesi kedua kali ini Don Anto mengangkat tema mengenai bagaimana melakukan simulasi serangan yang dilakukan oleh penyerang tingkat lanjut di ranah siber melalui Red Teaming. Salah satu tujuan melakukan Red Teaming adalah kita dapat menguji bagaimana teknologi yang diterapkan dapat mendeteksi atau tidak serangan yang terjadi, kemudian bagaimana personil pengelola keamanan bereaksi terhadap serangan yang terjadi serta efektifitas keseluruhan proses orkestrasi keamanan.

![](https://github.com/cdefcomm/meetup/blob/master/4th%20Meetup%20-%2020%20April%202018/Foto/DON%20ANTO.jpeg)

Mengapa bagi yang menggeluti Blue Team sangat penting untuk memahami attack kill chain pada proses Red Teaming, tentunya agar pihak blue team dapat menghentikan salah satu rantai kill chain dari proses penyerangan, sehingga dengan diputusnya rantai kill chain ini maka tujuan atau objective penyerangan tersebut dapat dihentikan atau tujuan penyerangan untuk memperoleh target dapat digagalkan.

![](https://github.com/cdefcomm/meetup/blob/master/4th%20Meetup%20-%2020%20April%202018/Foto/KILL%20CHAIN.jpeg)

Tahapan pertama dalam attack kill chain tersebut adalah Initial Recon, dimana penyerang atau Red Team melakukan riset terhadap organisasi target untuk menentukan vector serangan. Misalnya informasi yang dikumpulkan pada tahap ini adalah nama pegawai, alamat e-mail, nomor telepon, jabatan, sosial media dan lainnya. Salah satu hal yang dilakukan umumnya melakukan penelusuran terhadap event yang diadakan oleh perusahaan, publikasi riset yang dilakukan oleh organisasi. 

Kemudian setelah melakukan initial recon maka tahap berikutnya adalah membangun infrastruktur serangan seperti halaman situs palsu untuk melakukan aksi sosial engineering untuk memperoleh informasi kredensial dari personil yang ditarget, C&C untuk menerima informasi dari infrastruktur atau target yang berhasil disusupi, exploits dan (simulasi) malware untuk membypass sistem keamanan pada sisi endpoint.

Tahapan berikutnya adalah eksploitasi (Exploit), yakni tahapan untuk men-deliver exploit (aplikasi publik, server publik, sosial engineering dan penetrasi secara fisik). Namun sayang karena terbatasnya waktu pemaparan om Don Anto harus diakhiri pada tahapan exploit, tapi tenang materi lengkapnya tetap dapat teman-teman unduh melalui halaman ini.

### Simak Lengkap paparannya di URL berikut
https://www.youtube.com/watch?v=vct2OiElDZM

## Diskusi Panel Peran Wanita Dalam Keamanan Siber

Kemudian acara dilanjutkan dengan sesi Diskusi Panel dengan menghadirkan 3 narasumber yakni Normis Sisilya, Elisabeth Damayanti (Bu Ibeth) dan Dyah Inastra. Pada sesi ini menghadirkan tiga generasi Srikandi pelaku keamanan siber di Indonesia. Dalam sesi pembuka Bu Ibeth menyampaikan sejarah bagaimana beliau pertama kali terjun ke dunia keamanan siber, dimana darah keamanan sebenarnya sudah mengalir sejak beliau dilahirkan. Hal ini dikarenakan beliau dilahirkan dari keluarga polisi, kemudian pada tahun 2003 Bu Ibeth mulai menggeluti dunia keamanan siber, menjadi engineer sistem operasi.

![](https://github.com/cdefcomm/meetup/blob/master/4th%20Meetup%20-%2020%20April%202018/Foto/DISKUSI%20PANEL.jpeg)

Sementara itu mba Normis, mulai menggeluti dunia IT pada saat pertama kali masuk kerja kemudian bergabung dan berkecimpung di komunitas Makassar Ethical Haccker (MEH). Pada saat itu Mba Normis belajar keamanan siber mulai dari titik nol bersama dengan teman-teman MEH.

Jika kedua narasumber tamu pada diskusi panel kali ini keduanya terjun ke dunia keamanan siber karena ‘dijerumuskan’ maka hal ini sedikit berbeda dengan apa yang dialami oleh mba Dyah Inastra, atau yang akrab disapa mba Dyah, dia memilih menjerumuskan diri untuk terjun ke dunia siber karena memang ketertarikannya yang berawal dari hobi membaca buku-buku terkait dengan kriptografi. Menurut dia berdasarkan survei global total jumlah pekerja wanita yang menggeluti bidang keamanan siber hanya sebesar 10% dari total professional yang ada.

Salah satu pengalaman terunik dan menyenangkan yang dialami oleh Bu Ibeth dalam menapaki karirnya adalah seringkali menjumpai masalah kesadaran keamanan informasi yang masih rendah bagi teman-teman yang bergelut di bidang network dan aplikasi karena hanya mementingkan sistem atau jaringan yang dibangunnya berjalan tanpa mempertimbangkan aspek keamanan. Kemudian pada suatu saat Bu Ibeth berkesempatan melakukan penetration test terhadap pada suatu sistem di tahun 2013, ia kemudian berhasil menerobos sistem tersebut dan menambahkan akun dengan level privilege tertinggi yang ada pada perangkat jaringan yang berhasil di take-over dan mempresentasikan hasilnya ke audiens dengan tawaran untuk melakukan reset perangkat jaringan yang berhasil di take-over. Namun dari hal tersebut rupanya tantangan utamanya yang terbesar dihadapi dalam memberikan pemahaman pentingnya kesadaran keamanan adalah banyak orang yang tidak begitu peduli terhadap keamanan informasi.

Sementara pengalaman unik yang dialami oleh Mba Normis selama menggeluti bidang keamanan siber adalah sering melakukan stalking atau profiling terhadap orang tertentu khususnya orang yang disukai. ☺ Salah satu hal yang membuat mba Normis tetap bertahan dan bersemangat untuk menggeluti bidang keamanan siber adalah adanya pujian dari pihak lain ketika berhasil memecahkan kasus. Sementara bagi Bu Ibeth hal yang membuat tetap bertahan di bidang keamanan siber adalah tidak memiliki pilihan dan dikutuk oleh dua direktur dimana perusahaan beliau bekerja. Namun hal lain yang membuat tetap bertahan adalah tiap hari menemukan informasi atau hal baru sehingga menuntut untuk tetap belajar dan belajar.

Dalam diskusi tersebut mba Dyah menyampaikan mengenai bagaimana strategi untuk membangun ketertarikan dan regenerasi wanita untuk berkecimpung di dunia keamanan siber, karena stigma yang selalu terbentuk adalah komputer sangat identik dengan pria, sehingga hal ini perlu dirubah melalui kurikulum pendidikan untuk mengenalkan komputer sejak pendidikan dini.

Namun menurut Bu Ibeth, agak sedikit pesimis membangun ketertarikan wanita di dunia siber, namun cara yang patut dicoba adalah membangun ketertarikan keamanan siber dengan hal-hal yang tidak menakutkan, sederhana dan menyenangkan. Bu Ibeth membuka dengan tangan terbuka bagi mahasiswi yang ingin menggeluti bidang keamanan siber melalui program magang di perusahaan tempat ia bekerja.

Sementara menurut mba Normis untuk kondisi di luar pulau Jawa, kalangan wanita belum begitu mengenal profesi keamanan siber sehingga sangat minim pegiat keamann siber wanita yang berasal dari luar pulau Jawa. Maka diharapkan program edukasi mengenai keamanan siber bagi kaum wanita perlu digalakkan khusus untuk wilayah di luar pulau Jawa.
 
### Simak Lengkap Diskusinya di URL berikut
https://www.youtube.com/watch?v=0P4mLlyCxbI dan
https://www.youtube.com/watch?v=L3lKunnfo8M


## Materi Kegiatan
Silahkan unduh materi kegiatan pada link berikut ini 

[1. Ahmad Zam Zami - How My Website Got Hacked](https://github.com/cdefcomm/meetup/blob/master/4th%20Meetup%20-%2020%20April%202018/Materi/How%20My%20Website%20Got%20Hacked.pdf)

[2. Atik Pilihanto - "Red Teaming : Emulating Advanced Adversaries in Cyberspace"](https://github.com/cdefcomm/meetup/blob/master/4th%20Meetup%20-%2020%20April%202018/Materi/Red_Teaming_Emul_Adv_Adver%20(rev2).pdf)



