# 🚀 DuyuruNet - Inception Production Dokümanı

## 1. Proje Genel Bakış

### 1.1 Proje Tanımı
**DuyuruNet**, kurumsal ortamlarda departman bazlı duyuru yönetimi ve takvim entegrasyonu sağlayan web tabanlı bir uygulamadır. Sistem, yöneticilerin duyuru oluşturmasını ve çalışanların departmanlarına uygun duyuruları görüntülemesini sağlar.

### 1.2 Proje Vizyonu
"Kurumsal iletişimde departman bazlı, akıllı ve entegre duyuru yönetimi sunan lider platform olmak"

### 1.3 Proje Misyonu
"Doğru bilgiyi, doğru kişiye, doğru zamanda ulaştırarak kurumsal verimliliği artırmak"

## 2. Stakeholder Analizi

### 2.1 Ana Stakeholderlar
| Stakeholder | Rol | Sorumluluk | Beklenti |
|-------------|-----|------------|----------|
| **Proje Sponsoru** | Agile Dersi Hocası | Proje değerlendirme | Kaliteli deliverable |
| **Product Owner** | Öğrenci Takım Lideri | Gereksinim yönetimi | İş değeri yaratma |
| **Development Team** | Öğrenci Geliştiriciler | Uygulama geliştirme | Sprint hedeflerini karşılama |
| **End Users - Yöneticiler** | Duyuru oluşturanlar | Duyuru yönetimi | Kolay ve hızlı duyuru paylaşımı |
| **End Users - Çalışanlar** | Duyuru tüketicileri | Duyuru takibi | İlgili duyuruları görme |

### 2.2 Stakeholder İhtiyaçları
- **Yöneticiler:** Merkezi duyuru yönetimi, departman hedefleme, etkinlik takvimi
- **Çalışanlar:** Kişiselleştirilmiş duyuru akışı, takvim entegrasyonu, kolay erişim
- **IT Departmanı:** Güvenli, ölçeklenebilir, bakımı kolay sistem

## 3. Proje Kapsamı

### 3.1 Kapsam Dahili (In-Scope)
✅ **Kullanıcı Yönetimi**
- Yönetici ve çalışan rolleri
- Kullanıcı kayıt/giriş sistemi
- Profil yönetimi

✅ **Departman Yönetimi**
- Departman oluşturma/düzenleme
- Çalışan-departman eşleştirmesi
- Departman bazlı erişim kontrolü

✅ **Duyuru Yönetimi**
- Genel ve departman bazlı duyuru oluşturma
- Duyuru düzenleme/silme
- Duyuru görüntüleme ve listeleme

✅ **Takvim Entegrasyonu**
- Tarih bazlı duyuruların takvim sistemi
- Renk kodlaması (kırmızı/yeşil)
- Etkinlik detayları

✅ **Arayüz ve UX**
- Responsive web tasarım
- Kullanıcı dostu arayüz
- Dashboard ekranları

### 3.2 Kapsam Dışı (Out-of-Scope)
❌ **İlk versiyonda olmayacaklar:**
- Mobil uygulama
- E-mail/SMS bildirimleri
- Çoklu dil desteği
- Dosya ekleri
- Gelişmiş raporlama
- API entegrasyonları
- Sosyal medya paylaşımı

## 4. Gereksinim Analizi

### 4.1 Fonksiyonel Gereksinimler

#### 4.1.1 Kullanıcı Yönetimi (Epic 1)
**US-001:** Yönetici Girişi
> *As a* yönetici  
> *I want to* sisteme güvenli şekilde giriş yapmak  
> *So that* duyuru yönetimi işlemlerini gerçekleştirebilirim

**Kabul Kriterleri:**
- Email/şifre ile giriş
- Başarısız giriş için hata mesajı
- "Beni hatırla" seçeneği

**US-002:** Çalışan Girişi
> *As a* çalışan  
> *I want to* sisteme giriş yapmak  
> *So that* departmanıma uygun duyuruları görebilirim

#### 4.1.2 Departman Yönetimi (Epic 2)
**US-003:** Departman Oluşturma
> *As a* yönetici  
> *I want to* yeni departman oluşturmak  
> *So that* çalışanları organize edebilirim

