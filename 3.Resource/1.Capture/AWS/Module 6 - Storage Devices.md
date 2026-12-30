
# Lesson 1 : Differentiate the Types of Drives
Introduction to Secondary storage device is hardware that can hold temporary or permanent information. Computers come with primary and secondary storage devices. 
Secondary storage devices, however, are nonvolatile and can hold information permanently, even while the computer is switched off. They will keep their information until the user overwrites or erases it. Some secondary storage devices are separate from the computer and can be both external and internal to the computer.

* #### Hard Disk Drive
  HDD is the largest storage device fitted inside a computer. It is a nonvolatile storage device consisting of rotating magnetic disk plates which help store data.HDDs store all the files required for a computer’s operating system (OS) and software programs. You can also store other files, such as videos, audio, images, and documents on an HDD
* #### Solid State Drive
  SSD Unlike an HDD, which has movable parts, data in an SSDis stored on flash memory chips. These chips do not require power to retain data. Because data is accessed from memory chips that are not constantly moving, SSDs perform faster. They are also more durable and consume less energy than an HDD.
* #### USB Flash Drive
  USB flash drive is a removable and rewritable storage device that retains data in flash memory chips. It consists of an integrated USB interface that activates communication to the device it is connected to. These small, simple drives can be carried around and connected to various devices, such as desktop computers, laptops, and even television sets. USBs derive their power from the connected device through the USB port. You might also know this device as a jump drive. USBs are compact and portable and are mainly used for transferring data.
* #### Tape Catridge
  A tape cartridge is a removable storage device that stores data on small magnetic tapes. It reads data and writes it onto looped, flexible tape when it is connected to a computer. Tape cartridges store a large amount of scattered data and must scan through a lot of tape to retrieve small amounts of data. This is an impractical solution for storing data, especially when you need to retrieve information often. Tape cartridges are mainly used for archival and backup purposes

### Market Comparison
When it comes to size, a USB drive is the smallest and provides a maximum storage space of 2 terabytes (TB). The next is SSD, which is larger in size as compared to the USB drive but also has a maximum capacity of 2 TB. HDDs provide up to 16 TB of storage space. Tape cartridges can store a native capacity of 100 gigabytes (GB)–12 TB and a compressed capacity of 200 GB–30 TB. Speed is dependent on moving parts. USBs and SSDs do not have any moving parts and are faster. A USB flash drive is external only and the speed rate is dependent on port type 2.0 or 3.0. On the contrary, an SSD can be internal and external, which would be faster than a USB flash drive. HDD and tap drives have moving parts and are slower than SSD and USB drives. However, HDDs provide immediate read and write operations. A tape cartridge can read or write at a single time and in a linear process. Out of the four secondary storage types, USB drives are the cheapest. HDDs are cheaper than SSDs, but costlier than USB drives. Although tape cartridges are costlier than HDDs, they are economical when compared to HDDs because of the large storage space they provide.

USB drives and SSDs provide direct access to data electronically. HDDs provide direct access to data electromechanically. In tape cartridges, specific data can be accessed by starting at the beginning and rolling through the tape. 

# Lesson 2 : Usecase for Eachype of Drive

## Hard Disk Drive
HDDs are used for storing data permanently, even after the computer is switched off. HDDs store OS files, software application files, and different types of user-created files, such as documents, spreadsheets, presentations, and music files.
To store new information, the computer looks at the map and finds free sectors. The computer then instructs the read-write head to move across the disc platter to the exact location in which the data is to be stored.To read information from the HDD, the computer first locates the address of the required information. The computer then instructs the read-write head of the HDD to move to the exact location and retrieve the required content. HDD also includes a component called the controller which is used to manage the reading or writing of data.

