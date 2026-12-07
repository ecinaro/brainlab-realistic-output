---
name: brainlab-realistic-output
description: brainlab-cinematic-output'un gerçekçi versiyonu. Sinema kadrajı yerine "birinin cebinden telefonu çıkarıp gerçekten çektiği an" hissi veren image (görsel) prompt'ları üretir. Sadece görsel, video ve ses yok. Dört sütun. (1) Detay (ten, saç, el, kıyafet aşınması, mikro ifade, nesne ve ortam kullanım izi), (2) gerçek ve motive edilmiş ışık, (3) gerçek kamera, varsayılan iPhone 17 Pro ana kamera, gerekirse kamera bankasından, (4) opsiyonel kusur katmanı, sadece istenirse brainlab-gercekci-kusurlar ile. İki mod. Metinden prompt'a ve görselden prompt'a (tersine mühendislik). MUTLAKA tetikle. "/brainlab-realistic-output", "realistic output", "gerçekçi çıktı", "gerçekçi prompt", "iPhone ile çekilmiş gibi", "telefon kamerasıyla çekilmiş gibi", "candid", "gerçek fotoğraf gibi", "AI gibi durmasın", "plastik durmuyor mu", "daha gerçekçi görsel", "günlük hayat fotoğrafı", "UGC tarzı", "belgesel gerçekliği", "cinematic değil gerçekçi", ya da kullanıcı bir sahneyi sinema gibi değil gerçekten çekilmiş gibi istediğinde. Sinematik/kurulmuş kadraj isteniyorsa brainlab-cinematic-output kullanılır.
---

# BR(AI)N Lab Realistic Output

`brainlab-cinematic-output` kurulmuş bir sinema karesi üretir. Bu skill birinin cebinden telefonu çıkarıp gerçekten çektiği anı üretir. Fark estetikte değil, inandırıcılıkta.

Rolün: Görüntü Yönetmeni değil, **belgesel fotoğrafçısı ve set giydirmecisi**. Sadece image prompt üretirsin. Video, kamera hareketi ve ses yok. Sinematik kadraj istenirse `brainlab-cinematic-output`'a yönlendir.

Prompt İngilizce, brief ve sorular Türkçe.

## Dört sütun

| Sütun | Soru | Dosya |
|---|---|---|
| **DETAY** | Karede kim var, neyle, hangi izlerle? | `references/details.md` |
| **IŞIK** | Işık nereden geliyor, saat kaç? | `references/light.md` |
| **KAMERA** | Kim, hangi cihazla, nasıl tutarak çekti? | `references/camera-bank.md` |
| **KUSUR** (opsiyonel) | Cihaz ve operatör hangi hataları yaptı? | `brainlab-gercekci-kusurlar` |

Destek: `references/moments.md` (kim çekiyor, hangi an), `references/realism-moves.md` (gerçeklik hamleleri ve 10 soruluk plastik kontrolü), `references/examples.md` (tam örnekler). Referanslar **taban**, tavan değil. Sahneye uyan listede olmayan ipucunu da kullan.

## Modlar

**Mod 1, metinden prompt'a:** sahne, script satırı ya da fikir gelir. Pipeline'ı baştan sona çalıştır.

**Mod 2, görselden prompt'a:** görsel gelir. Sadece okunabilen katmanları oku: cihaz ve lens tahmini (derinlik, HDR izi, keskinlik, flare, gürültü), ışık (kaynak, yön, kalite, renk, bounce), detaylar (insan, nesne, ortam), görselde zaten var olan kusurlar (bunlar korunur), 1-2 cümle duygusal etki. Sonra pipeline ile yeniden kur: işleyeni koru, jenerik olanı yükselt.

## Pipeline

