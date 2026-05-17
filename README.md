# 🎬 Movie Database v3

![React](https://img.shields.io/badge/React-18.2.0-blue?style=for-the-badge&logo=react)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?style=for-the-badge&logo=javascript)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.0-38B2AC?style=for-the-badge&logo=tailwind-css)
![API](https://img.shields.io/badge/REST_API-Integration-green?style=for-the-badge)

> 🎯 Workintech Fullstack Genç Programı - 9. Ay Projesi

Movie Database v3, kullanıcıların film ekleyebileceği, düzenleyebileceği, silebileceği ve favorilerine ekleyebileceği modern bir React uygulamasıdır. Dark mode desteği ve responsive tasarımı ile kullanıcı deneyimini ön planda tutar.

---

## ✨ Özellikler

### 🎞️ Film Yönetimi (CRUD)
- **Listeleme**: Tüm filmleri görüntüleme
- **Ekleme**: Yeni film ekleme formu (`/movies/add`)
- **Düzenleme**: Mevcut filmi güncelleme (`/movies/edit/:id`)
- **Silme**: Film silme işlemi (onaylı)

### ⭐ Favori Sistemi
- Filmleri favorilere ekleme/çıkarma
- Aynı filmin tekrar eklenmesini engelleme
- Favorilerden silme işlemi

### 🌙 Dark Mode
- `useLocalStorage` hook ile kalıcı tema tercihi
- `s11d3` anahtarı ile localStorage entegrasyonu
- Smooth transition efektleri

### 🔗 API Entegrasyonu
Base URL: https://nextgen-project.onrender.com/api/s11d3
GET /movies → Tüm filmleri getir
GET /movies/:id → Tek film detayı
POST /movies → Yeni film ekle
PUT /movies/:id → Film güncelle
DELETE /movies/:id → Film sil

---

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler
- Node.js (v16+)
- npm veya yarn

### Adımlar

```bash
# 1. Repoyu klonlayın
git clone https://github.com/kullanici-adiniz/movie-database-v3.git

# 2. Proje dizinine gidin
cd movie-database-v3

# 3. Bağımlılıkları yükleyin
npm install

# 4. Geliştirme sunucusunu başlatın
npm run dev
Uygulama varsayılan olarak http://localhost:5173 adresinde çalışacaktır.

📁 Proje Yapısı
src/
├── components/
│   ├── AddMovieForm.jsx    # Yeni film ekleme formu
│   ├── EditMovieForm.jsx   # Film düzenleme formu
│   ├── Movie.jsx           # Tek film kartı bileşeni
│   └── MovieList.jsx       # Film listesi bileşeni
├── hooks/
│   └── useLocalStorage.jsx # localStorage hook'u
├── App.jsx                 # Ana bileşen ve routing
├── main.jsx                # Entry point
└── index.css               # Global stiller (Tailwind)

🧪 Test Senaryoları
Yeni film ekleme ve listeye yansıma
Film düzenleme ve güncel verinin API'ye gönderilmesi
Film silme ve state'in güncellenmesi
Favori ekleme/çıkarma (tekil kontrol)
Dark mode toggle ve localStorage kaydı
Responsive tasarım kontrolü (mobile/desktop)

Bu proje Workintech Fullstack Genç Programı eğitim amaçlı geliştirilmiştir. MIT Lisansı altında dağıtılmaktadır.