1. The structure of disks, tracks, and sectors in an HDD helps in storing and retrieving the data.
2. HDD contains a platter of stacked disks. Each disk consists of concentric circular paths known as **tracks**. 
3. Data is arranged in these **tracks**. Every track is then divided into smaller segments called sectors. 
4. Sectors specific part of the hard drive stores a map of the used up and free sectors.
5. The read-write heads are  mounted onto a structure called the head assembly or actuator assembly. The read-write heads are responsible for recording and playing back data stored on the magnetic layer of disk platters. 

To store new information, the computer looks at the map and finds free sectors. The computer then instructs the read-write head to move across the disc platter to the exact location in which the data is to be stored.To read information from the HDD, the computer first locates the address of the required information. The computer then instructs the read-write head of the HDD to move to the exact location and retrieve the required content. HDD also includes a component called the controller which is used to manage the reading or writing of data.


Two example use cases: 
1. First, storing and maintaining digital archives. HDDs resist degradation over time, particularly when stored in dry, low-temperature environments.
2. Second, HDDs are ideal when there is a very large quantity of data to be stored, particularly for applications where fast retrieval is not needed. This is because HDDs have higher capacity and are cheaper than SSDs but are also slower

## Solid State Drive
SSDs are internally divided into grids of memory cells. Each grid layout is called a block and a single row of the grid is called a page

{{Illust_Needed}}SSDs can write only to an empty page in a block. When you read from, or write to, SSDs, they can read or write at the page level. The entire row of the memory grid can be read or written into. When user wants to store information on the SSD. The computer finds a block with enough unused pages and writes the required pages into the identified pages of the block.

{{2nd_Illust_Needed}} Here the process of reading from SSD. Here, the user requests information from the SSD. The computer finds a block that contains the requested pages and retrieves the entire block into the memory. Then, the user’s computer instructs the display monitor to display the retrieved information. The display monitor displays the requested information on the user's compute

When you erase content from an SSD, it only removes information at the block level. This means the entire block is copied into the memory, necessary erasure is done, and the block containing updated page content is copied back.

#### Use cases for SSDs 
include power computing, which includes real-time applications, audio processing, video processing, and rendering. This is because SSDs are faster than HDDs and will reduce the time needed to accomplish tasks that require intensive amounts of data processing.
Second, SSDs are ideal for small form-factor devices, such as mobile devices. This is because they tolerate altitude, heat, cold, and humidity better than HDDs. Lastly, SSDs are good for non-archival storage. Without power, SSDs typically start to lose data within 1 to 2 years, depending on temperature

SSDs, like HDDs, are used to store information permanently.SSDs are much faster at storing and retrieving data compared to HDDs.SSDs lack moving parts, and therefore, they are extremely light.Because of their lightweight feature, SSDs are part of the latest laptops, smartphones, and tablets.

## USB Flash Drives
**USB flash drive** adalah perangkat penyimpanan data portabel dan dapat dilepas (_removable storage_) yang menggunakan antarmuka **USB (Universal Serial Bus)** untuk berkomunikasi dengan komputer atau perangkat lain yang memiliki port USB.

Sebagian besar USB flash drive menggunakan **USB Mass Storage Class (MSC)** agar sistem operasi dapat mengenali perangkat sebagai media penyimpanan.

### USB Mass Storage Class (MSC)
**USB Mass Storage Class (MSC)** adalah sebuah **USB device class** yang mendefinisikan cara perangkat penyimpanan berkomunikasi dengan _host_ melalui USB.
MSC digunakan oleh berbagai jenis perangkat penyimpanan, seperti:

- USB flash drive
- External HDD/SSD
- Memory card reader
- Beberapa kamera dan perangkat media lainnya

Dengan MSC, sistem operasi dapat memperlakukan perangkat sebagai **block storage device**, sehingga pengguna dapat melakukan operasi seperti membaca, menulis, membuat, mengubah, dan menghapus file.

### USB Mass Storage (UMS)
**USB Mass Storage (UMS)** merupakan istilah yang umum digunakan untuk perangkat atau mekanisme yang memungkinkan media penyimpanan diakses melalui **USB Mass Storage Class**.
Dalam penggunaan sehari-hari, istilah UMS sering digunakan untuk menyebut perangkat penyimpanan USB yang dapat langsung dikenali oleh sistem operasi sebagai sebuah drive.

