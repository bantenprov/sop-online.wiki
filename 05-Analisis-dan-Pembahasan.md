## 3. ANALISIS DAN PEMBAHASAN 
### 3.1 Kebutuhan Software dan Hardware
Adapun alat bantu *software* dan *hardware* dalam melakukan analisis dan desain perancanangan ini adalah sebagai berikut:

#### 3.1.1 *Software*
* Ubuntu 17.04
* Typora (markdown)
* Gliffy Diagram

#### 3.1.2 *Hardware*
Laptop dengan spesifikasi sebagai berikut:
* Intel Celeron N2830 *Speed* 2.16 Ghz *Turbo Boost* 2.41 Ghz
* Memori DDR3 2Gb
* Hard disk 500 Gb

### 3.2 Analisis Permasalahan
Permasalahan yang terjadi saat ini adalah sebagai berikut:
1. Belum adanya standarisasi dalam perancangan pengembangan aplikasi
2. Belum tertatanya proses dalam pengembangan aplikasi

### 3.3 Solusi
Solusi yang kami tawarkan adalah pembuatan desain perancangan sistem informasi SOP pengembangan aplikasi adalah:
1. Menstandarisasi perancangan pengembangan aplikasi
2. Menata proses pengembangan aplikasi mulai proses pengajuan sampai proses pembuatan aplikasi

### 3.4 Perancangan Database
pada database yang digunakan oleh single user atau hanya beberapa user saja, perancangan database tidak sulit. tetapi jika ukuran database yang sedang atau besar ( 25 - ratusan user yang berisikan jutaan bytes informasi dan melibatkan ratusan query dan program program aplikasi) perancangan database menjadi sangat komplek. Oleh karena itu para pemakai mengharapkan penggunaan database yang sedemikian rupa sehingga sistem harus dapat memenuhi kebutuhan-kebutuhan seluruh user tersebut.

#### 3.4.1 Tujuan perancangan database:
* Untuk memenuhi informasi yang diberisikan kebutuhan-kebutuhan user secara khusus dan aplikasi-aplikasinya.
* Memudahkan pengertian struktur informasi
* Mendukung kebutuhan-kebutuhan pemrosesan dan beberapa obyek penampilan (*response time, processing time dan storage space*)

#### 3.4.2 Proses Perancangan Database
proses perancangan database terdiri dari 6 tahap:
* Tahap 1, Pengumpulan data dan analisis
* Tahap 2, Perancangan database secara konseptual
* tahap 3, Pemilihan DBMS
* Tahap 4, Perancangan Database secara logika (*data model mapping*)
* Tahap 5, Perancangan database secara fisik
* Tahap 6, Implementasi sistem database

### 3.5 Perancangan Sistem
Permodelan rancangan sistem yang digunakan adalah UML (*Unified Modeling Language*). Menurut Whitten dan Bentley , *Unified Modeling Language* adalah kumpulan rancangan diagram untuk membangun sebuah sistem atau aplikasi yang dimana setiap diagram menyediakan sistem informasi kepada tim pengembang dengan berbagai sudut pandang yang berbeda-beda. UML yang digunakan terdiri dari *use case diagram, activity diagram, sequence diagram* dan *state chart diagram*.

#### 3.5.1 Proses Pengajuan
##### 3.5.1.1. *Use Case Diagram*

* *Use Case Diagram* Proses Pengajuan

