# İlaç Hatırlatıcı

**İlaç saatini bildirimle hatırlatan ve kalan adedi izleyen Android uygulaması. Kendi ihtiyacım için yazıyorum.**

![Flutter](https://img.shields.io/badge/Flutter-Android-02569B?logo=flutter&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-%C5%9Fifreli-003B57?logo=sqlite&logoColor=white)
![Test](https://img.shields.io/badge/otomatik_test-49-2ea44f)

https://github.com/user-attachments/assets/673cd1b6-1e62-48a5-8df0-a2150af4e344

Tanıtım filmi: 48 sn, sesli · [filmi indir](assets/tanitim.mp4?raw=true) · [altyazı](assets/tanitim-altyazi.srt)

**Durum:** Geliştirme sürüyor, henüz bir mağazada yayımlanmadı.

## Sorun

Düzenli ilaç içmeyi unutuyordum, elimde kaç adet kaldığını da izlemek istiyordum. Kullandığım ücretsiz uygulama ücretli olunca kendi uygulamamı yazmaya başladım.

## Çözüm

- İlacın saati gelince bildirim çıkıyor.
- Uygulamayı açmadan, bildirimdeki **Aldım** düğmesine basılıyor.
- Kalan adet kendiliğinden düşüyor, azalınca listede uyarı görünüyor.
- Uygulamanın internet izni yok, ilaç kayıtları telefonda şifreli duruyor.

## İşin zor kısmı: kapalıyken gelen "Aldım"

Bildirimler, uygulama günlerce açılmasa da gelmeyi sürdürüyor. Bu durumda o günün doz kaydı henüz oluşmamış olabiliyor. Yalnızca güncelleme yapılsaydı "Aldım" cevabı sessizce kaybolurdu. Bu yüzden güncellenecek satır yoksa kayıt ekleniyor:

```dart
_db.execute(
  '''UPDATE dose_logs
     SET status = ?, responded_at = ?
   WHERE medication_id = ? AND scheduled_at = ?''',
  [status.index, nowSeconds, p.medicationId, scheduledSeconds],
);

if (_db.updatedRows == 0) {
  _db.execute(
    '''INSERT INTO dose_logs
         (medication_id, schedule_id, scheduled_at, status, responded_at)
       VALUES (?, ?, ?, ?, ?)''',
    [p.medicationId, p.scheduleId, scheduledSeconds, status.index, nowSeconds],
  );
}
```

## Teknolojiler

| Alan | Kullanılanlar |
|---|---|
| Uygulama | Flutter, Dart |
| Veri | Drift, şifreli SQLite; anahtar telefonun güvenli deposunda |
| Bildirim | flutter_local_notifications |
| Test | 49 otomatik test |

Yaklaşık 7.000 satır Dart kodu.

## Ekranlar

![İlaç listesi, yeni ilaç ekleme ve doz saati ayarlama ekranları](assets/ekranlar.png)

Ekranlardaki ilaçlar örnek kayıt.

## Kaynak kodu

Kod şimdilik kapalı. Teknik görüşmede üzerinden birlikte geçebiliriz.

[LinkedIn](https://linkedin.com/in/furkan-karapinar) · [furkankarapinar.2003@gmail.com](mailto:furkankarapinar.2003@gmail.com) · [Diğer projelerim](https://github.com/furkan-karapinar)

<details>
<summary>English summary</summary>

An Android app, written for my own use, that reminds me to take my medication and tracks how many are left. A dose can be marked as taken straight from the notification without opening the app, and the remaining count goes down automatically. The app has no internet permission and keeps its records in an encrypted local database. Flutter, Drift, 49 automated tests. Development is ongoing and the source code is private for now.
</details>

<sub>Filmin seslendirmesi yapay sesle (XTTS-v2) üretildi. [Ses modelinin lisansı](https://huggingface.co/coqui/XTTS-v2/blob/main/LICENSE.txt)</sub>
