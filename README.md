# Konsol Tabanlı Metin Editörü (ConsoleNotepad)

Bu proje, C dili ile sıfırdan geliştirilmiş, Windows konsolunda çalışan modüler bir metin editörüdür. Kullanıcı, terminal üzerinden metin dosyalarını açabilir, düzenleyebilir, kaydedebilir ve bir dosya gezgini aracılığıyla dosyalar arasında gezinebilir.

Editör; metin tamponu yönetimi, imleç hareketi, ekran çizimi, dosya işlemleri ve geri alma (undo) gibi sorumlulukları ayrı modüllere bölerek temiz ve genişletilebilir bir mimari ile tasarlanmıştır.

---

## Projenin Amacı
- C dili ile düşük seviyeli metin düzenleme mantığını sıfırdan kurmak
- Metni satır bazlı bir tamponda (buffer) tutmak ve yönetmek
- İmleç hareketi ve ekran çizimini elle kontrol etmek
- Dosya açma / kaydetme işlemlerini gerçekleştirmek
- Dosya gezgini ile dizin içindeki dosyalar arasında geçiş yapmak
- Geri alma (undo) desteği sağlamak
- Tüm bu işlevleri modüler ve okunabilir bir yapıda toplamak

---

## Mimari ve Modüller
| Modül | Görevi |
|---|---|
| `main.c` | Programın giriş noktası; editörü başlatır ve ana tuş döngüsünü yönetir |
| `editor.c` / `editor.h` | Editörün genel durumunu tutar, tuş girişlerini ilgili işlemlere yönlendirir |
| `buffer.c` / `buffer.h` | Metnin satır bazlı tutulduğu tampon yapısı |
| `cursor.c` / `cursor.h` | İmleç konumu ve hareket mantığı |
| `screen.c` / `screen.h` | Konsol ekranının çizimi ve temizlenmesi |
| `file.c` / `file.h` | Dosya okuma ve yazma (açma/kaydetme) işlemleri |
| `file_browser.c` / `file_browser.h` | Dizin içindeki dosyaları listeleyip seçme arayüzü |
| `tool_box.c` / `tool_box.h` | Üst bilgi / araç çubuğunun (toolbox) çizimi |
| `undo.c` / `undo.h` | Yapılan değişiklikleri geri alma desteği |

---

## Çalışma Prensibi
1. Program başlatıldığında konsol UTF-8 moduna alınır ve editör başlatılır.
2. Ekran temizlenir, araç çubuğu çizilir ve metin editörü ekrana render edilir.
3. Ana döngü, kullanıcının bastığı tuşları Enter beklemeden anlık olarak okur (`_getch`).
4. Her tuş, editör tarafından ilgili işleme (yazma, silme, imleç hareketi, kaydetme, geri alma vb.) yönlendirilir.
5. Yalnızca gerektiğinde ekran yeniden çizilerek performanslı bir görüntüleme sağlanır.
6. Çıkış komutu verildiğinde tampon belleği serbest bırakılır ve program sonlanır.

---

## Kullanılan Teknolojiler
- C (Windows konsol uygulaması)
- `windows.h` ve `conio.h` (anlık tuş okuma, konsol kontrolü)
- UTF-8 konsol çıktısı (`SetConsoleOutputCP`)
- Modüler dosya yapısı (her sorumluluk ayrı .c/.h çiftinde)
- Manuel bellek yönetimi
- Harici kütüphane KULLANILMAMIŞTIR

---

## Derleme ve Çalıştırma

### Batch betiği ile (Windows)
Depodaki `b.bat` betiği tüm kaynak dosyaları derler:
```bash
b.bat
```

### gcc ile (elle)
```bash
gcc main.c editor.c buffer.c cursor.c screen.c file.c file_browser.c tool_box.c undo.c -o notepad
notepad.exe
```

> Not: Proje `conio.h` ve `windows.h` kullandığı için Windows ortamında derlenip çalıştırılmalıdır.