[![Layout Tampilan Form Update](http://img.bangunbanten.com/sop/proses-pengajuan/use-case-diagram/20171010-use-case-diagram-proses-pengajuan.png)](http://img.bangunbanten.com/sop/proses-pengajuan/use-case-diagram/20171010-use-case-diagram-proses-pengajuan.png)

* *Use Case Diagram* Staff OPD

[![Use Case Diagram Staff OPD](http://img.bangunbanten.com/sop/proses-pengajuan/use-case-diagram/20171009-use-case-diagram-staff-opd.png)](http://img.bangunbanten.com/sop/proses-pengajuan/use-case-diagram/20171009-use-case-diagram-staff-opd.png)

* *Use Case Diagram* Kepala Seksi OPD

[![Use Case Diagram Kepala Seksi OPD](http://img.bangunbanten.com/sop/proses-pengajuan/use-case-diagram/20171010-use-case-diagram-kepala-seksi-opd.png)](http://img.bangunbanten.com/sop/proses-pengajuan/use-case-diagram/20171010-use-case-diagram-kepala-seksi-opd.png)

* *Use Case Diagram* Kepala Dinas OPD

[![Use Case Diagram Kepala Dinas OPD](http://img.bangunbanten.com/sop/proses-pengajuan/use-case-diagram/20171010-use-case-diagram-kepala-dinas-opd.png)](http://img.bangunbanten.com/sop/proses-pengajuan/use-case-diagram/20171010-use-case-diagram-kepala-dinas-opd.png)

* *Use Case Diagram* Kepala Dinas KISP

[![Use Case Diagram Kepala Dinas KISP](http://img.bangunbanten.com/sop/proses-pengajuan/use-case-diagram/20171010-use-case-diagram-kepala-dinas-kisp.png)](http://img.bangunbanten.com/sop/proses-pengajuan/use-case-diagram/20171010-use-case-diagram-kepala-dinas-kisp.png)

* *Use Case Diagram* Kepala Seksi Pengembangan Aplikasi Dinas KISP

[![Use Case Diagram Kepala Seksi Pengembangan Aplikasi Dinas KISP](http://img.bangunbanten.com/sop/proses-pengajuan/use-case-diagram/20171010-use-case-diagram-kepala-seksi-pengembangan-aplikasi-dinas-kisp.png)](http://img.bangunbanten.com/sop/proses-pengajuan/use-case-diagram/20171010-use-case-diagram-kepala-seksi-pengembangan-aplikasi-dinas-kisp.png)

##### 3.5.1.2 *Activity Diagram*
* *Activity Diagram* Proses Pengajuan

[![Activity Diagram Proses Pengajuan](http://img.bangunbanten.com/sop/proses-pengajuan/activity-diagram/20171010-activity-diagram-proses-pengajuan.png)](http://img.bangunbanten.com/sop/proses-pengajuan/activity-diagram/20171010-activity-diagram-proses-pengajuan.png)

##### 3.5.1.3 *Sequence Diagram*
* *Sequence Diagram* Proses Pengajuan

[![Sequence Diagram Proses Pengajuan](http://img.bangunbanten.com/sop/proses-pengajuan/sequence-diagram/20171009-sequence-diagram-proses-pengajuan.png)](http://img.bangunbanten.com/sop/proses-pengajuan/sequence-diagram/20171009-sequence-diagram-proses-pengajuan.png)

##### 3.5.1.4 *State Chart Diagram*
* *State Chart Diagram* Staff OPD

[![State Chart Diagram Staff OPD](http://img.bangunbanten.com/sop/proses-pengajuan/state-chart-diagram/20171010-state-chart-diagram-staff-opd.png)](http://img.bangunbanten.com/sop/proses-pengajuan/state-chart-diagram/20171010-state-chart-diagram-staff-opd.png)

* *State Chart Diagram* Kepala Seksi OPD

[![State Chart Diagram Kepala Seksi OPD](http://img.bangunbanten.com/sop/proses-pengajuan/state-chart-diagram/20171010-state-chart-diagram-kepala-seksi-opd.png)](http://img.bangunbanten.com/sop/proses-pengajuan/state-chart-diagram/20171010-state-chart-diagram-kepala-seksi-opd.png)

* *State Chart Diagram* Kepala Dinas OPD

[![State Chart Diagram Kepala Dinas OPD](http://img.bangunbanten.com/sop/proses-pengajuan/state-chart-diagram/20171010-state-chart-diagram-kepala-dinas-opd.png)](http://img.bangunbanten.com/sop/proses-pengajuan/state-chart-diagram/20171010-state-chart-diagram-kepala-dinas-opd.png)

* *State Chart Diagram* Kepala Dinas KISP

[![State Chart Diagram Kepala Dinas KISP](http://img.bangunbanten.com/sop/proses-pengajuan/state-chart-diagram/20171010-state-chart-diagram-kepala-dinas-kisp.png)](http://img.bangunbanten.com/sop/proses-pengajuan/state-chart-diagram/20171010-state-chart-diagram-kepala-dinas-kisp.png)

* *State Chart Diagram* Kepala Seksi Pengembangan Aplikasi Dinas KISP

[![State Chart Diagram Kepala Seksi Pengembangan Aplikasi Dinas KISP](http://img.bangunbanten.com/sop/proses-pengajuan/state-chart-diagram/20171010-state-chart-diagram-kepala-seksi-pengembangan-aplikasi-dinas-kisp.png)](http://img.bangunbanten.com/sop/proses-pengajuan/state-chart-diagram/20171010-state-chart-diagram-kepala-seksi-pengembangan-aplikasi-dinas-kisp.png)

#### 3.5.2 Proses Penganggaran
##### 3.5.2.1 *Use Case Diagram*
* *Use Case Diagram* Seksi pengembangan Aplikasi Dinas KISP / OPD

[![Use Case Diagram Seksi pengembangan Aplikasi Dinas KISP / OPD](http://img.bangunbanten.com/sop/proses-penganggaran/use-case/use-case.png)](http://img.bangunbanten.com/sop/proses-penganggaran/use-case/use-case.png)

* *Use Case Diagram* Bappeda

[![Use Case Diagram Bappeda](http://img.bangunbanten.com/sop/proses-penganggaran/use-case/20171016_use-case-diagram-bappeda.jpg)](http://img.bangunbanten.com/sop/proses-penganggaran/use-case/20171016_use-case-diagram-bappeda.jpg)

* *Use Case Diagram* BPKAD

[![Use Case Diagram BPKAD](http://img.bangunbanten.com/sop/proses-penganggaran/use-case/20171016_use-case-diagram-bpkad.jpg)](http://img.bangunbanten.com/sop/proses-penganggaran/use-case/20171016_use-case-diagram-bpkad.jpg)

* *Use Case Diagram* Adpem

[![Use Case Diagram Adpem](http://img.bangunbanten.com/sop/proses-penganggaran/use-case/20171016_use-case-diagram-adpem.jpg)](http://img.bangunbanten.com/sop/proses-penganggaran/use-case/20171016_use-case-diagram-adpem.jpg)

##### 3.5.2.2 Activity Diagram
* *Activity Diagram* Proses Penganggaran

[![Activity Diagram Proses Penganggaran](http://img.bangunbanten.com/sop/proses-penganggaran/activity-diagram/jpg/20171016_activity-diagram-proses-pengajuan.jpg)](http://img.bangunbanten.com/sop/proses-penganggaran/activity-diagram/jpg/20171016_activity-diagram-proses-pengajuan.jpg)

##### 3.5.2.3 Sequence Diagaram
* *Sequence Diagram* Proses Penganggaran

[![Sequence Diagram Proses Penganggaran](http://img.bangunbanten.com/sop/proses-penganggaran/sequence-diagram/20171018_sequence-diagram-proses-penganggaran.png)](http://img.bangunbanten.com/sop/proses-penganggaran/sequence-diagram/20171018_sequence-diagram-proses-penganggaran.png)

##### 3.5.2.4 State Chart Diagram
* *State Chart Diagram* Seksi Pengembangan Aplikasi Dinas KISP / OPD

[![State Chart Diagram Seksi Pengembangan Aplikasi Dinas KISP / OPD](http://img.bangunbanten.com/sop/proses-penganggaran/state-chart-diagram-penganggaran/20171018_state-chart-diagram-seksi-dinas-kisp-opd.png)](http://img.bangunbanten.com/sop/proses-penganggaran/state-chart-diagram-penganggaran/20171018_state-chart-diagram-seksi-dinas-kisp-opd.png)

* *State Chart Diagram* Bappeda

[![State Chart Diagram Bappeda](http://img.bangunbanten.com/sop/proses-penganggaran/state-chart-diagram-penganggaran/20171018_state-chart-diagram-dinas-bappeda.png)](http://img.bangunbanten.com/sop/proses-penganggaran/state-chart-diagram-penganggaran/20171018_state-chart-diagram-dinas-bappeda.png)

* *State Chart Diagram* BPKAD

[![State Chart Diagram BPKAD](http://img.bangunbanten.com/sop/proses-penganggaran/state-chart-diagram-penganggaran/20171018_state-chart-diagram-dinas-bpkad.png)](http://img.bangunbanten.com/sop/proses-penganggaran/state-chart-diagram-penganggaran/20171018_state-chart-diagram-dinas-bpkad.png)

* *State Chart Diagram* Adpem

[![State Chart Diagram Adpem](http://img.bangunbanten.com/sop/proses-penganggaran/state-chart-diagram-penganggaran/20171018_state-chart-diagram-dinas-adpem.png)](http://img.bangunbanten.com/sop/proses-penganggaran/state-chart-diagram-penganggaran/20171018_state-chart-diagram-dinas-adpem.png)

#### 3.5.3 Proses Pembuatan Aplikasi oleh Tim Internal
##### 3.5.3.1 Use Case Diagram
* *Use Case Diagram* Proses Pembuatan Aplikasi oleh Tim Internal

[![Use Case Diagram Proses Pembuatan Aplikasi oleh Tim Internal](http://img.bangunbanten.com/sop/proses-perancangan-oleh-tim-internal/20171010-use-case-proses-pembuatan-aplikasi-oleh-tim-internal.png)](http://img.bangunbanten.com/sop/proses-perancangan-oleh-tim-internal/20171010-use-case-proses-pembuatan-aplikasi-oleh-tim-internal.png)

##### 3.5.3.2 Activity Diagram
* *Activity Diagram* Proses Pembuatan Aplikasi oleh Tim Internal

[![Activity Diagram Proses Pembuatan Aplikasi oleh Tim Internal](http://img.bangunbanten.com/sop/proses-perancangan-oleh-tim-internal/20171010-activity-diagram-proses-pengerjaan-pihak-internal.png)](http://img.bangunbanten.com/sop/proses-perancangan-oleh-tim-internal/20171010-activity-diagram-proses-pengerjaan-pihak-internal.png)

##### 3.5.3.3 Sequence Diagram
* *Sequence Diagram* Proses Pembuatan Aplikasi oleh Tim Internal

[![Sequence Diagram Proses Pembuatan Aplikasi oleh Tim Internal](http://img.bangunbanten.com/sop/proses-perancangan-oleh-tim-internal/20171010-sequence-diagram-proses-pembuatan-aplikasi-oleh-pihak-internal.png)](http://img.bangunbanten.com/sop/proses-perancangan-oleh-tim-internal/20171010-sequence-diagram-proses-pembuatan-aplikasi-oleh-pihak-internal.png)

##### 3.5.3.4 State Chart Diagram
* *State Chart Diagram* Seksi Pengembangan Aplikasi Dinas KISP

[![State Chart Diagram Seksi Pengembangan Aplikasi Dinas KISP](http://img.bangunbanten.com/sop/proses-perancangan-oleh-tim-internal/20171011-state-chart-diagram-seksi-pengembangan-aplikasi-dinas-kisp.png)](http://img.bangunbanten.com/sop/proses-perancangan-oleh-tim-internal/20171011-state-chart-diagram-seksi-pengembangan-aplikasi-dinas-kisp.png)

* *State Chart Diagram* OPD

[![State Chart Diagram OPD](http://img.bangunbanten.com/sop/proses-perancangan-oleh-tim-internal/20171011-state-chart-diagram-opd.png)](http://img.bangunbanten.com/sop/proses-perancangan-oleh-tim-internal/20171011-state-chart-diagram-opd.png)

#### 3.5.4 Proses Pembuatan Aplikasi oleh Pihak Ke-3
##### 3.5.4.1 Use Case Diagram
* *Use Case Diagram* Proses Pembuatan Aplikasi oleh Pihak Ke-3

[![Use Case Diagram Proses Pembuatan Aplikasi oleh Pihak Ke-3](http://img.bangunbanten.com/sop/proses-pembuatan-aplikasi-oleh-pihak-ke-3/use-case/20171018_proses-pembuatan-aplikasi-oleh-pihak-ke-3.png)](http://img.bangunbanten.com/sop/proses-pembuatan-aplikasi-oleh-pihak-ke-3/use-case/20171018_proses-pembuatan-aplikasi-oleh-pihak-ke-3.png)

##### 3.5.4.2 Activity Diagram
* *Activity Diagram* Proses Pembuatan Aplikasi oleh Pihak Ke-3

[![Activity Diagram Proses Pembuatan Aplikasi oleh Pihak Ke-3](http://img.bangunbanten.com/sop/proses-pembuatan-aplikasi-oleh-pihak-ke-3/activity-diagram/20171016_activity-diagram.png)](http://img.bangunbanten.com/sop/proses-pembuatan-aplikasi-oleh-pihak-ke-3/activity-diagram/20171016_activity-diagram.png)

##### 3.5.4.3 Sequence Diagram
* *Sequence Diagram* Proses Pembuatan Aplikasi oleh Pihak Ke-3

[![Sequence Diagram Proses Pembuatan Aplikasi oleh Pihak Ke-3](http://img.bangunbanten.com/sop/proses-pembuatan-aplikasi-oleh-pihak-ke-3/sequence-diagram/20171019_sequence-diagram-pembuatan-aplikasi-oleh-pihak-ke-3.png)](http://img.bangunbanten.com/sop/proses-pembuatan-aplikasi-oleh-pihak-ke-3/sequence-diagram/20171019_sequence-diagram-pembuatan-aplikasi-oleh-pihak-ke-3.png)

##### 3.5.4.4 State Chart Diagram

* *State Chart Diagram* Seksi Pengembangan Aplikasi Dinas KISP

[![State Chart Diagram Seksi Pengembangan Aplikasi Dinas KISP](http://img.bangunbanten.com/sop/proses-pembuatan-aplikasi-oleh-pihak-ke-3/state-chart-diagram/20171016_state-chart-pengembangan-aplikasi-dinas-kisp.png)](http://img.bangunbanten.com/sop/proses-pembuatan-aplikasi-oleh-pihak-ke-3/state-chart-diagram/20171016_state-chart-pengembangan-aplikasi-dinas-kisp.png)

* *State Chart Diagram* Pihak Ke-3

[![State Chart Diagram Pihak Ke-3](http://img.bangunbanten.com/sop/proses-pembuatan-aplikasi-oleh-pihak-ke-3/state-chart-diagram/20171018_state-chart-diagram-pihak-ke-3.png)](http://img.bangunbanten.com/sop/proses-pembuatan-aplikasi-oleh-pihak-ke-3/state-chart-diagram/20171018_state-chart-diagram-pihak-ke-3.png)

* *State Chart Diagram* OPD

[![State Chart Diagram OPD](http://img.bangunbanten.com/sop/proses-pembuatan-aplikasi-oleh-pihak-ke-3/state-chart-diagram/20171018_state-chart-diagram-opd.png)](http://img.bangunbanten.com/sop/proses-pembuatan-aplikasi-oleh-pihak-ke-3/state-chart-diagram/20171018_state-chart-diagram-opd.png)