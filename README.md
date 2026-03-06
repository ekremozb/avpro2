# 🎣 Marmara Av Radarı PRO v7.0

Marmara Denizi için gerçek zamanlı **çok-kaynaklı av radar** uygulaması.  
Tahmin, geçmiş veri (ERA5) ve kıyı şeridi analizi destekler.

## 🌐 Canlı Demo
[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://share.streamlit.io)

---

## 🚀 GitHub → Streamlit Cloud Deploy (5 Adım)

### 1. GitHub Repo Oluştur
```bash
git init
git add app.py requirements.txt README.md .gitignore
git commit -m "Marmara Av Radari PRO v7.0"
git remote add origin https://github.com/KULLANICI_ADIN/av-radari-pro.git
git push -u origin main
```
> .gitignore secrets.toml dosyasini zaten disliyor — repo'ya ekleme!

### 2. Streamlit Cloud
1. share.streamlit.io → GitHub ile giris
2. New app → av-radari-pro → main → app.py → Deploy
3. Advanced settings → Secrets:

```toml
STORMGLASS_KEY = "senin-anahtarin"
GFW_TOKEN = ""
```

---

## 📡 Veri Kaynakları

| Platform | Veri | API Key | Maliyet |
|----------|------|---------|---------|
| Open-Meteo Forecast | Rüzgar, basinc (ICON-D2/ECMWF/GFS) | Yok | Ücretsiz |
| Open-Meteo Marine | Dalga, swell, periyot | Yok | Ücretsiz |
| Open-Meteo Archive | Gecmis ERA5 reanalysis | Yok | Ücretsiz |
| MET Norway (met.no) | SST, akinit, dalga | Yok | Ücretsiz |
| NASA ERDDAP VIIRS | Klorofil-a 4km | Yok | Ücretsiz |
| Overpass API (OSM) | Kiyi izohibsleri | Yok | Ücretsiz |
| OpenSeaMap WMS | Deniz isaretleri | Yok | Ücretsiz |
| Stormglass.io | Su sicakligi, tuzluluk | Gerekli | 10/gun free |
| Global Fishing Watch | Balıkçı aktivitesi | Gerekli | Ucretsiz kayit |

---

## ✨ v7.0 Yeni Özellikler

- Gün ◀▶ buton navigasyonu + hizli -3/-2/-1/0/+1/+2/+3 secim
- 3 saatlik adimlarla saat navigasyonu + 00/03/06...21 hizli secim
- Gecmis Veri Modu: ERA5 Reanalysis (archive-api.open-meteo.com)
- Kiyi Seridi sekmesi: ~60 OSM noktasinda hava/dalga verisi, tiklanabilir
- Trend grafikleri duzeltildi: Ruzgar/Basinc/Dalga + skor takvimi

---

## 📁 Repo Yapısı

```
av-radari-pro/
├── app.py                 ← Ana uygulama (v7.0, 2000+ satir)
├── requirements.txt       ← Python bagimliliklar
├── README.md              ← Bu dosya
├── .gitignore             ← secrets.toml haric tutar
└── secrets_template.toml  ← Sablon (icerigi Cloud Secrets'a yapistir)
```

---

## 🐍 Yerel Geliştirme

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
mkdir -p .streamlit
cp secrets_template.toml .streamlit/secrets.toml
# secrets.toml icine API anahtarini yaz
streamlit run app.py
```

---

## 📓 Colab Notebookları

- `Marmara_Av_Radari_PRO.ipynb` — tam uygulama, Colab'dan calistir
- `Marmara_Veri_Analizi.ipynb` — veri analizi & gorsellestirme
