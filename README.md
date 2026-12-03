<div align="center">

**Türkçe** · [English](README.en.md)

# ❄️ Yapay Zekâ Destekli Soğutma Arıza Tahmini

**Soğuk odalar, derin dondurucu odaları ve market teşhir dolapları için arızayı önceden haber vermeyi deneyen bir kestirimci bakım prototipi.**

[![CI](https://github.com/mirzayildiran/sogutma-ariza-tahmini/actions/workflows/ci.yml/badge.svg)](https://github.com/mirzayildiran/sogutma-ariza-tahmini/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Panel-FF4B4B?logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Grafik-3F4F75?logo=plotly&logoColor=white)
![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-green)
![Durum](https://img.shields.io/badge/Durum-Demo%20Prototip-orange)

<img src="docs/images/filo.png" alt="Filo genel bakış paneli" width="900">

</div>

---

## 🎯 Problem

Bir soğuk oda arızalandığında sonuç bozulan mal, acil servis faturası ve kaybedilen müşteridir.
Oysa arızaların çoğu **birden olmaz**: soğutucu akışkan kaçağı, kirlenen kondenser ya da aşınan kompresör,
günler öncesinden basınç, sıcaklık, akım ve titreşim verisinde küçük izler bırakır.
Bu izler gözle fark edilemeyecek kadar küçüktür, ama makine öğrenmesi bunları yakalayabilir.

**Bu proje, soğutma sensör verisinden erken uyarı üretmeyi amaçlayan, çalışan bir demo prototiptir.**
Saha verisiyle doğrulanmadı; model ve sensör kalitesi sonuçları sentetik simülasyonla sınırlıdır.

## ✨ Özellikler

- 🔍 **5 arıza türünü ayırt eder**: soğutucu akışkan kaçağı, kondenser kirlenmesi, evaporatör buzlanması, kompresör aşınması, kondenser fanı arızası
- 🧊 **3 ekipman türü**: soğuk oda (≈0–5 °C), derin dondurucu oda (≈−20 °C) ve market teşhir dolabı; hepsini tek model kapsar
- ⏱️ **Arızaya kalan süreyi tahmin eder** (ör. *"~6 gün 9 saat"*)
- 💚 **0–100 sağlık puanı**: 🟢 Normal · 🟠 İzle · 🔴 Kritik
- 🧠 **Açıklanabilir tahminler**: modelin hangi sinyale odaklandığını ve o sinyalin normalden ne kadar saptığını gösterir
- 🛠️ **Bakım önerileri**: her arıza için belirtiler ve önerilen işlemler
- ▶️ **Canlı oynatma**: 30 günlük bir senaryoyu hızlandırılmış izle
- 📥 **Kendi verini analiz et**: panelde bir sensör CSV'si yükle (ya da örnek veriyi kullan); ünite başına sağlık, olası arıza ve arızaya kalan süreyi gör, saatlik raporu indir
- 💰 **Maliyet ve fayda (ROI) hesaplayıcı**: kendi rakamlarınla yıllık önlenen maliyet, net fayda, geri ödeme süresi ve duyarlılık analizi
- 🔔 **Bildirim ayarları**: panelde uyarı kurallarını (süreklilik, bekleme süresi, sessiz saatler) ve kanalları (e-posta, Telegram, webhook) ayarla, JSON olarak dışa aktar ve demo filo için mesajları **deneme modunda** önizle (panel hiçbir şey göndermez, şifre ya da jeton istemez)
- 🧪 **Sensör kalitesi uyarıları**: takılı kalan, kopan, eksik, gürültülü ya da fiziksel olarak tutarsız sensör okumalarını ekipman arızası tahminlerinden ayrı işaretler ve modelin girdisindeki şüpheli öznitelikleri etkisizleştirir. Eşikler sezgiseldir ve sahada doğrulanmadı.
- 🧪 **Fizik tabanlı simülatör**: gerçek veri olmadan model geliştirip test etmek için

Sensör kalitesi kuralları sentetik profiller ve basitleştirilmiş fiziksel ilişkiler için geliştirildi. Gerçek sensör verisindeki yanlış alarm
ve kaçırma oranları ölçülmedi; saha eşiği olarak kullanılmadan önce pilot veriyle ayarlanmaları gerekir. Ayrıntılar: [Veri biçimi](docs/data-format.md#51-sensor-health-data-quality-checks) (İngilizce).

## 📸 Ekran görüntüleri

<table>
<tr>
<td width="50%"><b>Ünite ayrıntısı</b>: kompresör aşınmasında titreşim ve akım yavaşça yükselir; model 15 gün önceden uyarır<br><img src="docs/images/unite_detay.png" alt="Ünite ayrıntısı"></td>
<td width="50%"><b>Uyarılar</b>: servis ekibi için bildirimler<br><img src="docs/images/uyarilar.png" alt="Uyarılar"><br><br><b>Model başarımı</b>: modelin hiç görmediği sanal ünitelerde test edildi (sentetik veri)<br><img src="docs/images/performans.png" alt="Model başarımı"></td>
</tr>
<tr>
<td width="50%"><b>Kendi verini analiz et</b>: CSV yükle; veri kontrol raporunu, ünite durumunu ve sensör grafiklerini gör (örnek CSV ile)<br><img src="docs/images/veri_analizi.png" alt="Kendi verini analiz et sayfası"></td>
<td width="50%"><b>Maliyet ve fayda</b>: kendi rakamlarını gir; görünen başlangıç değerleri yalnız yer tutucudur<br><img src="docs/images/maliyet.png" alt="Maliyet ve fayda hesaplayıcı"></td>
</tr>
<tr>
<td colspan="2"><b>Bildirim ayarları</b>: kuralları ve kanalları (e-posta / Telegram / webhook) ayarla, JSON olarak dışa aktar ve demo filo için hangi mesajların gönderileceğini deneme modunda önizle (hiçbir şey gönderilmez)<br><img src="docs/images/bildirim.png" alt="Bildirim ayarları sayfası" width="50%"></td>
</tr>
</table>

## 🚀 Hızlı başlangıç

```bash
git clone https://github.com/mirzayildiran/sogutma-ariza-tahmini.git
cd sogutma-ariza-tahmini
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

İlk açılışta sentetik veri üretilir ve model eğitilir (yaklaşık 30 saniye). Ardından panel
`http://localhost:8501` adresinde açılır. Modeli elle yeniden eğitmek için: `python train.py`

> 💡 Paylaşılabilir bağlantı: `http://localhost:8501/?t=470` paneli 20. günden başlatır.

## 📥 Kendi verinle tahmin

Panelin **📥 Kendi Verini Analiz Et** sayfasında bir CSV yükleyebilirsin (ya da *Örnek veriyi kullan*'a bas).
Panel olmadan komut satırından da analiz yapabilirsin:

```bash
python predict.py examples/ornek_veri.csv -o rapor.csv
python predict.py dondurucu.csv --tip dondurucu   # ekipman türü: dondurucu / market_dolabi; varsayılan soguk_oda
```

Türkçe Excel çıktıları (`;` ayırıcı, ondalık virgül, Türkçe sütun adları) desteklenir; isteğe bağlı sensörler eksik olduğunda
program çalışmaya devam eder. Sütunlar, birimler ve sınırlamalar için: [Veri biçimi](docs/data-format.md) (İngilizce).

Saatlik bir cron işiyle birlikte **bildirim** de gönderebilir (e-posta, Telegram, webhook).
Varsayılan deneme modudur; `--gonder` verilmedikçe mesaj gönderilmez:

```bash
python predict.py veri.csv --bildirim bildirim_ayarlari.json           # deneme
python predict.py veri.csv --bildirim bildirim_ayarlari.json --gonder  # gerçekten gönder
```

Ayrıntılar: [Bildirimler](docs/notifications.md) (İngilizce).

## 🔌 API ve Docker

Aynı analiz hattı bir **REST API** (FastAPI) olarak da sunulur: bir IoT ağ geçidi CSV ya da JSON ölçümleri gönderip
her ünite için sağlık puanını, olası arızayı ve arızaya kalan süreyi alabilir.

```bash
pip install -r requirements-api.txt && python train.py
uvicorn api:app --port 8000                                  # belgeler: http://localhost:8000/docs
curl -F dosya=@examples/ornek_veri.csv http://localhost:8000/tahmin/csv

docker compose up --build        # panel: http://localhost:8501, API: http://localhost:8000
```

Uç noktalar, kimlik doğrulama (`SOGUTMA_API_ANAHTARI`), hata kodları ve bir ağ geçidi örneği: [REST API ve Docker](docs/api.md) (İngilizce).
Model Docker imajı derlenirken eğitilir; imaj kendi başına çalışır.

## 🏗️ Mimari

```mermaid
flowchart LR
    subgraph Field["🏭 Saha"]
        S[Sensörler<br/>basınç · sıcaklık<br/>akım · titreşim]
        K[Kontrol cihazı<br/>Carel / Dixell / Danfoss]
    end
    subgraph Data["📦 Veri"]
        G[IoT ağ geçidi<br/>MQTT / Modbus]
        DB[(Zaman serisi<br/>veritabanı)]
    end
    Q[Ham veri kalite kontrolü<br/>sensör şüphesi / temizleme]
    subgraph AI["🧠 Yapay zekâ"]
        F[Öznitelik çıkarma<br/>12 saatlik pencere]
        A[Anomali tespiti<br/>Isolation Forest]
        C[Arıza sınıflandırma<br/>Gradient Boosting]
        R[Arızaya kalan süre<br/>Gradient Boosting]
        H[Sağlık puanı]
    end
    P[📊 Panel]
    N[🔔 CLI e-posta / Telegram / webhook]

    S --> G
    K --> G
    G --> DB --> Q --> F
    F --> A & C & R
    A & C --> H
    H & R --> P
    H --> N

    SIM[🧪 Simülatör<br/>bu demoda] -.-> DB
```

> Saha ağ geçidi ve veritabanı henüz yok; bu demoda ham veri fizik tabanlı **simülatörden** gelir.
> Bildirim sayfası yalnız ayarları dışa aktarır ve önizleme gösterir; gerçek kanallar CLI'dan gönderilir ve açıkça etkinleştirilmeleri gerekir.

## ⚙️ Nasıl çalışır

### 1. Simülatör
Her ünite 5 dakikalık adımlarla simüle edilir. Simülasyonda termostatla çalışan kompresör,
periyodik defrost, kapı açılması ve müşteri erişimi, günlük dış hava sıcaklığı döngüsü ve R404A doyma basınçları hesaba katılır.
Üç ekipman türü var: **soğuk oda** (6 saatte bir 20 dakika defrost), **derin dondurucu oda** (yaklaşık −20 °C; buharlaşma
≈ −30 °C, yani ≈ 2 bar emme basıncı, sıkıştırma oranı ≈ 7, 8 saatte bir 30 dakika elektrikli defrost) ve
**teşhir dolabı** (mağaza saatlerinde yüksek ve değişken yük, gece perdesiyle düşük gece yükü, dar termostat bandı).
Arızalar zamanla ilerleyen ve hızlanan bir **şiddet** değeri (0 → 1) olarak eklenir. Şiddet 1'e ulaşınca oda
sıcaklığını artık tutamaz; bu an **arıza zamanıdır**.

### 2. Öznitelikler
Ham veriden saatlik türetilen 15 sinyal ve 2 ekipman türü bayrağı:

| Sinyal | Neyi gösterir |
|---|---|
| Kızgınlık (superheat), aşırı soğutma (subcooling) | Soğutucu akışkan şarjı, genleşme valfi |
| Yoğuşma − ortam farkı | Kondenser ve fan verimi |
| Oda − evaporatör farkı | Evaporatör buzlanması, hava akışı |
| Kompresör akımı, titreşim, basma hattı sıcaklığı | Kompresörün mekanik durumu |
| Fan motoru akımı | Rulman aşınması |
| Çalışma oranı, kalkış sayısı | Sistemin genel yükü |
| Defrost tepe sıcaklığı | Defrost ısıtıcısının durumu |
| Ekipman türü bayrakları | Soğuk oda / dondurucu / teşhir dolabı |

### 3. Modeller

| Model | Görev | Neden? |
|---|---|---|
| **Isolation Forest** | Anomali tespiti | Yalnız sağlıklı veriyle eğitilir; etiket gerekmediği için sahada ilk günden çalışır |
| **Gradient Boosting (sınıflandırma)** | Arıza türü | Tablo verisinde güçlü ve hızlı |
| **Gradient Boosting (regresyon)** | Arızaya kalan süre | Bakım planlaması için |

Sağlık puanı, sınıflandırıcının "normal" olasılığı ile anomali puanının ağırlıklı birleşimidir.
Ekipman türlerini karşılaştırabilmek için modeller ham değerler yerine **ünitenin kendi türünün sağlıklı ortalamasından sapmayı** görür
(dondurucunun normal emme basıncı ≈ 2 bar'dır; soğutucu akışkan kaçağı her türde "normalden düşük basınç, yüksek kızgınlık" demektir).

## 📊 Sonuçlar

Model 120 sanal ünitede (60 soğuk oda, 30 dondurucu, 30 teşhir dolabı) eğitildi ve **hiç görmediği 60 ünitede** (30 / 15 / 15) test edildi:

| Ölçüt | Değer |
|---|---|
| Saatlik sınıflandırma doğruluğu | %99,4 |
| Makro F1 | 0,989 |
| Gerçekleşmeden yakalanan arızalar | %100 (32 / 32) |
| Ortanca erken uyarı süresi | **6,6 gün** |
| Yanlış alarm veren sağlıklı ünite | 0 / 60 |
| Çok sınıflı Brier / log-loss | 0,0100 / 0,0223 (ünite kümeli bootstrap %95 GA: Brier 0,0065–0,0138; log-loss 0,0132–0,0332; kalibrasyon uygulanmadı) |
| Koşullu kalan süre mutlak hatası (MAE / p90) | 28,6 / 65,5 saat (MAE ünite kümeli bootstrap %95 GA: 23,5–33,7 saat; 6.295 saat, 42 ünite) |
| Arıza türü doğru tahmin edildiğinde kalan süre mutlak hatası (MAE / p90) | 28,1 / 64,5 saat (6.216 saat, 42 ünite) |

İlk kalan süre ölçütü alarmın doğru arıza türünü bulmasını şart koşmaz; ikincisi doğru tür eşleşmesi ister. İki ölçüt de
yalnız gerçek arızaya kalan sürenin pozitif olduğu test saatlerini kapsar.
Ham sınıf olasılıklarının 10 aralıklı, bire-karşı-diğerleri güvenilirlik özeti 0,0013 makro ECE verdi; sınıf dengesizliği ve
yüksek olasılık aralıklarının seyrekliği yüzünden bu sayı kalibrasyon kanıtı değildir. Güven aralıkları ünite kümeleri üzerinden hesaplandı;
saatler bağımsız örnek sayılmadı. Kalibratör ve tek bir kalan süre tahmini için tahmin aralığı yok.
Bütün sayılar aynı dağılımdan üretilmiş sentetik bir test filosundan gelir; saha başarımı olarak okunmamalıdır.

Sabit ortam sıcaklığı kayması stres testi (aynı test filosu, sentetik): −8 °C'de doğruluk %99,32 ve 1/60 yanlış alarm;
+8 °C'de doğruluk %99,35 ve 3/60 yanlış alarm. Bu sabit kaydırma deneyi gerçek mevsimsel dayanıklılığın kanıtı değildir.

Ekipman türüne göre (test filosunda tür başına 15–30 ünite olduğu için yalnız fikir verir):

| Tür | Ünite | Saatlik doğruluk | Yakalanan | Ortanca erken uyarı | Yanlış alarm |
|---|---|---|---|---|---|
| Soğuk oda | 30 | %99,6 | 16 / 16 | 5,2 gün | 0 |
| Derin dondurucu oda | 15 | %99,3 | 8 / 8 | 7,3 gün | 0 |
| Teşhir dolabı | 15 | %99,1 | 8 / 8 | 7,7 gün | 0 |

**Demo senaryoları** (12 ünite; "Gün N" panelin numaralandırmasıdır):

| Ünite | Arıza | İlk uyarı | Arıza | Erken uyarı |
|---|---|---|---|---|
| A1 · Et | Soğutucu akışkan kaçağı | Gün 15 | Gün 22 | ~7 gün |
| B1 · Meyve-Sebze | Kondenser kirlenmesi | Gün 12 | Gün 23 | ~11 gün |
| C1 · Şarküteri | Evaporatör buzlanması | Gün 18 | Gün 24 | ~5 gün |
| C2 · Balık | Kompresör aşınması | Gün 11 | Gün 26 | ~14 gün |
| D1 · Ana Depo | Kondenser fanı | Gün 20 | Gün 25 | ~4 gün |
| E2 · Dondurucu (Dondurma) | Kompresör aşınması | Gün 11 | Gün 24 | ~13 gün |
| F2 · Teşhir Dolabı (Hazır Yemek) | Soğutucu akışkan kaçağı | Gün 14 | Gün 22 | ~8 gün |
| A2, B2, D2, E1, F1 | Sağlıklı | — | — | yanlış alarm yok ✅ |

> [!IMPORTANT]
> Bu değerler **sentetik veride** ölçüldü. Sahada sensör gürültüsü, arızalı sensörler, aynı anda birden çok arıza
> ve simülatörün modellemediği durumlar yüzünden başarım daha düşük olur. Gerçek değerler ancak bir pilot uygulamada ölçülebilir.

## 📚 Belgeler (İngilizce)

| Belge | İçerik |
|---|---|
| [Model kartı](docs/model-card.md) | Modelin amacı, verisi, ölçütleri, sınırlamaları ve pilotta doğrulanması gerekenler |
| [Proje önerisi taslağı](docs/project-proposal.md) | Ar-Ge destek başvurusu taslağı: hedefler, iş paketleri, riskler, ticarileştirme |
| [Veri biçimi](docs/data-format.md) | Kendi CSV'ni hazırlamak: sütunlar, birimler, eksik sensörler |
| [Bildirimler](docs/notifications.md) | Uyarı kuralları, kanallar (e-posta / Telegram / webhook), ortam değişkenleri |
| [Saha mimarisi](docs/field-architecture.md) | Gerçek sahaya geçiş: sensörler, IoT ağ geçidi, MQTT, veritabanı, güvenlik |

## 🧪 Testler

```bash
pip install -r requirements-dev.txt
pytest          # simülatör, öznitelik, model ve panel testleri (~10 sn, küçük bir filoda eğitir)
ruff check .    # lint
```

## 📁 Proje yapısı

```
├── app.py                  # Streamlit paneli (giriş noktası, sayfa gezinmesi)
├── sayfalar/               # Panel sayfaları
│   ├── filo.py             # Filo İzleme (demo filo)
│   ├── analiz.py           # Kendi Verini Analiz Et (CSV yükleme)
│   ├── maliyet.py          # Maliyet ve Fayda (ROI) hesaplayıcı
│   └── bildirim.py         # Bildirim Ayarları (kurallar, kanallar, deneme önizlemesi)
├── train.py                # Veri üretimi, eğitim, değerlendirme
├── predict.py              # Kendi CSV'n üzerinde toplu tahmin
├── api.py                  # REST API giriş noktası (uvicorn api:app); kod: sogutma/api.py
├── Dockerfile              # Tek imaj: API + panel
├── docker-compose.yml      # api (8000) ve panel (8501) servisleri
├── sogutma/
│   ├── simulator.py        # Fizik tabanlı simülatör: soğuk oda, dondurucu, teşhir dolabı
│   ├── features.py         # Öznitelik çıkarma
│   ├── model.py            # Anomali + sınıflandırma + arızaya kalan süre
│   ├── ingest.py           # CSV okuma, doğrulama, 5 dakikalık hizalama
│   ├── bildirim.py         # Uyarı kuralları ve bildirim kanalları
│   ├── analiz.py           # CSV/JSON → tahmin hattı (predict.py, panel ve API ortak kullanır)
│   ├── veri_kalitesi.py    # Sensör kalitesi tespiti, raporlama ve şüpheli öznitelikleri etkisizleştirme
│   ├── api.py              # FastAPI uygulaması (tahmin servisi)
│   ├── roi.py              # Maliyet / fayda hesabı (saf fonksiyonlar)
│   ├── ui.py               # Panelin ortak yardımcıları (yükleme, biçimlendirme, grafikler)
│   └── faults.py           # Arıza türleri, belirtiler, bakım önerileri
├── examples/               # Örnek CSV ve üretici betik
├── tests/                  # pytest testleri
└── docs/                   # Belgeler ve ekran görüntüleri
```

## 🗺️ Yol haritası

- [x] Fizik tabanlı simülatör ve 5 arıza senaryosu
- [x] Anomali tespiti, arıza sınıflandırma, arızaya kalan süre tahmini
- [x] İzleme paneli, uyarılar, açıklanabilir tahminler
- [x] Panel: CSV yükleyip kendi verini analiz etme sayfası
- [x] Panel: maliyet ve fayda (ROI) hesaplayıcı
- [x] Derin dondurucu (−18 °C) ve teşhir dolabı türleri
- [x] Sensör arızası simülasyonu ve sezgisel veri kalitesi uyarıları (sentetik test; saha eşiği değil)
- [x] REST API ve Docker Compose ile yerel prototip kurulumu
- [x] CLI e-posta / Telegram / webhook bildirimleri; panelde ayar dışa aktarma ve deneme önizlemesi
- [ ] Chiller türü
- [x] MQTT v1 telemetri mesajı doğrulama / standart alan dönüştürücü prototipi (broker bağlantısı yok)
- [x] Yerel SQLite telemetri ara deposu; tekrar oynatmada aynı sonuç ve saha/ünite kapsamı (üretim veritabanı değil)
- [ ] MQTT üzerinden canlı veri alma; yeniden bağlanma/tamponlama ve pilot sensör / IoT ağ geçidi (MQTT, Modbus)
- [ ] Modeli gerçek veri ve servis kayıtlarıyla ince ayarlama
- [x] Sentetik doğrulama: koşullu kalan süre hatası, güvenilirlik aralıkları ve ünite bootstrap aralıkları, kalibre edilmemiş Brier/log-loss, ±8 °C sabit ortam kayması
- [ ] Ayrı kalibrasyon üniteleriyle olasılık kalibrasyonu ve kalan süre tahmin aralıkları; aynı anda birden çok ekipman arızası ve gerçek mevsimsel profiller
- [ ] Bulut kurulumu ve çok kiracılı destek

Ayrıntılı yol haritası: [ROADMAP.md](ROADMAP.md).

## 📄 Lisans

[MIT](LICENSE) © 2026 Ahmet Mirza Yıldıran
