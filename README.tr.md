# YK Skills: oyun, video ve gönderi yaparken kullandıklarım

[English](README.md) · **Türkçe**

Tek kişilik oyun stüdyosu **Yeda Games** ([yedagames.com](https://yedagames.com)) için **Yasir Kaya** ([yasirkaya.com](https://yasirkaya.com)) tarafından hazırlandı.

Küçük oyunlar yaparken, kısa video hazırlarken, sosyal medyayı yürütürken ve arayüzleri güzelleştirirken kullandığım [Claude Code](https://claude.com/claude-code) skill ve eklentileri. İnceleyip almadıklarım da listede.

Bu depo yalnızca başkalarının çalışmalarına link verir. Kimsenin skill dosyası buraya kopyalanmadı, açıklamalar da bana ait. Lisanslar, yazıldığı tarihte (Aralık 2026) depoların gösterdiği gibidir. Bir şeyi yeniden kullanmadan önce kaynağından kontrol et.

## İçindekiler

- [Skill nasıl kurulur ve çağrılır](#skill-nasıl-kurulur-ve-çağrılır)
- [Oyun geliştirme](#oyun-geliştirme)
- [Video](#video)
- [Sosyal medya](#sosyal-medya)
- [Arayüz ve tasarım](#arayüz-ve-tasarım)
- [Genel ve fikir](#genel-ve-fikir)
- [Kendi proje skill'lerim](#kendi-proje-skilllerim)
- [İnceleyip almadıklarım](#inceleyip-almadıklarım)

## Skill nasıl kurulur ve çağrılır

Skill, içinde `SKILL.md` dosyası olan bir klasördür. Yapay zekâya tek bir iş türünü nasıl yapacağını anlatır.

- **skills aracıyla:** `npx skills add <sahip/depo>` yazıp istediklerini seç ([vercel-labs/skills](https://github.com/vercel-labs/skills)).
- **Elle:** skill klasörünü `~/.claude/skills/<ad>/` (bütün projeler) ya da `.claude/skills/<ad>/` (tek proje) altına kopyala.
- **Eklentiler:** Claude eklenti dizininden ekle ya da deponun README dosyasındaki adımları izle.
- **Çağırma:** çoğu skill, isteğin açıklamasına uyduğunda kendiliğinden devreye girer. `/<ad>` yazarak da çağırabilirsin. Yalnızca yazınca çalışanları tabloda belirttim.

Bir skill'i kurmadan önce oku, özellikle içinde çalıştırılabilir dosya varsa.

## Oyun geliştirme

| Skill | Ne yapar, ne zaman kullanılır | Neden seçtim | Kaynak ve lisans |
|---|---|---|---|
| `pixijs` | Konulara ayrılmış PixiJS v8 başvuru kaynağı. PixiJS kodu yazmadan ya da düzeltmeden önce. | PixiJS'in kendi deposundan geliyor, bana da tek motor yetiyor. | [pixijs/pixijs](https://github.com/pixijs/pixijs/tree/main/skills/pixijs) · MIT |
| `aso` | App Store ve Google Play sayfasını inceleyip iyileştirir: başlık, anahtar kelime, açıklama, ekran görüntüsü. Mağaza sayfası hazırlarken. | Mağaza sayfasının ayrı bir kontrol listesi gerekiyor. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills/tree/main/skills/aso) · MIT |
| `production-audit` | Uygulama yayına hazır mı, yalnızca eldeki dosyalara bakarak denetler. Yayından ya da büyük bir birleştirmeden sonra. | Kodu dışarıdaki bir denetim servisine göndermiyor. | [affaan-m/ECC](https://github.com/affaan-m/ECC/tree/main/skills/production-audit) · MIT |
| `game-trend-skills` (eklenti) | Mobil ve web oyunları için sekiz skill: trend taraması, fikir üretme ve değerlendirme, sosyal akımlar, metrikler, kodlama brifi, bütçesiz yayın. | Küçük bütçeli tek kişilik geliştiriciler için yapılmış. | [malicaki/game-trend-skills](https://github.com/malicaki/game-trend-skills) · MIT |

## Video

| Skill | Ne yapar, ne zaman kullanılır | Neden seçtim | Kaynak ve lisans |
|---|---|---|---|
| `remotion-best-practices` | Doğru Remotion rehberine yönlendiren giriş kapısı. React ile video işlerinde ilk bu. | Videolarımın hepsini Remotion ile yapıyorum. | [remotion-dev/skills](https://github.com/remotion-dev/skills) · lisans dosyası görünmüyor |
| `remotion-create` | Yeni Remotion videosu başlatır. | Aynı setin parçası. | aynı depo |
| `remotion-markup` | Animasyon, efekt, zamanlama, ses ve geçişler. | Kompozisyon yazarken en çok gereken bu. | aynı depo |
| `remotion-captions` | Altyazı çıkarır, gösterir ve canlandırır. | Çok kişi sesi kapalı izliyor. | aynı depo |
| `remotion-multimedia` | Mediabunny ile medya dosyaları: süre ve boyut okuma gibi. | Görüntü ve ses dosyaları için. | aynı depo |
| `remotion-render` | Video, tek kare ya da düzenlenebilir zaman çizelgesi çıkarır. | Her videonun son adımı. | aynı depo |
| `remotion-studio` | Canlı önizleme açar. | Render almadan önce bakıp düzeltmek için. | aynı depo |
| `video-shotcraft` (eklenti) | Bir web sayfasını ya da arayüzü, hazır "çekim tarifleri", kamera hareketi ve ses tasarımıyla tanıtım videosuna çevirir. | Fikir alınacak hazır bir çekim kütüphanesi. | [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) · Apache-2.0 |
| `motion-design` | Zamanlama, hız eğrileri (easing) ve klasik animasyon ilkeleri. Hareket eden her şey için. | Yalnız hazır ayar değil, gerekçe de veriyor. | [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) · MIT |
| `choreograph` | Birkaç öğe birlikte hareket ederken sırayı ve üst üste binmeyi belirler. | Sahne dağınık animasyon yığınına dönmüyor. | [emilkowalski/skills](https://github.com/emilkowalski/skills) · MIT |
| `animation-vocabulary` | Kabaca tarif edilen efektin doğru adını bulur. | Efektin adını bilince istemek çok kolaylaşıyor. | [emilkowalski/skills](https://github.com/emilkowalski/skills) · MIT |

## Sosyal medya

Aksi yazmadıkça hepsi [social-media-skills/skills](https://github.com/social-media-skills/skills) deposundan (MIT). Depoda yüzden fazla skill var, ben yalnızca aşağıdakileri kurdum. Bazıları bir paylaşım servisinden söz eder; yazı önerilerini kullanmak için ona ihtiyacın yok. İngilizce içerik düşünülerek yazılmışlar, Türkçe metinde sonucu kendin gözden geçir.

| Skill | Ne yapar, ne zaman kullanılır | Neden seçtim |
|---|---|---|
| `hook-writer` | İlk cümleyi ya da ilk üç saniyeyi yazar. | Gerisinin görülüp görülmeyeceğini açılış belirliyor. |
| `caption-writer` | Platforma göre gönderi açıklaması yazar. | Gönderi metninde ilk başvurduğum. |
| `carousel-writer` | Kaydırmalı gönderiyi planlar. | Kaydırmalının kendine özgü bir yapısı var. |
| `story-writer` | Instagram ve Facebook hikâyelerini planlar. | Hikâye, akış gönderisinden farklı bir iş. |
| `reels-script` | Sessiz izlemeyi öne alan Reels senaryosu yazar. | Ana kısa video biçimim. |
| `tiktok-script` | TikTok senaryosu yazar. | Platform farkları için. |
| `youtube-shorts` | Shorts senaryosu ve stratejisi. | Aynı sebeple. |
| `short-form-video-script` | Dikey kısa videonun genel ustalığı: tempo, izleyiciyi tutma, bitiş. | Platform skill'lerinin temeli. |
| `scripting-and-storyboarding` | İki sütunlu senaryo, storyboard ve çekim listesi. | Çekimi önceden planlamak kurguyu kısaltıyor. |
| `storytelling-and-narrative` | Gönderiye gerilim, değişim ve sonuç katar. | Geliştirme haberlerini hikâyeye çevirmek için. |
| `before-after-and-transformation` | Dürüst "öncesi/sonrası" içeriği. | "Bakın nasıl değişti" gönderilerine uyuyor. |
| `viral-reverse-engineering` | Bir gönderi neden tuttu, hangi kısmı tekrar kullanılabilir. | Kendi bitmiş videomu eleştirmek için de işe yarıyor. |
| `hashtag-strategy` | Az ve alakalı hashtag, yanında arama kelimeleri. | Eski "30 hashtag" alışkanlığının yerine. |
| `instagram-growth` | Büyüme nerede tıkanmış, hangi skill yardımcı olur. | Sırada neyi düzelteceğimi seçmek için. |

[Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) deposundan (MIT) üç tanesini aldım:

| Skill | Ne yapar, ne zaman kullanılır | Neden seçtim |
|---|---|---|
| `ig-viral` | Bir alanda, hesabın kendi ortalamasını aşan gönderileri bulur. Fikir ararken. | Ham izlenme yerine "ortalamanın kaç katı" ölçüsü daha anlamlı. |
| `ig-audit` | Paylaştıklarını geriye dönük inceler. Insights verisi birikince. | Neyi bırakmam gerektiğini görmek için. |
| `ig-profile` | Profili 100 üzerinden puanlayıp zayıf yerleri yeniden yazar. | Profil güncellerken kullanmak için. |

**Anthropic'in Marketing eklentisi** ([knowledge-work-plugins/marketing](https://github.com/anthropics/knowledge-work-plugins/tree/main/marketing), Apache-2.0): `brand-review`, `campaign-plan`, `competitive-brief`, `content-creation`, `draft-content`, `email-sequence`, `performance-report`, `seo-audit`. Yukarıdaki yazı skill'lerinin karşılamadığı planlama, inceleme ve raporlama işleri için açık tutuyorum.

## Arayüz ve tasarım

| Skill | Ne yapar, ne zaman kullanılır | Neden seçtim | Kaynak ve lisans |
|---|---|---|---|
| `unslop` | "Yapay zekâ yapmış" gibi duran arayüze kendi karakterini kazandırır; boşluk, renk, yazı, metin ve hareketi sırayla düzeltir. Büyük olduğu için yalnız gerekince çağırıyorum. | Şablondan değil, ürünün kendisinden yola çıkıyor. | [heydamir/unslop](https://github.com/heydamir/unslop), Damir Sokolovsky · CC-BY-4.0 |
| `make-interfaces-feel-better` | Küçük cila ayrıntıları: boşluk, gölge, tıklama alanı, satır kırılımı, etkileşim durumları. | Son kontrol için kısa bir liste. | [affaan-m/ECC](https://github.com/affaan-m/ECC/tree/main/skills/make-interfaces-feel-better) · MIT |
| `animation-performance` | Web animasyonunu akıcı tutar, takılmanın sebebini bulur. | Oyun ve site telefonda rahat çalışmalı. | [emilkowalski/skills](https://github.com/emilkowalski/skills) · MIT |
| `review-animations` | Animasyon kodunu sıkı bir gözle inceler. **Yalnızca `/review-animations` yazınca çalışır.** | Harekete daha sert bir ikinci bakış. | [emilkowalski/skills](https://github.com/emilkowalski/skills) · MIT |

## Genel ve fikir

| Skill | Ne yapar, ne zaman kullanılır | Neden seçtim | Kaynak ve lisans |
|---|---|---|---|
| `grill-me` | Planın ya da tasarımın hakkında seni sıkı sıkı sorguya çeker. **Yalnızca `/grill-me` yazınca çalışır.** | İşe başlamadan açıkları ortaya çıkarıyor. | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) · MIT |
| `grilling` | Aynı sorgu; isteğin gerektirdiğinde yapay zekâ kendisi de başlatabilir. | `grill-me` buna dayanıyor. | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling) · MIT |
| `caveman` | Teknik bilgiyi koruyup çok kısa cevap verir. "stop caveman" deyince normale döner. | Okuma süresinden ve kullanım limitinden tasarruf. | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) · Apache-2.0 |

## Kendi proje skill'lerim

Tek bir projenin içinde duran üç küçük skill de yazdım. Burada yayınlanmıyorlar; kendininkini yazmak istersen diye ne yaptıklarını anlatıyorum.

| Skill | Ne yapar |
|---|---|
| Fragman | Video fikrini senaryo, görüntü, Remotion kompozisyonu, kare kontrolü ve MP4 adımlarından geçirir. |
| Gönderi | Tek bir sosyal medya gönderisi hazırlar: metin, görsel ve hashtag. Paylaşımı ben yaparım. |
| Haftalık plan | O hafta ne paylaşıldığına ve ne değiştiğine bakıp içerik takvimi önerir. |

Bende işe yarayan kalıp: her biri kısa bir adım listesi, var olan araçları kullanıyor ve dışarıya bir şey çıkmadan önce duruyor.

## İnceleyip almadıklarım

Bunlar kalite yargısı değil; kullanım limiti sınırlı, tek kişilik bir düzen için yapılmış tercihler.

| Skill ya da paket | Neden almadım (şimdilik) |
|---|---|
| [superpowers](https://github.com/obra/superpowers) | Her kodlama işine kendi düzeniyle giriyor. Büyük özellikler için iyi ama limiti çok harcıyor. İleride tek bir projeye ekleyebilirim. |
| [claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) | Çizgi film tarzı kısa hikâyeler için. Öyle bir projeye başlarsam yeniden bakacağım. |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills) | Kurallarını çalışırken webden indiriyor. |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Büyük bir paket; `unslop` ve cila skill'iyle çakışıyor. |
| [last30days](https://github.com/mvanhorn/last30days-skill) | Trend araştırmasında işe yarar. Reddit ve Hacker News anahtarsız çalışıyor, diğer kaynaklar kurulum istiyor. Henüz ihtiyacım olmadı. |
| [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | Birçok motoru kapsıyor; bana yalnızca PixiJS lazım, onun da kendi skill'i var. |
| [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | Ajanlar ve otomatik tetikleyicilerden oluşan koca bir stüdyo. Benim ihtiyacıma göre limiti çok yiyor. |
| [claude-mem](https://github.com/thedotmack/claude-mem) | Arka planda ikinci bir ajan çalıştırıyor, bende hafıza zaten var. |
| [ECC'nin tamamı](https://github.com/affaan-m/ECC) | Tek kişiye çok fazla. İçinden iki skill aldım. |
| [`seo-audit`](https://github.com/coreyhaines31/marketingskills) | Marketing eklentisinde zaten var. |
| [`ai-seo`](https://github.com/coreyhaines31/marketingskills) | Benim için henüz erken. |
| [`canvas-design`](https://github.com/anthropics/skills) | Poster tasarımı. Canva kullanıyorum. |
| [`find-skills`](https://github.com/vercel-labs/skills) | Aramayı yapay zekâdan istiyorum. |
| [instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) içinden `ig-reel`, `ig-caption`, `ig-human` | İngilizce odaklılar ve `reels-script`, `hook-writer`, `caption-writer` ile çakışıyorlar. |