**US-004:** Çalışan-Departman Eşleştirmesi
> *As a* yönetici  
> *I want to* çalışanları departmanlara atamak  
> *So that* departman bazlı duyuru gönderebilirim

#### 4.1.3 Duyuru Yönetimi (Epic 3)
**US-005:** Genel Duyuru Oluşturma
> *As a* yönetici  
> *I want to* genel duyuru oluşturmak  
> *So that* tüm çalışanlara ulaşabilirim

**US-006:** Departman Bazlı Duyuru
> *As a* yönetici  
> *I want to* belirli departmana duyuru göndermek  
> *So that* hedefli iletişim kurabilirim

**US-007:** Tarih Bazlı Duyuru
> *As a* yönetici  
> *I want to* toplantı/etkinlik duyurusu oluşturmak  
> *So that* çalışanlar takvimlerine ekleyebilsin

**US-008:** Duyuru Görüntüleme
> *As a* çalışan  
> *I want to* bana uygun duyuruları görmek  
> *So that* güncel bilgileri takip edebilirim

#### 4.1.4 Takvim Entegrasyonu (Epic 4)
**US-009:** Takvim Görünümü
> *As a* çalışan  
> *I want to* duyuruları takvim formatında görmek  
> *So that* etkinlikleri planlayabilirim

**US-010:** Renk Kodlaması
> *As a* çalışan  
> *I want to* departman duyurularını kırmızı, genel duyuruları yeşil görmek  
> *So that* duyuru tiplerini hızlıca ayırt edebilirim

### 4.2 Non-Fonksiyonel Gereksinimler

#### 4.2.1 Performans
- Sayfa yükleme süresi < 3 saniye
- Eş zamanlı 100 kullanıcı desteği
- Veritabanı sorgu süreleri < 1 saniye

#### 4.2.2 Güvenlik
- HTTPS protokolü kullanımı
- Şifre hashleme (bcrypt)
- Session yönetimi
- SQL injection koruması

#### 4.2.3 Kullanılabilirlik
- Responsive tasarım (mobil uyumlu)
- Accessible design (WCAG 2.1 AA)
- Türkçe arayüz
- Kolay navigation

#### 4.2.4 Ölçeklenebilirlik
- Modüler kod yapısı
- Database normalizasyonu
- API-ready mimari

## 5. Teknik Mimari

### 5.1 Teknoloji Stack'i
**Frontend:**
- HTML5, CSS3, JavaScript (ES6+)
- Bootstrap 5 (Responsive framework)
- Chart.js (Takvim görselleştirme)

**Backend:**
- Node.js + Express.js
- JWT (Authentication)
- bcrypt (Password hashing)

**Database:**
- MySQL/PostgreSQL
- Sequelize ORM

**Development Tools:**
- Git (Version control)
- VS Code
- Postman (API testing)

### 5.2 Sistem Mimarisi
```
[Frontend (Web UI)] 
      ↓ HTTP/HTTPS
[Backend API Server]
      ↓ SQL
[Database Layer]
```

### 5.3 Database Schema (Temel Tablolar)
```sql
Users (id, email, password, role, department_id, created_at)
Departments (id, name, description, created_at)
Announcements (id, title, content, type, department_id, event_date, created_by, created_at)
UserAnnouncements (user_id, announcement_id, is_read, read_at)
```

## 6. Proje Planlaması

### 6.1 Sprint Planı (2 haftalık sprintler)

#### Sprint 1 (Hafta 1-2): Foundation
**Sprint Goal:** "Temel altyapı ve kullanıcı sistemi"
- Proje setup (Git, environment)
- Database tasarımı ve kurulumu
- Kullanıcı kayıt/giriş sistemi
- Temel frontend layout

#### Sprint 2 (Hafta 3-4): Core Features
**Sprint Goal:** "Departman yönetimi ve temel duyuru sistemi"
- Departman CRUD işlemleri
- Kullanıcı-departman yönetimi
- Duyuru oluşturma/listeleme
- Temel yetkilendirme

