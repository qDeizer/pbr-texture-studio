# PBR Texture Studio

**Metin isteminden ya da referans görselden, oyun motorlarına hazır ve dikişsiz PBR malzeme setleri üreten yapay zekâ stüdyosu.**

*An AI studio that turns a text prompt or a reference image into game-ready, seamlessly tiling PBR material sets.*

> Bu depo ürünün **ön gösterimidir**. Kaynak kodu kapalıdır; burada yalnızca ürünün ne yaptığı ve nasıl göründüğü yer alır.

![PBR Texture Studio, 3D önizleme](media/01-studio.jpg)

## Ne yapar?

- **İstemden ya da referanstan malzeme.** Tek bir cümle (ör. *"sıcak derzli, sırlı kobalt çini"*) ya da bir fotoğraf yeterli. Stüdyo, oyun motorlarının beklediği tam harita setini 2048 × 2048 çözünürlükte üretir.
- **Birbiriyle tutarlı haritalar.** Renk (albedo), yükseklik, normal (OpenGL ve DirectX), pürüzlülük, metaliklik, ortam kapatma (AO), ışıma ve ORM paketi. Haritalar birbirini bağlam alan bir hatla üretilir, bu yüzden kanallar aynı yüzeyi anlatır.
- **Dikişsiz döşeme.** Dört yönde kesintisiz tekrar, yalnız yatay (trim sheet), yalnız dikey ya da tekrarsız mod. Ham çıktının dikiş skoru ölçülür ve otomatik onarılır (örnekte 49 → 100).
- **Önizle, seç, düzenle.** Birden fazla aday üretilir; beğenilen aday yeni bir istemle yeniden düzenlenebilir.
- **Gerçek derinlikli 3D önizleme.** Küre, küp, düzlem, silindir ve torus düğümü üzerinde kabartmanın silüeti de kırdığı gerçek zamanlı önizleme, ışık ve kamera kontrolü.
- **Tek tıkla dışa aktarma.** Harita PNG'leri, ZIP paketi ve GLB model.
- Malzeme kütüphanesi, favoriler, Türkçe / İngilizce arayüz.

## Ekranlar

| | |
|---|---|
| ![Üretilen harita seti](media/02-maps.jpg) | ![Dikiş analizi ve onarımı](media/03-seam.jpg) |
| **Haritalar.** Tek istemden üretilen 2K harita seti, her harita ayrı indirilebilir. | **Dikiş.** Ham üretim ile onarılmış sonucun 3×3 döşeme karşılaştırması ve dikiş skoru. |
| ![Küp üzerinde kitap rafı malzemesi](media/04-books.jpg) | ![Silindir üzerinde ağaç kabuğu malzemesi](media/06-bark.jpg) |
| **Küp önizleme.** Antika deri ciltli kitap rafı. | **Silindir önizleme.** Likenli meşe kabuğu. |

![Saat mekanizması malzemesi](media/05-clock.jpg)

## Durum

Yerelde çalışan, aktif geliştirilen bir ürün. Herkese açık demo sürümü hazırlık aşamasında.

---

Geliştiren: **Taha Arvas** · [LinkedIn](https://www.linkedin.com/in/taha-arvas/) · [GitHub](https://github.com/qDeizer)