Ketika USB flash drive dihubungkan ke komputer:
1. Komputer mendeteksi perangkat USB.
2. Sistem operasi mengidentifikasi bahwa perangkat menggunakan **USB Mass Storage Class (MSC)**.
3. Sistem operasi memuat driver atau dukungan MSC yang diperlukan.
4. Perangkat penyimpanan dikenali sebagai sebuah **block storage device**.
5. Jika sistem file didukung, sistem operasi melakukan _mount_ terhadap media tersebut.
6. Pengguna dapat mengakses file melalui file manager seperti **File Explorer** pada Windows.

Pada sistem operasi modern, dukungan terhadap USB MSC umumnya sudah tersedia sehingga pengguna biasanya **tidak perlu memasang driver secara manual** untuk USB flash drive standar.

Setelah berhasil dikenali dan di-_mount_, USB flash drive dapat digunakan seperti media penyimpanan lainnya, misalnya untuk menyimpan, membaca, memindahkan, dan menghapus data.

### Hubungan USB, MSC, dan UMS
Secara sederhana, hubungan ketiganya dapat digambarkan sebagai:
**USB**  → menyediakan **antarmuka komunikasi** antara host dan perangkat
**USB Mass Storage Class (MSC)**   → mendefinisikan **kelas perangkat dan cara komunikasi perangkat penyimpanan melalui USB**
**UMS / USB Mass Storage**  → merujuk pada **penggunaan USB untuk menyediakan akses terhadap media penyimpanan**
 **File System (FAT32, exFAT, NTFS, dll.)**  
→ mengatur **struktur dan organisasi file** di dalam media penyimpanan

Dengan demikian:

> **USB adalah media/interface komunikasinya, MSC adalah standar device class-nya, sedangkan file system mengatur bagaimana data dan file disusun di dalam media penyimpanan.**
#### Use Case of USB
USB flash drive is a small, portable storage solution used for a wide variety of purposes that include storing and transferring files from one computer to another.
What are some other uses of USB flash drives beyond storing and transferring files from one computer to another?Write answers on the board and then compare answers to the next section,Additional uses include 
1. computer troubleshooting and forensics, 
2. updating motherboard firmware,
3. installing or booting an OS, 
4. augmenting system memory, 
5. running applications that are not installed on the computer, 
6. and as a system backup.

## Tape Catridge
Tape cartridges operate using indexing and sequential access. Therefore, every time you need to read or write information, you must run the tape from start to end because the data is written to the tape in one continuous stream. These are some of the distinguishing features of using tape cartridges to manage data.

{{Ilustrasi_Akses Tape}}

Use case examples for tape cartridges are limited to offline archival data storage. This is because of the low unit cost of tapes, extremely high capacity, and long archival stability.
Tape cartridges are used to backup dataand store as archives. In a large data center, tape cartridges are used as tape libraries, where a collection of drives is called a tape library as shown in the image

When stored in the controlled environment of a data center, HDD is an excellent choice for long-term storage. It provides archival quality because of minimal data loss, and its indexing system, the file allocation table (FAT), lets the computer quickly access any file on the drive.

# Lesson 3 : Installation And Remove each Type Of Drive
## HDD and SSD Removal and Installation
Before inserting an HDD or SSD into a desktop computer, you need to ensure that all the prerequisites are met and specific installation steps followed.To begin, you must back up all data, ensure that adequate slots are available, and ensure that the HDD or SDD drive is compatible.

