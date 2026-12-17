# İstanbul Rehberi

Fotoğraftan İstanbul simgelerini tanıyan, tamamen tarayıcıda çalışan küçük bir rehber. Sunucu yok, API anahtarı yok, fotoğraf cihazdan çıkmaz.

- **Model:** YOLO26n-cls, EVREN platformunda 592 görselle eğitildi, ONNX olarak `onnxruntime-web` ile çalışır
- **Sınıflar:** Ayasofya, Sultanahmet Camii, Galata Kulesi, Kız Kulesi, Boğaz köprüleri, vapur, diğer
- **Doğrulama top-1 doğruluğu (eğitim sırasında):** %85,6

## Bilinen sınırlar
Deneyseldir. Tanımadığı yapıları listedekilere benzetebilir (örneğin Çamlıca Kulesi'ne "Boğaz köprüsü" diyebiliyor). Ayasofya ve Sultanahmet karışabilir.

## Yerelde çalıştırma
`python -m http.server` ve ardından http://localhost:8000

## Lisans ve atıf
AGPL-3.0 (model Ultralytics YOLO ile eğitilmiştir). Eğitim görselleri Wikimedia Commons'tandır; yazar ve lisanslar: https://gist.github.com/yusufpoyraz0/cdc7a637b02c7864594abf76f419a37c
