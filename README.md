# Secure Network Design 🛡️

## 📌 Proje Özeti
Bu proje, kurumsal düzeyde bir ağ güvenlik mimarisini simüle etmek amacıyla oluşturulmuş bir siber güvenlik ev laboratuvarıdır. **pfSense** güvenlik duvarı üzerine inşa edilmiş, **LAN** ve **DMZ** olmak üzere iki izole ağ bölgesi içerir. Ağ trafiğinin derinlemesine analizi ve tehdit tespiti için **Suricata IDS/IPS** entegre edilmiştir.

## 🏗️ Mimari ve Yapılan Çalışmalar
*   **Ağ Segmentasyonu:** İç ağ (LAN) ve dışarıya açık servisler için izole edilmiş altyapı (DMZ).
*   **Suricata IDS/IPS Entegrasyonu:** Her iki ağ bacağında (LAN ve DMZ) eşzamanlı çalışan saldırı tespit ve engelleme sistemi.
*   **Kural Yönetimi (SID Tuning):** Hatalı alarmları (false positive) azaltmak ve ağa yönelik spesifik tehditlere odaklanmak için özel kural yapılandırmaları.
*   **Tehdit Tespiti ve Loglama:** Kötü amaçlı veya şüpheli ağ trafiğinin anlık olarak yakalanıp alarm üretmesi.
*   **Dışa Açılım:** Tünelleme (Ngrok/Cloudflare) mimarisine hazır izole web sunucusu ortamı.

## 📸 Sistemden Görüntüler

### 1. Suricata Arayüz ve Koruma Durumu
*(Buraya `Ekran görüntüsü 2026-07-03 005413.png` dosyasını sürükleyip bırak)*
> **Açıklama:** LAN ve DMZ bacaklarında Suricata'nın aktif olarak yapılandırıldığı arayüz ekranı.

### 2. Kural Yönetimi (SID Overrides)
*(Buraya `Ekran görüntüsü 2026-07-03 020746.png` dosyasını sürükleyip bırak)*
> **Açıklama:** Sistemin gereksinimlerine göre etkinleştirilen/devre dışı bırakılan özel tehdit imzaları (SID).

### 3. Tehdit Tespiti ve Log Ekranı
*(Buraya `Ekran görüntüsü 2026-07-03 022220.png` dosyasını sürükleyip bırak)*
> **Açıklama:** Suricata'nın yakaladığı şüpheli (ATTACK_RESPONSE) ağ trafiğine ait canlı alarm ve log kayıtları.

## 🛠️ Kullanılan Teknolojiler
*   **pfSense:** Güvenlik Duvarı ve Yönlendirme
*   **Suricata:** IDS / IPS Motoru
*   **Kali Linux / Debian:** Yerel servis ve test ortamı
*   **VirtualBox / VMware:** Sanallaştırma Altyapısı
