<!-- AUTO:START -->
# Yapay-zeka

## Kısa Açıklama

Bu depo, iki farklı etkileşimli oyun prototipi içerir:

- **Sonsuzluk Yankısı (`Oyun.js`)**: Uzay temalı, seçimlere dayalı etkileşimli bir hikâye oyunu bileşenidir. Oyuncu; Kaptan Kaan, Mühendis Elif, Güvenlik Amiri Demir, Dr. Selin ve Yapay Zeka ECHO karakterleriyle farklı dallara ve sonlara ilerler.
- **Ağ Akademisi (`Oyun.html`)**: OSI katmanları, IP adresleme ve ağ protokolleri üzerine çoktan seçmeli sorular sunan web tabanlı eğitici bir quiz uygulamasıdır.

Depodaki kod örnekleri kısmi olarak paylaşıldığından, dosyaların tamamı ve varsa diğer yardımcı dosyalar hakkında ek bilgi bulunmamaktadır.

## Kullanılan Teknolojiler

- **Mobil Oyun (`Oyun.js`)**:
  - React (`useState`, `useEffect`)
  - `lucide-react` ikon kütüphanesi
  - Tailwind CSS sınıf yapısı
- **Web Tabanlı Eğitici Uygulama (`Oyun.html`)**:
  - HTML5 ve CSS3
  - Vanilla JavaScript
  - Tailwind CSS (CDN üzerinden) ve Inter yazı tipi

*Not: `Oyun.js` için paket yöneticisi yapılandırması (`package.json`) ve hedef çalışma ortamı mevcut veride belirtilmediği için bilinmemektedir.*

## Klasör Yapısı

```text
Yapay-zeka/
├── Mobil-Uygulama/
│   └── Mobil Oyun/
│       └── Oyun.js
└── Oyun-Tasarımı/
    └── Web Tabanlı Uygulama (Eğitici)/
        └── Oyun.html
```

## Kurulum ve Çalıştırma

**Web Tabanlı Uygulama (`Oyun.html`):**
1. Depo dosyalarını yerel bilgisayarınıza alın.
2. `Oyun-Tasarımı/Web Tabanlı Uygulama (Eğitici)/Oyun.html` dosyasını modern bir web tarayıcısında açın.
3. Harici stil ve yazı tipi kaynaklarının yüklenmesi için internet bağlantısı gerekir.

**Mobil Oyun (`Oyun.js`):**
- Depoda `package.json`, bağımlılık listesi veya başlatma betikleri bulunmadığından doğrudan kurulum ve çalıştırma komutları **bilinmemektedir**.
- Dosya `SpaceAdventureApp` adlı bir React bileşeni dışa aktarır; çalıştırmak için React ve `lucide-react` içeren bir projeye entegre edilmesi ve kesilmiş kod bölümlerinin tamamlanması gerekir.

## Kullanım Örneği

**Ağ Akademisi (`Oyun.html`):**
- Ana ekranda **OSI Katmanları 101** veya **IP ve Protokoller** derslerinden birini seçerek çoktan seçmeli soruları yanıtlayabilirsiniz.

**Sonsuzluk Yankısı (`Oyun.js`):**
- Tam dosya içeriği paylaşılmadığı için eksik kısımlar tamamlandıktan sonra mevcut bir React uygulamasında şu şekilde kullanılabilir:

```jsx
import SpaceAdventureApp from './Oyun';

export default function App() {
  return <SpaceAdventureApp />;
}
```
<!-- AUTO:END -->
