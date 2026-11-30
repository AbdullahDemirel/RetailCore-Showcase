![RetailCore — ürün vitrini](assets/branding/retailcore-banner.svg)

[English](README.en.md)

# RetailCore

**AI-Powered Multi-Tenant Retail ERP & SaaS Platform**

Akıllı Perakende Yönetimi ve Karar Destek Platformu

RetailCore, tek mağazalı ve çok şubeli perakendeciler için geliştirilen bağımsız bir B2B SaaS platformudur. Mağaza ve depolardaki stok, satış ve tedarik verilerini bir araya getirerek ekiplerin ne zaman satın alma veya şubeler arası transfer yapacağına karar vermesini kolaylaştırır.

## Perakende ekipleri için

| İşletme ihtiyacı | RetailCore ile |
| --- | --- |
| Birden çok şirketi veya şubeyi yönetmek | Şirketler ve şubeler arasında çalışın. Merkezi panelden satış, stok ve bekleyen işleri görün. |
| Raf boşalmadan ve ürünün tarihi geçmeden harekete geçmek | Depo bakiyesini, stok hareketlerini, partileri, sayımları ve SKT uyarılarını takip edin. |
| Kasa ve iadeleri izlemek | Barkodlu demo POS ile satış akışını ve iadelerin stok etkisini inceleyin. |
| Tedarik ve transferlerde kayıp zamanı azaltmak | Tedarikçi, sipariş, onay ve mal kabul kayıtlarını takip edin. Şubeler arası sevkiyatı ve yoldaki stoğu görün. |
| Satış hacmini kârlılıkla birlikte değerlendirmek | Net satış, vergi, brüt kâr ve giderleri inceleyin. Raporları CSV, Excel ve PDF olarak alın. |
| Stok kararlarını geçmiş talebe dayandırmak | 7, 14 ve 30 günlük talep tahminlerini inceleyin. Yetkili onayıyla satın alma veya transfer önerisini taslağa dönüştürün. |
| Görevleri ve operasyonları denetlemek | Kullanıcılara rol ve görev yeri atayın. Denetim kayıtlarını ve sistem sağlığını izleyin. |

## Çalışan üründen ekranlar

Görüntüler yerel MVP’den, sentetik Demo Market verileriyle alındı.

<table>
  <tr><td width="50%"><img src="assets/screenshots/01-product.png" alt="Ürün tanıtımı"><br><b>Ürün tanıtımı</b></td>
  <td width="50%"><img src="assets/screenshots/02-dashboard.png" alt="Merkezi yönetim paneli"><br><b>Merkezi yönetim paneli</b></td></tr>
  <tr><td width="50%"><img src="assets/screenshots/03-inventory.png" alt="Stok yönetimi"><br><b>Stok yönetimi</b></td>
  <td width="50%"><img src="assets/screenshots/04-pos.png" alt="Demo kasa"><br><b>Demo kasa</b></td></tr>
  <tr><td width="50%"><img src="assets/screenshots/05-finance.png" alt="Finansal analiz"><br><b>Finansal analiz</b></td>
  <td width="50%"><img src="assets/screenshots/06-forecast.png" alt="Talep tahmini"><br><b>Talep tahmini</b></td></tr>
</table>

## Teknoloji vitrini

![Java 21, Spring Boot, React, PostgreSQL, Python, Docker](assets/branding/technology-badges.svg)

| Alan | Teknolojiler |
| --- | --- |
| Backend | Java 21, Spring Boot, Spring Security, Spring Data JPA |
| Frontend | React, TypeScript, Tailwind CSS, Vite |
| Veri | PostgreSQL, Flyway |
| Tahmin | Python, FastAPI, scikit-learn |
| Dağıtım ve izleme | Docker, GitHub Actions iş akışları, Nginx, Prometheus, Grafana |
| Kalite | JUnit, Testcontainers, Pytest, Vitest, Playwright, k6 |

## Seçilmiş mühendislik örnekleri

Bu dört kısa kesit vitrin için hazırlanmış temsili örneklerdir.

- [Spring Boot REST Controller](code-samples/rest-controller.md) — HTTP 201, doğrulama ve servis sınırı.
- [Java DTO ve doğrulama](code-samples/dto-validation.md) — bildirimsel alan kuralları.
- [React ve TypeScript](code-samples/react-typescript.md) — tipli yükleniyor, boş ve dolu durumlar.
- [JUnit birim testi](code-samples/junit-validation.md) — geçerli giriş ve sınır durumları.

## Geliştirme durumu

Çalışan bir yerel MVP. Son personel ve uygulama doğrulamasında 25 Java testi, 4 Vitest ve 4 Playwright testi geçti. ML servisinin son tam yerel koşusunda 8 Pytest geçti. Demo kasa belgeleri mali fiş olarak kullanılamaz. Tam çevrimdışı POS, gerçek dış ERP/POS bağlantısı ve canlı üretim dağıtımı doğrulanmadı.

## Fikrî mülkiyet

RetailCore, bağımsız olarak geliştirilen bir B2B SaaS platformudur. Bu repository yalnızca ürün tanıtımı ve seçilmiş teknik örneklerin sergilenmesi amacıyla hazırlanmıştır. Uygulamanın kaynak kodları ticari geliştirme amacıyla özel tutulmaktadır. RetailCore'a ait özgün içeriklerin tüm hakları saklıdır.
