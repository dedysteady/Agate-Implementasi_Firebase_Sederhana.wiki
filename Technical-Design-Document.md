Technical Design Document merupakan dokumentasi dari spesifikasi/blueprint dari produk/software yang akan dibuat. Dalam wiki ini berisi TDD untuk projek implementasi firebase sederhana pada game incremental. 

# Content Version History
**Time**|**Version**|**Author**|**Changes**
:-----:|:-----:|:-----:|:-----:
06/09/2021|0.0|Dedysteady|Initial Document
09/09/2021|0.1|Dedysteady|Pembuatan Game
02/10/2021|0.2|Dedysteady|Penambahan Local Save
03/10/2021|0.3|Dedysteady|Pembuatan Cloud Save

# Table of content
# 1. Introduction
Incremental game merupakan permainan casual dimana pemain hanya menekan layar atau coin untuk mendapatkan uang. Pada permainan ini terdapat sistem untuk membuka kemampuan dengan membeli sesuai uang yang ditawarkan. Permainan akan menggunakan firebase sebagai cloud storage dan dapat juga menggunakan local storage untuk menyimpan data.

## 1.1 Purpose & Objective
Permainan ini menargetkan pemain yang suka game casual dan hanya bermain di sela waktu kosong dalam beraktivitas. Target utama game ini untuk menghasilkan uang sebanyak-banyaknya dengan mengupgrade resource yang tersedia.

## 1.2 Project Scope
Fitur-fitur yang ada dalam permainan ini :
- Tap to Collect Gold
- Auto Collect Gold
- Upgrade Resources
- Unlock Achievement
- Local Save
- Cloud Save

# 2. Technical Overview
## 2.1 Target System Requirements
- Platform/OS: Android (Mobile)
- RAM: 512MB

## 2.2 Tools Used
**Users**|**Tools**|**Use**
:-----:|:-----:|:-----:
Programmer|Unity|2018.3.3f
Programmer|Sublime|Build 4107
Programmer|Java SDK|jdk_v1.8.0 and jre_v1.8.0
Programmer|Firebase|Dotnet4 v8.3.0

## 2.3 Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine. Untuk menyimpan progress nya akan digunakan penyimpanan local dan Cloud dengan menggunakan firebase.

## 2.4 File Format
**Assets**|**Extension**|**Description**
:-----:|:-----:|:-----:
Assets|.png|Image Assets
Scripts|.cs|Game Script
Sounds|.mp3/.wav|Game Audio

## 2.5 Technical Code
### 2.5.1 Technical Spesification
**Type**|**Description**
:-----:|:-----:
Platform|Android
Programming Language|C#

# 3. Technical Feature
## 3.1 Auto Collect
Pada game, koin akan selalu dihasilkan dengan cara tap playfield game namun itu akan membuang waktu yang cukup lama untuk mengumpulkan koin sebanyak mungkin.

### 3.1.1 Implementaasi 1 - Use Function CollectPerSecond()
Fungsi ini menambahkan gold secara otomatis dengan rate yang telah ditentukan. Fungsi ini dipanggil pada void Update().

### 3.1.2 Implementasi 2 - Use IENumerator
Metode ini akan mengambilkan nilai gold tiap waktu yang telah ditentukan. Fungsi ini juga dipanggil pada void Update().

### 3.1.3 Selected Implementation
Fungsi CollectPerSecond(). Karena lebih efisien dibanding menggunakan IENumerator.

## 3.2 Achievement
Player dapat mendapatkan achievement saat kondisi yang dibutuhkan terpenuhi.

### 3.2.1 Implementasi 1 - singleton berupa AchievementManager
AchievementManager yang mengatur dan mengecek kondisi untuk achievement, dan juga langsung memanggil satu script tanpa perlu meng-assignnya.

### 3.2.2 Implementasi 2 - Event
Setiap event yang akan memunculkan achievement, harus meng-assign terlebih dahulu gameobject achievement.

### 3.2.3 Selected Implementation
Implementasi yang dipilih adalah menggunakan singleton, karena scope project sudah tidak membutuhkan event yang memiliki banyak listener, menggunakan singleton dapat memudahkan proses development karena tidak harus membuat semua listener.

## 3.3 Local Save
Progres pemain akan disimpan dalam penyimpanan local

### 3.3.1 Implementasi 1 - Menggunakan PlayerPref
PlayerPrefs memungkinkan untuk menyimpan data berupa Key-Value pair, dan lokasi untuk penyimpanannya sudah didefinisikan oleh Unity. Namun cara ini hanya dapat digunakan untuk data primitif (string, float dan int).

### 3.3.2 Implementasi 2 - Menggunakan BinaryFormater
Progress pemain akan diserialize dan diubah menjadi binary dan ketika load maka akan kembali diserialize

### 3.3.3 Selected Implementation
Implementasi yang dipilih adalah menggunakan PlayerPrefs, cara ini mudah untuk digunakan, dan cocok pada scope game ini yang tidak membutuhkan data yang terlalu kompleks.

## 3.4 Cloud Save
Progres pemain akan disimpan dalam penyimpanan cloud menggunakan firebase

### 3.4.1 Implementasi 1 - Menggunakan Firebase
Membutuhkan SDK dalam pengimplementasiannya dan juga berbayar untuk memiliki fitur yang lebih lengkap meskipun ada beberapa yang gratis.

### 3.4.2 Implementasi 2 - Menggunakan Server sendiri
Membutuhkan waktu dan biaya tambahan namun hasil bisa disesuaikan kebutuhan.

### 3.4.3 Selected Implementation
Implementasi yang dipilih adalah menggunakan firebase. Karena scope gamenya hanya membutuhkan untuk menyimpan data sederhana, dan menggunakan fitur gratis yang disediakan firebase sudah cukup.

# 4. Technical Design
## 4.1 Class Diagram
![Untitled Diagram](https://user-images.githubusercontent.com/45990233/136512649-82fe5eb3-6f13-4a3c-bd37-f84ec1061f1c.png)

## 4.2 Activity Diagram
![activity](https://user-images.githubusercontent.com/45990233/136511769-4268932b-8568-4d65-85c7-71af48a64938.png)

# 5. Administrative Data
## 5.1 Firebase 
**Item**|**Value**
:-----:|:-----:
Project Name|Dilo - Incremental Game
Project ID|dilo---incremental-game-6a7e9
Project Number|565234443067
Package name|com.Dedysteady.IncrementalGame
Email| Dedysetiadi1708@gmail.com (Owner) <br> mentordga@gmail.com (editor)

# 6. Reusable Codes
## 6.1 Achievement
### 6.1.1 Description
Code ini memudahkan developer setiap ada event yang ingin diberi achievement.

### 6.1.2 How to use
- Pada hierarchy, tambahkan gameobject kosong, lalu tambahkan komponen script AchievementController.cs.
- Assign gameobject Achievement pada script ini.
- Jika ingin menambahkan jenisnya, tambahkan pada enum AchievementType
- Isi setiap achievement yang diinginkan dengan menambah kata kunci, serta pesan achievement tersebut.
- Untuk memunculkan achievement ini, tambahkan fungsi UnlockAchievement(AchievementType, pesan).
- Run, lalu saat event tersebut terpanggil maka gameobject achievement akan muncul.

# 7. Other Notes
Game ini masih perlu diberi feature tambahan seperti menu change karakter karena dalam game hanya satu karakter saja yaitu Kirito.
