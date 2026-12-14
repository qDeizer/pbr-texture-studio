# PBR Texture Studio

**Metin isteminden ya da referans görselden, oyun motorlarına hazır ve dikişsiz PBR malzeme setleri üreten yapay zekâ stüdyosu.**

*An AI studio that turns a text prompt or a reference image into game-ready, seamlessly tiling PBR material sets.*

> Bu depo ürünün **ön gösterimidir**. Kaynak kodu kapalıdır; burada yalnızca ürünün ne yaptığı ve nasıl göründüğü yer alır.

![PBR Texture Studio, lavlı volkanik kaya malzemesi 3D önizlemede](media/01-studio.jpg)

## Ne yapar?

- **İstemden ya da referanstan malzeme.** Tek bir cümle (ör. *"sıcak derzli, sırlı kobalt çini"*) ya da bir fotoğraf yeterli. Stüdyo, oyun motorlarının beklediği tam harita setini 2048 × 2048 çözünürlükte üretir.
- **Birbiriyle tutarlı haritalar.** Renk (albedo), yükseklik, normal (OpenGL ve DirectX), pürüzlülük, metaliklik, ortam kapatma (AO), ışıma ve ORM paketi. Haritalar birbirini bağlam alan bir hatla üretilir, bu yüzden kanallar aynı yüzeyi anlatır.
- **Dikişsiz döşeme.** Dört yönde kesintisiz tekrar, yalnız yatay (trim sheet), yalnız dikey ya da tekrarsız mod. Ham çıktının dikiş skoru ölçülür, gerekirse otomatik onarılır.
- **Önizle, seç, düzenle.** Birden fazla aday üretilir; beğenilen aday yeni bir istemle yeniden düzenlenebilir.
- **Gerçek derinlikli 3D önizleme.** Küre, küp, düzlem, silindir ve torus düğümü üzerinde kabartmanın silüeti de kırdığı gerçek zamanlı önizleme, ışık ve kamera kontrolü.
- **Tek tıkla dışa aktarma.** Harita PNG'leri, ZIP paketi ve GLB model.
- Malzeme kütüphanesi, favoriler, Türkçe / İngilizce arayüz.

## Favori materyaller

Stüdyoda üretilmiş, kütüphanede favoriye alınmış malzemeler; hepsi aynı 3D önizlemede küre üzerinde.

![Favori materyaller](media/02-favoriler.jpg)

## Ekranlar

| | |
|---|---|
| ![Küp üzerinde kargo kartonu](media/03-karton-kup.jpg) | ![Silindir üzerinde oymalı kireçtaşı korniş](media/04-kiretasi-silindir.jpg) |
| **Kargo kartonu, küp.** Aşınmış yüzeyin altından oluklu iç katman ve bant izleri çıkıyor. | **Oymalı kireçtaşı korniş, silindir.** Yatay döşenen trim sheet bir sütunu saran mimari bezeme olarak. |
| ![Düzlem üzerinde elektrik röle panosu](media/05-elektrik-panosu.jpg) | ![Elektrik panosunun harita seti](media/06-haritalar.jpg) |
| **Elektrik röle panosu, düzlem.** Kablo demetleri, seramik izolatörler ve bakır baralar. | **Haritalar.** Aynı malzemenin 2K harita seti; her harita ayrı indirilebilir. |

![Lavlı volkanik kaya, 3×3 döşeme](media/07-dikis.jpg)

**Dikiş.** Lavlı volkanik kayanın ham ve sonuç halinin 3×3 döşeme karşılaştırması; dikişsizlik skoru 100.

## Durum

Yerelde çalışan, aktif geliştirilen bir ürün. Herkese açık demo sürümü hazırlık aşamasında.

---

Geliştiren: **Taha Arvas** · [LinkedIn](https://www.linkedin.com/in/taha-arvas/) · [GitHub](https://github.com/qDeizer)