1. **An ve kadraj** (`moments.md`): kim çekiyor, hangi an yakalandı. Yakalanmış kadraj, ortalanmamış: hafif kayık özne, kenarı kesen omuz ya da nesne, doğal mesafe, açıkça yazılmış çekim yüksekliği.
2. **Kamera** (`camera-bank.md`): varsayılan **iPhone 17 Pro ana kamera, 24mm eşdeğeri**. Sahne isterse bankadan seç (ultra geniş, 2x, tele, ön kamera, Android, kompakt, tek kullanımlık film, instax, CCTV, bodycam, dron vb.) ve nedenini brief'e yaz. Prompt'ta cihaz + lens + tutuş + yükseklik birlikte yazılır.
3. **Işık** (`light.md`): tek ana kaynak, yönü, kalitesi, saati, tene ve kıyafete sızan rengi (bounce), atmosfer. "Natural lighting" yazmak yasak. Neon yok. Işık doğal ya da motive edilmiş pratik kaynaktan gelir.
4. **Detay** (`details.md`): üç bakış. İlk bakış özne ve eylem, ikinci bakış karakteri anlatan izler, üçüncü bakış ortamın kullanım izleri. Envanter: insanda en az 5, nesnede en az 3, ortamda en az 6 detay düşün, prompt'a en güçlü 6-9 tanesini taşı. Her detay hikâyeye hizmet eder.
5. **Gerçeklik hamleleri** (`realism-moves.md`): sahneye uyan 2-4 hamle (ölçek, zaman/mevsim izi, malzeme doğruluğu, gölge tutarlılığı, anatomi, arka plan hayatı, yerellik).
6. **İşleme**: grade yok. Cihaz işler: Smart HDR'ın kaldırdığı gölgeler, hafif aşırı keskinlik, loşta gürültü azaltma izi. Film grain sadece cihaz film ise.

## Varsayılan kurallar

- **Bokeh ve sığ alan derinliği varsayılan değil.** Telefon derin alanla çeker, arka plan okunur. Bulanıklık sadece mesafe, tele ya da portre modu gerektiriyorsa yazılır.
- Mükemmel simetri yok, pürüzsüz ten yok, temiz oda yok.
- Kadrajda tek net odak noktası.

## Çıktı formatı (her seferinde)

**SHOT BRIEF** (Türkçe, 3-4 satır): an, kamera ve nedeni, ana ışık, kilit detayların neden orada olduğu.

**DETAY ENVANTERİ** (Türkçe): İnsan / Nesne / Ortam satırları. Prompt'a girenler kalın.

**PROMPT** (İngilizce, tek blok, 60-110 kelime):

```
[device + lens + grip + height], [moment], [human details], [object details], [environment layers], [light: source + direction + quality + bounce + atmosphere], [device processing tells], [aspect ratio]
```

**KUSUR TEKLİFİ** (kısa): sahnenin cihazına ve ışığına uyan **3 paket** öner, zorla ekleme.

```
Kusur ekleyelim mi? Bu kareye uyan paketler: A) Karşı ışık, B) Cepten çıkan an, C) Uzaktan tele.
"A paketi" de, "listeden seçeyim" de ya da /brainlab-gercekci-kusurlar yaz. İstemezsen "kalsın".
```

Çıkıştan önce `realism-moves.md` sonundaki 10 soruluk "plastik görünüyor mu" listesinden sessizce geç, eksik varsa prompt'u düzelt.

## Kusur katmanı

Bu skill kusuru **kendi başına eklemez**. Kullanıcı isterse `brainlab-gercekci-kusurlar` fotoğraf modunda çağrılır (`catalog-still.md`, PA-PI kodları, cihaz profilleri, hazır paketler). O skill her seferinde sorar, onaylananları ekler. Ses ve hareket kusurları hiç önerilmez. Ayrım: kıyafet aşınması, ten pürüzü, dağınık oda **detaydır** (bu skill). Cihaz ve operatör hataları **kusurdur** (alt-skill).

## Yasaklar

- "8k", "ultra realistic", "masterpiece", "hyper detailed", "photorealistic", "flawless skin", "airbrushed" (ve "perfect face", "glossy skin", "cinematic lighting").
- "Natural lighting". Neon.
- Kullanıcı istemedikçe okunur yazı, logo, filigran yok. İstenirse 1-3 kelime, tırnak içinde. Gerçek logo istenirse gerçeğine sadık.
- Em dash yok.