#### Sprint 3 (Hafta 5-6): Advanced Features
**Sprint Goal:** "Takvim entegrasyonu ve filtreleme"
- Departman bazlı duyuru filtreleme
- Takvim görünümü geliştirme
- Renk kodlaması sistemi
- Tarih bazlı duyuru işlemleri

#### Sprint 4 (Hafta 7-8): Polish & Testing
**Sprint Goal:** "UI/UX iyileştirme ve test"
- Responsive design tamamlama
- Bug fixing ve optimization
- User acceptance testing
- Deployment preparation

### 6.2 Risk Analizi ve Azaltma Stratejileri

| Risk | Olasılık | Etki | Azaltma Stratejisi |
|------|----------|------|-------------------|
| **Teknik zorluklar** | Orta | Yüksek | Prototype geliştirme, teknical spike |
| **Zaman kısıtı** | Yüksek | Yüksek | MVP yaklaşımı, öncelik sıralaması |
| **Scope creep** | Orta | Orta | Net scope definition, change management |
| **Team üyesi eksikliği** | Düşük | Yüksek | Cross-training, knowledge sharing |

### 6.3 Definition of Done (DoD)
✅ **Feature Level:**
- Tüm kabul kriterleri karşılandı
- Unit testler yazıldı ve geçiyor
- Code review tamamlandı
- Documentation güncellendi

✅ **Sprint Level:**
- Tüm user storyler tamamlandı
- Integration testleri geçiyor
- Demo hazır
- Sprint retrospective yapıldı

✅ **Release Level:**
- Tüm sprintler tamamlandı
- End-to-end testler geçiyor
- Production deployment başarılı
- User acceptance criteria karşılandı

## 7. Başarı Metrikleri

### 7.1 Agile Metrikleri
- **Velocity:** Sprint başına tamamlanan story point
- **Burndown:** Sprint ilerlemesi
- **Sprint Success Rate:** Tamamlanan story oranı

### 7.2 Product Metrikleri
- **User Adoption:** Aktif kullanıcı sayısı
- **Feature Usage:** Duyuru oluşturma/görüntüleme oranları
- **User Satisfaction:** Demo feedback skorları

### 7.3 Technical Metrikleri
- **Code Quality:** Sonar metrics
- **Performance:** Response time measurements
- **Bug Rate:** Production bug count

## 8. Delivery Timeline

| Milestone | Tarih | Deliverable |
|-----------|-------|-------------|
| **Sprint 1 Demo** | Hafta 2 sonu | Kullanıcı sistemi demo |
| **Sprint 2 Demo** | Hafta 4 sonu | Departman ve duyuru sistemi |
| **Sprint 3 Demo** | Hafta 6 sonu | Takvim entegrasyonu |
| **Final Delivery** | Hafta 8 sonu | Complete MVP + Documentation |

## 9. Ekip Organizasyonu

### 9.1 Roller ve Sorumluluklar
- **Product Owner:** Backlog yönetimi, stakeholder iletişimi
- **Scrum Master:** Süreç yönetimi, engel kaldırma
- **Frontend Developer:** UI/UX implementation
- **Backend Developer:** API ve veritabanı geliştirme
- **QA Tester:** Test stratejisi ve kalite güvence

### 9.2 Agile Ceremoniler
- **Daily Standups:** Her gün 15 dakika
- **Sprint Planning:** Sprint başında 2 saat
- **Sprint Review:** Sprint sonunda 1 saat
- **Sprint Retrospective:** Sprint sonunda 45 dakika

---

## 📋 Sonuç

Bu inception production dokümanı, **DuyuruNet** projesinin başarılı bir şekilde teslim edilmesi için gerekli tüm planlamayı içermektedir. Agile metodoloji kullanarak, risk yönetimi ile birlikte iterative geliştirme süreci benimsenmiştir.

**Anahtar Başarı Faktörleri:**
1. Net ve ölçülebilir gereksinimler
2. Risk bazlı geliştirme stratejisi  
3. Düzenli stakeholder iletişimi
4. Kalite odaklı delivery süreçleri

*Bu dokümanda belirtilen plan ve süreçler, proje yaşam döngüsü boyunca gözden geçirilecek ve güncellenecektir.*