1. **Step 1**: Shut down the computer and unplug the power cord.
2. **Step 2**: Remove the side panels of the computer tower.
3. **Step 3**: Ground yourself by touching metal to prevent any electric shock that could damage the components of your computer.
4. **Step 4**: Insert the new HDD or SSD either in the empty slot or an expansion slot and secure it with screws.
5. **Step 5**: Connect the drive to the motherboard using a serial advanced technology attachment (SATA) cable and connect the power cable to the HDD or SSD.
6. **Step 6**: Reattach the side panels.
7. **Step 7**: Plug in the power cord and turn on the computer.

To remove an HDD or SSD from a desktop computer, you need to 
1. first back up the existing data. 
2. Then, turn off the machine. 
3. After the machine is shut down, unplug the power cord. 
	1. For Laptop, You will then remove the battery. The overall process of the battery removal and opening the back panel can vary depending on the manufacturer.
4. Unscrew and remove the side panels to open the computer case.
	1. The next step for Laptop would be to remove the back panel to open your laptop. At this point, remove the compact disc (CD) or digital video disc (DVD) player by simply pulling the entire unit out, if applicable. 
	2. For some laptops, you might need to remove the keyboard by depressing the four tabs at the top of the keyboard and lift it up. Remove the keyboard cable and plate, if needed. 
	3. You will be able to locate the HDD or SSD inside the laptop case. Unscrew the HDD or SSD. Be very careful when you take out the HDD or SSD from its location.
5. it’s time to locate the drive 
6. gently remove the cable that attaches the HDD to the motherboard, 
	* which is usually the SATA cable, and the rectangular power connector.
7. take the drive out of the case and put it into an antistatic bag. 

## USB Installation 
 Moving on, to insert a USB drive, you might need to first install the required USB drivers using the embedded software in the drive. This is mostly required when you are using the USB drive for the first time. If the USB drive has a power switch or power cord, turn the drive on before connecting it to the computer. Now, attach the USB cord to the drive, if applicable. Locate the USB ports on your computer. Plug the drive’s USB connector or cord into your computer's USB port.

## Tape Catridge
The process to insert a tape cartridge varies considerably based on the manufacturer or type of drive bay. We’re covering the general process for inserting a tape cartridge. It is critical to consult the manufacturer’s instructions for the specific drive you are working with.

As with installation, tape cartridge removal steps vary. Always consult the manufacturer’s instructions before working on a tape cartridge. Let’s look at the general process for removing a tape cartridge, read the manufacturer’s installation guidelines. As mentioned, this is critical. 

---

1. Remove the server cover after removing any locks attached to the server. 
2. Disconnect all the cables from the rear of the tape cartridge
3. Gently pull the metal tab on the side of the chassis and then push the tape cartridge outward from the rear. 
4. Now, slowly draw the tape cartridge out of the chassis.
5. Remove the tape cartridge from the package, touch the static-protective package that contains the tape cartridge to any unpainted metal surface on the serve. 

Then, remove it and place it on a static-protective surface. 

---
Remember that the tape cartridge must be installed into the lower optical drive bay. Slide it all the way to the end. Then, gently pull the metal tab on the side of the chassis and continue to slide the tape cartridge in until it fits into position. 

Now, it’s time to connect the power cable and other signal cables to the rear of the tape cartridge. If it is alinear tape-open (LTO) tape cartridge, then connect one end of the signal cable to the LTO tape cartridge and the other end to the redundant array of independent disks (RAID) adapter.


# Lesson 4 : Troubleshooting Storage Faulty

## 1. Troubleshooting USB Flash Drive

### 1.1 Tanda-Tanda Diperlukannya Troubleshooting

Beberapa indikasi bahwa USB flash drive perlu ditroubleshoot antara lain:

- Tidak bisa membaca (read) atau menulis (write) data dari/ke drive
- Muncul error yang meminta drive untuk diformat ulang
- Drive menjadi tidak terbaca (inaccessible) secara sementara
- Drive terasa hangat atau panas saat digunakan

### 1.2 Langkah-Langkah Troubleshooting

Jika sistem tidak mengenali USB flash drive, lakukan langkah berikut secara berurutan:

