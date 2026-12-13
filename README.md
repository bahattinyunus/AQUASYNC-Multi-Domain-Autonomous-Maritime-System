<div align="center">

![AQUASYNC Hero Banner](assets/hero_banner.png)

# 🌊 Project-AQUASYNC
### Multi-Domain Autonomous Maritime System (MDC)

[![ROS 2](https://img.shields.io/badge/ROS2-Humble-blue.svg)](https://docs.ros.org/en/humble/index.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/bahattinyunus/AQUASYNC-Multi-Domain-Autonomous-Maritime-System/graphs/commit-activity)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

**Project-AQUASYNC**, küresel ölçekte deniz robotiğinin en zorlu meydan okumalarından biri olan **Maritime RobotX** yarışması için özel olarak geliştirilmiş, çok katmanlı bir otonom operasyon ekosistemidir. Bu proje, sadece bir yazılım paketi değil, deniz yüzeyinde devasa bir veri merkezi gibi hareket eden bir **İnsansız Deniz Aracı (USV/WAM-V)** ile suyun derinliklerinde hassas manipülasyon ve görsel muayene yürüten bir **Otonom Su Altı Robotu'nun (AUV)** tamamen senkronize, düşük gecikmeli ve yüksek güvenilirlikli bir şekilde çalışmasını sağlayan "Mothership" (Ana Gemi) kontrol mimarisidir. RobotX'in dinamik dalga modelleri, değişken ışık koşulları ve kısıtlı bant genişliği gibi ekstrem çevresel zorlukları altında, bu iki farklı robotik disiplinin tek bir kolektif zeka gibi hareket etmesi, AQUASYNC'in operasyonel üstünlüğünün ve mühendislik derinliğinin en net göstergesidir.

[VİZYONUMUZ](#-vizyon--misyon) • [TEKNOLOJİ YIĞINI](#-teknoloji-yığını) • [SİSTEM MİMARİSİ](#-sistem-mimarisi) • [KURULUM](#-kurulum) • [GELİŞTİRİCİ](#-geliştirici-bilgileri)

</div>

---

## 🚀 Vizyon & Misyon

### 🌍 Vizyon
Deniz teknolojileri ve otonom sistemler alanında paradigma değiştirici bir rol üstlenerek; okyanusların keşfi, deniz ekosistemlerinin sürdürülebilir korunması ve stratejik su altı kaynaklarının yönetiminde insan müdahalesini tamamen ortadan kaldıran, birbirleriyle otonom olarak konuşabilen, stratejik karar verebilen ve kompleks görevleri kolektif bir sürü zekasıyla icra eden **"Swarm-Hybrid" (Sürü-Hibrit)** robotik ağların küresel referans noktasını oluşturmak. Vizyonumuz, derin denizlerin sessiz dünyasını anlamlandırmak için yapay zeka ve ileri robotik mühendisliğini birleştirerek, insan hatasını ve riskini minimize eden teknolojik bir koruma kalkanı ve keşif köprüsü inşa etmektir.

### 🎯 Misyon
Maritime RobotX yarışmasının sunduğu senaryolar ışığında, su üstü ve su altı domainleri arasındaki **Multi-Domain Coordination (MDC)** protokollerini fizik kuralları ve kontrol teorisi temelinde en ileri seviyeye taşımak; bu kapsamda karmaşık su altı navigasyonu, dinamik nesne tespiti, otonom suya bırakma ve geri alma (LARS) görevlerini %100 otonomluk ve yüksek başarı oranıyla gerçekleştirmektir. Bu süreçte kazanılan bilgi birikimini, açık kaynaklı ROS 2 ekosistemine yüksek kaliteli, modüler, dökümante edilmiş ve endüstriyel standartlarda bir kod tabanı olarak kazandırarak, hem yerel hem de global robotik topluluğuna akademik ve teknik anlamda öncülük etmek temel misyonumuzdur.

---

## 🏗️ Sistem Mimarisi

AQUASYNC mimarisi, heterojen robotik sistemlerin veri alışverişini optimize eden, yüksek hata toleranslı ve modüler bir "System of Systems" (Sistemlerin Sistemi) yaklaşımıyla tasarlanmıştır. Bu yapı sayesinde sistem, her türlü sensör arızasında veya haberleşme kesintisinde güvenli moda (fail-safe) geçebilmektedir.

```mermaid
graph TD
    subgraph "Mothership (USV - WAM-V)"
        M_CORE["aquasync_mothership (Central Intelligence & Task Scheduler)"]
        M_NAV["aquasync_navigation (Dynamic Nav2 Explorer & Path Optimizer)"]
        M_PER["aquasync_perception (Deep Learning Fused Vision Layer)"]
        M_LARS["Autonomous LARS (Logic for Precision Docking & Recovery)"]
    end

    subgraph "Sub-unit (AUV)"
        A_CORE["AUV Flight Control & Stability (Micro-ROS Node)"]
        A_PER["Sub-Perception (Visual Servoing & Underwater AI)"]
        A_NAV["Dead Reckoning & Acoustic Positioning"]
    end

    M_PER -->|Fused PointCloud/YOLO Objects/Semantic Maps| M_NAV
    M_NAV -->|Trajectory Planning/Dynamic Costmaps/Local Planner| M_CORE
    M_CORE <-->|MDC Secure Bridge (MAVLink over ROS2 / Fast-DDS)| A_CORE
    M_LARS -->|Docking Signal/Pose Estimation/Visual Feedback| A_CORE

    subgraph "Sensors Fusion Layer (High-End Suite)"
        LIDAR["Ouster/Velodyne 3D LiDAR (Long Range Spatial Scan)"]
        CAM["ZED/Stereo Labs Camera (Stereo Vision & Depth Estimation)"]
        DVL["Teledyne Pioneer DVL (Underwater Velocity Tracking)"]
        IMU_GPS["Dual-Antenna GNSS (RTK Ready) + 9-Axis Bosch IMU"]
    end

    LIDAR & CAM --> M_PER
    DVL & IMU_GPS --> M_NAV
```

### Mimari Detaylar ve Veri Akışı
*   **Perception Layer (Algılama Katmanı):** 3D LiDAR'dan saniyede milyonlarca nokta (Point Cloud) halinde akan veri ile yüksek çözünürlüklü stereo kameralardan gelen RGB görüntüler, bir öznitelik füzyon algoritmasıyla birleştirilir. Bu süreçte sadece "şu noktada bir engel var" denilmez; engelin türü (yeşil şamandıra, engel gemisi, kapı), USV'ye göre relatif hızı ve küresel dünya koordinat sistemindeki (World Frame) kesin pozisyonu yüksek güven bandında (confidence interval) hesaplanır.
*   **Navigation Layer (Navigasyon Katmanı):** Nav2 Framework'ü üzerine inşa edilen bu katman, "Dynamic Window Approach (DWA)" ve özelleştirilmiş "A*" rota planlayıcılarını kullanır. Deniz akıntıları, rüzgar sürüklemesi (drift) ve WAM-V'nin özgün tork sınırlamaları hesaba katılarak, engeller arasından en kısa ve en güvenli rota anlık olarak (real-time) optimize edilir.
*   **Coordination Layer (Koordinasyon & MDC):** AQUASYNC'in en kritik bileşenidir. USV, su altındaki AUV için bir mobil GPS baz istasyonu ve akustik haberleşme geçidi (Gateway) görevi görür. Su altındaki GPS sinyali yoksunluğunu, USV'nin akustik olarak yayınladığı konum verileriyle gideren bir navigasyon köprüsü kurulur. Görev sonunda AUV yüzeye çıktığında, USV'nin LARS sistemi, görsel servo kontrolüyle AUV'nin oryantasyonunu algılar ve milimetrik bir hassasiyetle kenetlenme manevrasını tamamlar.

---

## 🛠️ Teknoloji Yığını

*   **İşletim Sistemi & Platform:** **ROS 2 Humble Hawksbill** (Ubuntu 22.04 LTS) - Uzun Süreli Destek (LTS) garantisi, geliştirilmiş gerçek zamanlı (Real-time) performans yetenekleri ve endüstriyel ölçekteki **DDS (Data Distribution Service)** katmanı (eProsima Fast-DDS / Cyclone DDS) sayesinde, sistemimiz düğümler arası haberleşmede sıfıra yakın gecikme ile çalışır.
*   **Yazılım Dilleri:** **Python 3.10+** (Hızlı prototipleme, derin öğrenme model entegrasyonları, YOLO çıkarımları ve üst düzey senaryo mantığı için idealdir) ve **C++ 17/20** (Donanım seviyesindeki sürücüler, yoğun matematiksel hesaplamalar gerektiren EKF (Extended Kalman Filter) ve gerçek zamanlı kontrol döngüleri için kritik performans sağlar).
*   **Yapay Zeka & Algılama:** **YOLOv11** - En son mimari yenilikleri barındıran bu model, özellikle deniz yüzeyindeki parlamalar (reflection) ve su sıçramaları gibi gürültü faktörlerine karşı dirençlidir. Daha küçük model boyutu sayesinde, düşük donanımlı onboard bilgisayarlarda bile 60+ FPS hızında nesne takibi ve sınıflandırma yapabilmektedir.
*   **Robotik Navigasyon:** **Nav2 Framework** - Davranış Ağaçları (Behavior Trees) mimarisi sayesinde, sistemin bir kapıdan geçtikten sonra şamandıra arama moduna geçmesi gibi karmaşık mantıksal geçişler, esnek ve hata payı düşük bir şekilde yönetilir.
*   **Gelişmiş Simülasyon:** **VRX (Virtual RobotX)** - Gazebo Garden motoru üzerine kurulu bu ortam; okyanusun hidrodinamik kuvvetlerini (dalga direnci, kaldırma kuvveti), rüzgarın USV üzerindeki aerodinamik etkilerini ve su altındaki akustik gürültü modellerini birebir simüle ederek, gerçek saha testlerinden önce yazılımın %99 oranda doğrulanmasını sağlar.

---

## 📂 Teknik Modüller ve Derinlemesine Paket İncelemesi

AQUASYNC, her biri belirli bir sorumluluğa sahip olan, birbiriyle ROS 2 arabirimleri (Topics, Services, Actions) üzerinden konuşan bağımsız modüllerden oluşur.

| Paket | Teknik Fonksiyonlar ve İç Yapı |
| :--- | :--- |
| **`aquasync_bringup`** | Bu paket, sistemin orkestra şefidir. İçerisinde barındırdığı karmaşık `blueprint` launch dosyaları sayesinde sensör sürücülerini, koordinat dönüşüm (TF) ağaçlarını, telemetri sunucularını ve kontrolcü düğümlerini belirli bir hiyerarşi ve bağımlılık sırasına göre tek komutla ayağa kaldırır. |
| **`aquasync_navigation`** | `Navigation2` yığınını standart bir kara aracından öteye taşıyarak, deniz araçlarının 3-DOF (Düzlemsel) hareket dinamiğine optimize eder. Dinamik Engel Sakınma (VO - Velocity Obstacles) ve Lokal Planlayıcı (Local Planner) özelleştirmeleriyle, WAM-V'nin ani manevra kabiliyetini en verimli şekilde kullanır. |
| **`aquasync_perception`** | `vision_msgs` ve `sensor_msgs` standartlarını temel alır. Ham LiDAR verilerinden engel kümeleme (Clustering) yapar ve bu kümeleri kamera verileriyle eşleştirerek "Semantic Map" oluşturur. Su altındaki AUV'nin yüzeydeki yansımasını filtreleyerek, sadece gerçek hedeflere odaklanan bir "Target Tracking" sistemi sunar. |
| **`aquasync_mothership`** | Sistemin stratejik beynidir (Mission Control). Bir State Machine (Durum Makinesi) veya Behavior Tree üzerinden; yarışma parkurundaki kapı geçişi, şamandıra slalomu ve AUV bırakma gibi görevler arasındaki mantıksal geçişleri yönetir. Robotik kol veya vinç mekanizmasının kinematik hesaplamaları da bu modüldedir. |
| **`aquasync_comms`** | `MAVLink` protokolünü ROS 2 dünyasına bağlayan `MAVROS` düğümlerini ve özel `Micro-ROS` bridge yapılandırmalarını barındırır. Su altı haberleşmesindeki yüksek paket kaybını tolere edebilmek için özel bir hata düzeltme (Error Correction) ve veri sıkıştırma (Data Compression) katmanı içerir. |
| **`aquasync_description`** | Geminin ve robotun tüm fiziksel parametrelerini (Kütle, Atalet Momenti, Boyutlar) içeren URDF dosyalarını ve yüksek çözünürlüklü 3D Mesh modellerini içerir. Bu paket, sadece görselleştirme için değil, simülasyondaki fizik motorunun (Gazebo) doğru hesaplamalar yapabilmesi için temel verileri sağlar. |

---

## 🏁 Kurulum, Yapılandırma ve Çalıştırma Rehberi

AQUASYNC, yüksek performanslı bir bilgi işlem gücü ve doğru yapılandırılmış bir yazılım ortamı gerektirir. Lütfen aşağıdaki adımları dikkatle takip ediniz.

### 📋 Mimari ve Donanım Gereksinimleri
* **İşlemci (CPU):** Intel Core i7 12. Nesil veya AMD Ryzen 7 5000 Serisi (Minimum 8 Fiziksel Çekirdek - Paralel işlemleme için kritik).
* **Bellek (RAM):** 16GB LPDDR4/5 (DDS mesaj kuyrukları ve simülasyonun akıcılığı için 32GB tavsiye edilir).
* **Grafik İşlemci (GPU):** NVIDIA RTX 3060 veya üzeri (CUDA çekirdekleri, YOLOv11 çıkarımları ve Gazebo'nun fizik tabanlı render motoru için zorunludur).
* **Ağ:** Multi-DDS yapılandırması için multicast destekli bir router ve stabil bir Wi-Fi 6 bağlantısı.
* **İşletim Sistemi:** Native Ubuntu 22.04 LTS (Sanal makineler performans kaybı nedeniyle tavsiye edilmez).

### 💻 Adım Adım Kurulum Prosedürü
```bash
# Workspace hiyerarşisinin ve kaynak dizinlerinin oluşturulması
# Bu adım, ROS 2 geliştirme standartlarına uygun olarak tasarlanmıştır.
mkdir -p ~/aquasync_ws/src && cd ~/aquasync_ws/src
git clone https://github.com/bahattinyunus/AQUASYNC-Multi-Domain-Autonomous-Maritime-System.git .

# ROS 2 ekosistemi ve sistem seviyesindeki bağımlılıkların taranması
# rosdep, paketlerin içerisindeki package.xml dosyalarını analiz ederek eksik kütüphaneleri otomatik yükler.
cd ..
source /opt/ros/humble/setup.bash
rosdep update
rosdep install --from-paths src --ignore-src -r -y --rosdistro humble

# Colcon (Collective Construction) aracıyla derleme işlemi
# Release modu, kodun maksimum hızda çalışması için derleme zamanı optimizasyonlarını (O3) etkinleştirir.
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release

# Çevresel değişkenlerin güncellenmesi ve workspace'in aktif edilmesi
source install/setup.bash

# AQUASYNC ekosistemini, tüm alt modülleri ve simülasyon dünyasını tek bir komutla başlatma
ros2 launch aquasync_bringup simulation.launch.py
```

> [!IMPORTANT]
> **Hata Giderme:** Derleme aşamasında `colcon build` bazı Python uyumluluk hataları verirse, `pip install setuptools==58.2.0` komutuyla ROS 2 Humble'ın gerektirdiği setuptools versiyonuna geri dönebilirsiniz.

---

## 🗺️ Stratejik Yol Haritası (Roadmap) ve Gelecek Hedefleri

AQUASYNC projesi, sürekli genişleyen ve yeni teknolojileri bünyesine katan dinamik bir yapıya sahiptir.

- [x] **Faz 1: Temel Mimari ve Standartlar** – ROS 2 paket yapısının kurulması, mesaj (Interface) tanımlarının yapılması ve transform (TF) hiyerarşisinin belirlenmesi.
- [x] **Faz 2: Dijital İkiz ve Fiziksel Modelleme** – WAM-V ve AUV için gerçekçi URDF/Mesh modellerinin oluşturulması ve Gazebo içindeki hidrodinamik eylemsizlik setlerinin doğrulanması.
- [/] **Faz 3: Algılama ve Yapay Zeka (In Progress)** – YOLOv11 ile su üstündeki dinamik nesnelerin tespiti, LiDAR kümeleme algoritmalarının optimizasyonu ve sensör füzyonunun kararlı hale getirilmesi.
- [ ] **Faz 4: MDC ve LARS Entegrasyonu** – USV tarafından fırlatılan AUV'nin su altında görevini tamamlayıp yüzeye çıkması ve USV'nin LARS sistemiyle %95+ başarı oranıyla geri alınması.
- [ ] **Faz 5: Kontrol Arayüzü ve QA** – Operatörlerin tüm sistemi gerçek zamanlı (Real-time) izleyebileceği Web-Tabanlı bir telemetri GUI'si ve saha testleri için kapsamlı hata analizi araçlarının geliştirilmesi.

---

## 🧑‍💻 Geliştirici Bilgileri ve Vizyonel Yaklaşım

Bu vizyoner proje, geleceğin otonom deniz sistemlerini bugünden inşa etme tutkusu taşıyan, mühendislik disiplini ve yaratıcılığı birleştiren profesyonel bir yaklaşımın ürünüdür.

**Baş Geliştirici:** Bahattin Yunus Çetin
*   **Profesyonel Unvan:** IT Architect & Senior Robotics System Designer
*   **Akademik Durum:** Trabzon / Of - University Student
*   **Uzmanlık Alanları:** Dağıtık Sistem Mimarileri (ROS 2/DDS), Derin Öğrenme (CNN/Transformers) Tabanlı Görüntü İşleme, Otonom Navigasyon ve Swarm Robotik Stratejileri.
*   **Temel Motivasyon:** "Denizlerin sessiz ve gizemli derinliklerini, otonom sistemler ve kolektif yapay zeka ile anlamlı kılmak; robotik işbirliğinde bilinen sınırları zorlayarak global bir etki yaratmak."
*   **İletişim Kanalları:** [LinkedIn](https://www.linkedin.com/in/bahattinyunus/) | [GitHub](https://github.com/bahattinyunus)

---

## 📜 Lisans, Telif Hakları ve Kullanım Şartları

Bu proje **MIT Lisansı** altında lisanslanmıştır ve bu kapsamda korunmaktadır. MIT Lisansı, kullanıcılara hem akademik araştırmalarda hem de ticari projelerde kod tabanını özgürce kullanma, değiştirme ve dağıtma hakkı tanır. Proje kaynak kodlarını kendi çalışmalarınızda kullanırken veya geliştirmeye katkıda bulunurken lütfen [LICENSE](LICENSE) dosyasındaki şartları referans alınız ve atıfta bulununuz.

---

<div align="center">

**"Denizleri otonomlaştırmak sadece kod yazmak değil, doğayla uyumlu algoritmalar geliştirmektir."** 🚢⚓

[Başa Dön ↑](#-project-aquasync)

</div>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🌊 Project-AQUASYNC — YAPAY ZEKA</h3>

<p>
  <i>Akıllı sistemler, veri ve geleceğin teknolojileri için geliştirilen öncü çalışma.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/AQUASYNC-Multi-Domain-Autonomous-Maritime-System#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-YAPAY%20ZEKA-C8102E?style=for-the-badge" alt="PROJECT FOCUS: YAPAY ZEKA" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/AQUASYNC-Multi-Domain-Autonomous-Maritime-System#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
