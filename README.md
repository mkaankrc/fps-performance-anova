# FPS Oyunlarında Nişangah (Crosshair) Türü, Oyuncu Yeteneği ve Isınma Sürecinin Performans Üzerine Etkilerinin İstatistiksel Analizi

Bu depo, FPS (First-Person Shooter) oyunlarında nişangah türü, bireysel oyuncu farklılıkları ve kısa süreli ısınma turlarının atış performansı üzerindeki etkilerini inceleyen istatistiksel deney tasarımı çalışmasını içermektedir.

**Hacettepe Üniversitesi İstatistik Bölümü — İST367 İstatistiksel Yöntemler II** dersi kapsamında hazırlanmıştır.

---

## Genel Bakış

Rekabetçi FPS oyuncuları arasında oyun içi nişangah (crosshair) ayarlarını değiştirmenin atış performansını doğrudan artırdığına dair yaygın bir algı bulunmaktadır. Bu çalışma, **AimLabs (Headshot modu)** üzerinden kontrollü koşullarda toplanan deneysel verilerle bu algıyı **IBM SPSS Statistics** ($\alpha = 0.05$) kullanarak test etmektedir.

### Deneysel Tasarım
- **Bağımlı Değişken:** Skor (sürekli)
- **İncelenen Faktörler:**
  - **Oyuncu:** 4 seviye (`O1`, `O2`, `O3`, `O4`)
  - **Nişangah (Crosshair) Türü:** 2 seviye (`Artı`, `Nokta`)
  - **Tur (Tekrarlı Ölçüm):** Arka arkaya 3 tur (`T1`, `T2`, `T3`)
- **Örneklem Büyüklüğü:** $N = 48$ gözlem (veriler 2 farklı günde toplanmış olup `Gün` değişkeni kurulan istatistiksel modellerin kapsamı dışında tutulmuştur)

---

## Yöntem ve Temel Bulgular

### 1. Varsayım Kontrolleri
- **Normallik (Shapiro-Wilk Testi, oyuncu grupları bazında):** Tüm gruplarda $p > 0.05$ (oyuncu grupları bazında normal dağılımdan anlamlı bir sapmaya ilişkin kanıt elde edilmemiştir).
- **Varyansların Homojenliği (Levene Testi, oyuncu grupları bazında):** $p = 0.027 < 0.05$ (varyans homojenliği ihlal edildiğinden İki Yönlü ANOVA sonuçlarıyla birlikte **HC3 dirençli standart hataları** raporlanmıştır).

### 2. Çok Etkenli Deney Düzeni: Oyuncu × Nişangah (İki Yönlü ANOVA ve HC3)
| Etki | Test / Kaynak | İstatistik | p-değeri | Kısmi $\eta^2$ | Sonuç |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Oyuncu Ana Etkisi** | Type III ANOVA | $F = 15.569$ | $< 0.001$ | $0.539$ | İstatistiksel Olarak Anlamlı |
| **Nişangah Ana Etkisi** | Type III ANOVA | $F = 3.128$ | $0.085$ | $0.073$ | Anlamlı Değil |
| **Oyuncu × Nişangah** | Type III ANOVA | $F = 0.083$ | $0.969$ | $0.006$ | Anlamlı Değil |
| **Nişangah (Ref. Oyuncu 4)** | HC3 Dirençli Tahmin | $t = -0.967$ | $0.340$ | $0.023$ | Anlamlı Değil |

- **Artı** ve **Nokta** nişangah türleri arasında istatistiksel olarak anlamlı bir ana etki veya oyuncuya özgü etkileşim bulunmamıştır.
- Skor varyansının en büyük bölümünü oyuncular arası bireysel farklılıklar açıklamaktadır.

### 3. Tekrarlı Ölçümlü ANOVA: Isınma Etkisi (1–3. Turlar)
- **Mauchly Küresellik Testi:** $W = 0.693$, $p = 0.077 > 0.05$ (küresellik varsayımı sağlanmıştır).
- **Grup İçi Etki (Tur):** $F(2, 30) = 8.077$, **$p = 0.002$**, Kısmi $\eta^2 = 0.350$.
- Arka arkaya oynanan turlar arasında istatistiksel olarak anlamlı farklılık bulunmuş; profil grafiğinde ortalama skorların 1. turdan 3. tura doğru belirgin bir artış eğilimi gösterdiği gözlenmiştir.

---

## Sınırlılıklar
- Veri toplama sürecindeki `Gün` faktörü mevcut istatistiksel modellere dahil edilmemiştir.
- Gözlemler sınırlı sayıda (4) oyuncudan elde edilmiştir.
- Tekrarlı ölçümlerin aynı dört oyuncudan elde edilmesi nedeniyle gözlemler arası bağımlılık, sonuçların yorumlanmasında dikkate alınması gereken bir sınırlılıktır.

---

## Tam Rapor
Tüm SPSS çıktı tablolarını, hipotez testlerini ve profil grafiğini içeren tam akademik rapora buradan ulaşabilirsiniz:
- [IST367_DonemOdevi.pdf](./IST367_DonemOdevi.pdf)

> **Not:** Analizler **IBM SPSS Statistics** yazılımı ile yapılmıştır. Ham veri seti arşivlenmiş olup bu depoda yer almamaktadır.

---

## Yazar
**Muzaffer Kaan Karcı**  
Hacettepe Üniversitesi, İstatistik Bölümü