1. **Cek port USB** — Uji setiap port USB pada sistem menggunakan beberapa flash drive yang berbeda. Cara ini membantu mendeteksi apakah ada port yang rusak.
2. **Format ulang drive** — Format flash drive, lalu coba gunakan kembali.
3. **Periksa driver** — Cek apakah driver sudah usang (outdated) atau rusak (corrupted), lalu update jika diperlukan.
4. **Scan perubahan hardware** — Lakukan scan untuk mendeteksi dan memperbaiki masalah terkait hardware.
5. **Update sistem operasi (OS)** — OS yang belum diperbarui dapat menyebabkan sistem gagal mengenali flash drive.

---

## 2. Troubleshooting Tape Drive

### 2.1 Tanda-Tanda Diperlukannya Troubleshooting

Beberapa gejala yang menunjukkan tape drive perlu ditroubleshoot:

- Muncul pesan error terkait drive
- Drive tidak dapat eject (mengeluarkan kaset) dengan benar
- Tidak bisa membaca atau menulis file dari drive
- Layar sentuh (touch screen) kosong, buram, atau tidak terbaca
- Indikator daya (power indicator) tidak menyala
- Library dan drive tidak merespons perintah dari host
- Software aplikasi host mendeteksi adanya masalah pada drive

### 2.2 Langkah-Langkah Troubleshooting

Untuk mengatasi masalah pada tape drive, lakukan langkah berikut:

1. **Reset drive** — Tekan tombol unload untuk mereset drive.
2. **Restart sistem** — Matikan lalu nyalakan kembali sistem.
3. **Periksa event log** — Buka system event viewer untuk mencari error hardware yang tercatat dalam log sistem.
4. **Cek deteksi OS** — Pastikan OS mendeteksi perangkat; jika tidak, update OS.
5. **Cek konektivitas software** — Konfirmasi koneksi dengan software tape backup.
6. **Update device support** — Install update device support terbaru jika belum terpasang.
7. **Update firmware** — Perbarui firmware perangkat.
8. **Bersihkan drive** — Gunakan cleaning cartridge yang sesuai untuk membersihkan drive.
9. **Hapus aplikasi pihak ketiga** — Jika ada software pihak ketiga yang mengontrol tape device, uninstall aplikasi tersebut.
10. **Cek kompatibilitas** — Pastikan tidak ada masalah kompatibilitas antara tape drive dan hardware.

---

## 3. Knowledge Check

**Pertanyaan:** Apa langkah pertama dalam troubleshooting Hard Disk Drive (HDD)?

A. Cek apakah hard drive menerima daya (power) B. Cek apakah drive mengandung virus C. Cek apakah drive sudah diformat D. Cek adanya error fisik atau logis pada disk

**Jawaban: A — Cek apakah hard drive menerima daya**

### Urutan Lengkap Troubleshooting HDD:

1. Cek apakah hard drive menerima daya (power)
2. Cek apakah BIOS mengenali drive
3. Cek apakah drive mengandung virus
4. Gunakan FDISK untuk menemukan tipe partisi yang valid
5. Cek apakah drive diformat dengan file system yang dikenali OS
6. Cek adanya error fisik atau logis pada disk
7. Cek status setiap drive menggunakan disk management utility

---

## 4. Ringkasan Modul

Pada modul ini, Anda telah mempelajari cara untuk:

- Mendefinisikan empat jenis secondary storage device: **HDD, SSD, USB, dan tape cartridge**
- Membandingkan jenis-jenis secondary storage device yang tersedia di data center
- Mengenali use case dari masing-masing jenis drive
- Memahami cara memasang dan melepas empat jenis drive umum pada desktop dan laptop
- Mengidentifikasi langkah-langkah troubleshooting untuk berbagai jenis drive

---

_Sumber: AWS Academy Data Center Technician — Module 6: Storage Drives_ _© 2021 Amazon Web Services, Inc. atau afiliasinya. Hak cipta dilindungi._