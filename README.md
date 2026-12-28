**Discord:** https://discord.gg/5xEezr7ku

# VOLKYQ4OS v2.2 — RG353P/V/M Quad-Boot SD1 İmgesi (32GB)

**İlgi alanları / Interests:** Antikythera, El Cezerî, C. Babbage, Enigma, ENIAC, 4004, Cray-1, C64, Web, Dreamcast, PS2, ASIMO, iPhone, D-Wave One, AI

[![VOLKYQ4OS](https://img.youtube.com/vi/Z5bzNhbk0sI/maxresdefault.jpg)](https://youtu.be/Z5bzNhbk0sI)


![acilis](acilis-3.png)

![acilis](acilis-5.png)

![VOLKYQ4OS ana menu](volkyq4os-ana-menu.png)

![VOLKYQ4OS yedek](volkyq4os-yedek.png)

![VOLKYQ4OS SD1 imgesi](volkyq4os-imge.png)

![VOLKYQ4OS main menu EN](volkyq4os-ana-menu-en.png)

![VOLKYQ4OS menu principal ES](volkyq4os-ana-menu-es.png)

![VOLKYQ4OS menu principal PT](volkyq4os-ana-menu-pt.png)





## Türkçe

Tek kartta 4 sistem: **dArkOS + AmberELEC + ROCKNIX + Batocera**.
Sistem seçimi, yedek alma/geri yükleme ve SD1 imgesi oluşturma
**VOLKYQ4OS** menüsünden yapılır (Tools altında).
Volkyport programı SD1'de hazır gelir; oyunlar SD2 kartına konur.

### Türkçe — v2'de geliştirilenler

- **Kartlar arası birleşik listeler:** Ports ve diğer tüm sistemlerde SD1/SD2/SD3'teki oyunlar kendi klasöründe ve kart etiketiyle görünür; oyun bulunduğu karttan çalışır.
- **Çıkarılan kart temizliği:** SD2/SD3 çıkarılınca o kartın oyunları listeden düşer, kart geri takılınca yeniden gelir.
- **SD1 her OS'ta bağlı:** Ports, SD2 takılıyken bile her OS'ta SD1'den gelir. ROCKNIX açılışta Ports/BIOS bağlama yarışı düzeltildi.
- **Volkyport kart seçici:** Kurulumda SD1/SD2/SD3 seçilebilir; Volkyport üç karttaki portları görüp kaldırabilir.
- **AmberELEC:** 130 sistem eşitliği, SD3 desteği, Tools programlarının açılışta kaybolması kalıcı düzeltildi, açılış sesi çeyreğe indirildi ve Select+Start düzeltildi.
- **ROCKNIX:** 132 sistem, eksik klasörler, DOS/MSX ve BIOS bağlama düzeltmeleri, Select+Start düzeltildi.
- **Batocera:** 218 sistem taraması, eksik RetroArch çekirdekleri, DOS düzeltmesi ve Select+Start düzeltildi.
- **dArkOS:** SD3'ün restart sonrası kaybolması ve ES'de D-pad'in çift adım atması kalıcı düzeltildi.
- **Uzun oyun adları:** 3 saniye sonra kayarak tam görünür.
- **Volky3DS:** Log, seeddb desteği ve sarı ekran düzeltmesi eklendi; Nintendo anahtarları ve derlenmiş oyunlar imgeye girmez.
- **Zstd imge oluşturma:** 7z yerine zstd kullanılır; FAT32'ye uygun 1,9 GB parçalar, checksum ve iç boyut doğrulaması vardır. Cihazda imge oluşturma SD2 ve SD3'e doğrulama dahil yaklaşık **77-78 dakika** sürer; 7z ile yaklaşık **180 dakika** sürüyordu.
- **Daha güçlü temizlik:** Taze machine-id; Wi-Fi, Tailscale ve SSH bilgileri, Wine prefix'leri, kişisel kayıtlar ve deneme dosyaları imge dışında tutulur.
- **ROCKNIX güç notu:** Kapanış sonrası açılmama durumunda Power'a 10 saniye basıp bırakma, sonra 3 saniye basma bilgisi eklendi.

Syberia imgenin içinde değildir; ayrıca Volkyport'ta yayınlandı.

### Türkçe — v2.1'de düzeltilenler

- **dArkOS SD3 Ports:** SD3 takılıyken açılışta Ports klasörünün kaybolması kalıcı düzeltildi; iki senkron servisinin çakışması giderildi, tek senkron ES'den önce çalışır.
- **Volky3DS B tuşu:** Oyun listesinde B artık programı kapatmaz; kart seçimi ekranında B oyun listesine döner, çıkış Start+Select ile yapılır. Düzeltme 4 OS'te de uygulandı.

### Türkçe — v2.2'de düzeltilenler

- **SD2/SD3 kart tanıma:** Kart, yuvasına göre tanınır; boş kart okuyucu takılıyken SD3 var sanılmaz.
- **AmberELEC FAT32:** SD2 yuvasındaki FAT32 kartla AmberELEC artık kapanmadan açılır.
- **Batocera:** Açılışta çift kart taraması ve şarj LED'inin yanmaması düzeltildi.
- **Menü:** Alt menülerde "Ana Menü" yerine **Geri** bir önceki menüye döner; kilitli (soluk) satırlara imleç gelmez.
- **Zstd imge oluşturma yalnız dArkOS'ta:** Diğer 3 sistemde Z satırı soluktur; hedef SD2 veya SD3 seçilir, en az 16GB boş alan gerekir.

### Kurulum
1. v2.2 sürümünden 7 parçanın hepsini indir:
   `volkyq4os-sd1-32gb.img.zst.001` ... `.007`
   (https://github.com/Volkybaba/VOLKYQ4OS/releases/tag/v2.2).
   Hepsi aynı klasörde olmalı.
2. İlk parçayı (`.001`) 7-Zip (24.01 veya üstü) ile aç; parçalar
   ard arda okunur. Çıkan dosya: `volkyq4os-sd1-32gb.img`
   (tam 32.000.000.000 bayt). 7-Zip açmazsa zstd aracını kullan:
   https://github.com/meta/zstd/releases/tag/v1.6.0
3. `.img` dosyasını en az 32GB bir SD karta Rufus veya balenaEtcher
   ile yaz. **Karttaki her şey silinir.**
4. Yazma bitince Windows, tanımadığı bölümler için art arda
   "diski biçimlendirmeniz gerekiyor" diye sorar.
   **Hepsine İptal de.** Biri bile onaylanırsa o bölüm silinir,
   kart açılmaz.
5. Kartı RG353P/V/M SD1 yuvasına tak, ikinci yuvayı ilk açılışta
   boş bırak, şarjı tak ve cihazı aç. **İlk açılış dArkOS olur:**
   ekranda "EASYROMS genişletiliyor" yazısı çıkar, oyun alanı
   kartın geri kalanına büyür. Bitene kadar cihazı kapatma,
   reset atma. Sistem değiştirmek için Tools > VOLKYQ4OS.

Parça sayısı: 7 (.001-.006 her biri 1.992.294.400 bayt,
.007 877.993.712 bayt). Eski v1 sürümü aynı sayfada
Releases altında durur.

### Notlar
- Yalnız RG353P/V/M içindir; RG353VS ve RG353PS (1GB, yalnız Linux)
  desteklenmez.
- İmgeye oyun, yedek ve kişisel dosya dahil değildir.
- 32GB'dan büyük kartta artan alan ilk dArkOS açılışında
  EASYROMS'a eklenir (örn. 128GB kartta yaklaşık 95GB oyun alanı).
- Sistem sürümleri: dArkOS v11172026 (17 Kasım 2026),
  AmberELEC pre-release (7 Aralık 2026 derlemesi),
  ROCKNIX 20261202 (2 Aralık 2026), Batocera 44 (15 Kasım 2026).
- **Sistemleri güncellemeyin.** Sonraki güncellemeler quad-boot
  düzenini bozar; güncellemeler bu yüzden kapalıdır.
- **ROCKNIX kapanış sonrası power ile açılmazsa:** Power tuşunu
  10 saniye basılı tutup bırakın, sonra tekrar 3 saniye basılı tutun.

### VOLKYQ4OS menü kullanımı
- Tools > VOLKYQ4OS. Her şey D-pad ile seçilir, **Start ile onaylanır**.
  A tuşu onay değildir.
- Ana menüde çalışan sistem seçilemez (soluk görünür); başka sistem
  seçip Start'a basınca cihaz o sistemle yeniden başlar.
- B = Yedek al, R = Yedekten geri yükleme, I = SD1 imgesi,
  X = Çıkış. Yalnız Çıkış menüyü kapatır.
- Onay ekranları İptal/Hayır üzerinde açılır; kazara onay olmaz.
  Sol/sağ ile değiştir, Start ile onayla.
- Start+Select acil çıkış: menü takılırsa EmulationStation'a döner.
- Yedek: SD1/SD2/SD3 ayrı ayrı, son yedek + boş/toplam alan görünür.
  Kart yoksa soluk, seçilemez. 2GB'dan az boş alan varsa yedek başlamaz.
  En yeni + bir önceki yedek tutulur.
- SD1 imgesi: 32/64/128/256/512GB. M = USB bağla, U = USB çıkar,
  F = Format, Z = Zstd imge oluşturma (yalnız dArkOS'ta; diğer
  sistemlerde soluk). Z hedef kartı sorar: SD2 veya SD3, en az
  16GB boş alan gerekir. F ve boyut seçimi önce SD mi USB mi diye
  sorar: SD = doğrudan karta yazılır, USB = exFAT + .img kopyası.
  Hedef yalnız seçilen/takılı kart/USB'dir, SD1'e dokunulmaz.
- Programlar SD1'dedir, 4 sistemde de aynıdır; ROM kartı değişse de
  Tools değişmez.

### Volky3DS kullanımı

![Volky3DS menu](volky3ds-menu.png)
- Tools > Volky3DS. 3DS oyununu (.cia/.3ds/.cci) kit klasörüne koy:
  `ports/volky3ds/` (SD1'de `volky-tools/device-kit/`).
- `aes_keys.txt` ve `seeddb.bin` kit klasöründe olmalı; imgede ve
  pakette yoktur, kullanıcı koyar. seeddb:
  https://github.com/ihaveamac/3DS-rom-tools/raw/master/seeddb/seeddb.bin
- Menüde oyunu ve kurulacak kartı seç, Start ile derlemeyi başlat.
  Derleme cihazda yapılır, uzun sürer; şarj takılı olsun.
  Çıktı seçilen kartın `ports/<Oyun Adı>/` klasörüne kurulur.
- Log kit klasöründe `volky3ds.log` dosyasındadır.

### Volkyport kullanımı

![Volkyport ana menu](volkyport-menu.png)
- Ports altında Volkyport. Oyun listesinde D-pad ile gez, A ile aç,
  oyunu indir/kur, kurulu oyun Ports menüsünden başlatılır.
- Ana menüde VOLKYQ4OS ekranı: indirme ve destek linkleri QR ile.
- Options > Update programı günceller. Kaldırma yalnız kurulumun
  kurduğu dosyaları siler, kendi dosyalarına dokunmaz.
- Oyunlar SD2 kartına kurulur; program SD1'dedir.

---

## English

Four systems on one card: **dArkOS + AmberELEC + ROCKNIX + Batocera**.
OS switching, backup/restore and SD1 image creation live in the
**VOLKYQ4OS** menu (under Tools). Volkyport comes preinstalled on
SD1; put your games on the SD2 card.

### English — What's improved in v2

- **Unified cross-card lists:** In Ports and every other system, games on SD1/SD2/SD3 appear in their own folder with a card label and run from the card they are on.
- **Removed-card cleanup:** When SD2/SD3 is removed, that card's games leave the lists; they return when the card is reinserted.
- **SD1 mounted in every OS:** Ports comes from SD1 in every OS, even with SD2 inserted. The ROCKNIX boot-time Ports/BIOS mounting race was fixed.
- **Volkyport card picker:** SD1/SD2/SD3 can be chosen during installation; Volkyport can see and remove ports on all three cards.
- **AmberELEC:** 130-system parity, SD3 support, a permanent fix for Tools programs disappearing at boot, boot sound reduced to one quarter, and Select+Start fixed.
- **ROCKNIX:** 132 systems, missing folders, DOS/MSX and BIOS mounting fixes, and Select+Start fixed.
- **Batocera:** 218-system scan, missing RetroArch cores, DOS fix, and Select+Start fixed.
- **dArkOS:** SD3 disappearing after restart and the ES D-pad double-step were permanently fixed.
- **Long game names:** They scroll after 3 seconds so the full name can be read.
- **Volky3DS:** Log, seeddb support, and a yellow-screen fix were added; Nintendo keys and compiled games are not included in the image.
- **Zstd image creation:** Zstd replaces 7z, with FAT32-friendly 1.9 GB parts, checksums, and inner-size verification. Creating an image on the device to SD2 or SD3 takes about **77-78 minutes** including verification, compared with about **180 minutes** with 7z.
- **Stronger cleaning:** A fresh machine-id is used; Wi-Fi, Tailscale and SSH data, Wine prefixes, personal saves, and trial files are kept out of the image.
- **ROCKNIX power note:** If it will not power on after shutdown, hold Power for 10 seconds, release it, then hold it again for 3 seconds.

Syberia is not included in the image; it was published separately in Volkyport.

### English — What's fixed in v2.1

- **dArkOS SD3 Ports:** The Ports folder disappearing at boot with SD3 inserted was permanently fixed; the clash between two sync services was removed, and a single sync now runs before ES.
- **Volky3DS B button:** B no longer closes the program in the game list; on the card selection screen B returns to the game list, and Start+Select exits. The fix was applied in all 4 OSes.

### English — What's fixed in v2.2

- **SD2/SD3 card detection:** Cards are identified by slot; an empty card reader no longer counts as an inserted SD3.
- **AmberELEC FAT32:** AmberELEC now boots with a FAT32 card in the SD2 slot instead of shutting down.
- **Batocera:** The double card scan at boot and the charging LED not lighting were fixed.
- **Menu:** Submenus now say **Back** and return one menu at a time; the cursor never lands on locked (dimmed) rows.
- **Zstd image creation in dArkOS only:** The Z row is dimmed in the other 3 systems; the target is SD2 or SD3 and needs at least 16GB free.

### Install
1. Download all 7 parts of v2.2:
   `volkyq4os-sd1-32gb.img.zst.001` ... `.007`
   (https://github.com/Volkybaba/VOLKYQ4OS/releases/tag/v2.2).
   Keep them in the same folder.
2. Open the first part (`.001`) with 7-Zip (24.01 or newer);
   the parts are read in sequence. You get
   `volkyq4os-sd1-32gb.img` (exactly 32,000,000,000 bytes).
   If 7-Zip does not open it, use the zstd tool:
   https://github.com/meta/zstd/releases/tag/v1.6.0
3. Write the `.img` to an SD card of at least 32GB with Rufus or
   balenaEtcher. **Everything on the card is erased.**
4. After writing, Windows will repeatedly ask to format the
   partitions it does not recognize. **Cancel every prompt.**
   Accepting even one deletes that partition and the card won't boot.
5. Put the card in the RG353P/V/M SD1 slot, leave the second slot
   empty for the first boot, plug in the charger and power on.
   **The first boot is dArkOS:** an "EASYROMS expanding" message
   appears and the games area grows to fill the rest of the card.
   Do not power off or reset until it finishes.
   To switch systems: Tools > VOLKYQ4OS.

Number of parts: 7 (.001-.006 are 1,992,294,400 bytes each,
.007 is 877,993,712 bytes). The old v1 release stays under
Releases on the same page.

### Notes
- RG353P/V/M only; the RG353VS and RG353PS (1GB, Linux-only) are
  not supported.
- No games, backups or personal files are included in the image.
- On a card larger than 32GB, the extra space is added to
  EASYROMS on the first dArkOS boot (about 95GB of games space
  on a 128GB card).
- System versions: dArkOS v11172026 (17 November 2026),
  AmberELEC pre-release (7 December 2026 build),
  ROCKNIX 20261202 (2 December 2026), Batocera 44 (15 November 2026).
- **Do not update the systems.** Later updates break the
  quad-boot layout; updates are off for this reason.
- **If ROCKNIX will not power on after shutdown:** Hold the power
  button for 10 seconds and release, then hold it again for 3 seconds.

### VOLKYQ4OS menu
- Tools > VOLKYQ4OS. Select with the D-pad, **confirm with Start**.
  The A button does not confirm.
- The running system cannot be selected in the main menu (shown dimmed);
  pick another system and press Start to reboot into it.
- B = Backup, R = Restore, I = SD1 image, X = Exit.
  Only Exit closes the menu.
- Confirmation screens open on Cancel/No, so nothing is confirmed by
  accident. Change with left/right, confirm with Start.
- Start+Select is the emergency exit: back to EmulationStation if the
  menu gets stuck.
- Backup: SD1/SD2/SD3 separately, last backup + free/total space shown.
  A missing card is dimmed and cannot be selected. Backup will not start
  with less than 2GB free. The newest backup and the one before it are kept.
- SD1 image: 32/64/128/256/512GB. M = Mount USB, U = Unmount USB,
  F = Format, Z = Create zstd image (dArkOS only; dimmed in the other
  systems). Z asks for the target card: SD2 or SD3, with at least
  16GB free. F and the size selection first ask SD or USB:
  SD = written directly to the card, USB = exFAT + .img copy.
  The target is only the chosen/inserted card/USB; SD1 is never touched.
- Programs live on SD1 and are the same in all 4 systems; Tools do not
  change when the ROM card changes.

### Volky3DS
![Volky3DS menu](volky3ds-menu.png)
- Tools > Volky3DS. Put the 3DS game (.cia/.3ds/.cci) in the kit folder:
  `ports/volky3ds/` (`volky-tools/device-kit/` on SD1).
- `aes_keys.txt` and `seeddb.bin` must be in the kit folder; they are not
  in the image or the package, you add them yourself. seeddb:
  https://github.com/ihaveamac/3DS-rom-tools/raw/master/seeddb/seeddb.bin
- Pick the game and the target card in the menu, start compiling with
  Start. Compiling happens on the device and takes a long time; keep the
  charger plugged in. The result installs to `ports/<Game Name>/` on the
  chosen card.
- The log is `volky3ds.log` in the kit folder.

### Volkyport
![Volkyport main menu](volkyport-menu.png)
- Volkyport is under Ports. Browse the game list with the D-pad, open
  with A, download/install the game; installed games start from the
  Ports menu.
- The VOLKYQ4OS screen in the main menu: download and support links
  with QR codes.
- Options > Update updates the program. Uninstalling removes only the
  files the install created; your own files are not touched.
- Games install to the SD2 card; the program lives on SD1.

---

## Español

Cuatro sistemas en una tarjeta: **dArkOS + AmberELEC + ROCKNIX +
Batocera**. El cambio de sistema, la copia de seguridad/restauración
y la creación de imagen SD1 están en el menú **VOLKYQ4OS**
(en Tools). Volkyport viene instalado en SD1; los juegos van en la
tarjeta SD2.

### Español — Mejoras de la v2

- **Listas unificadas entre tarjetas:** En Ports y en todos los demás sistemas, los juegos de SD1/SD2/SD3 aparecen en su propia carpeta con la etiqueta de la tarjeta y se ejecutan desde la tarjeta donde están.
- **Limpieza al retirar una tarjeta:** Al retirar SD2/SD3, los juegos de esa tarjeta desaparecen de las listas y vuelven al reinsertarla.
- **SD1 montada en todos los sistemas:** Ports viene de SD1 en todos los sistemas, incluso con SD2 insertada. Se corrigió la condición de carrera de montaje de Ports/BIOS al arrancar ROCKNIX.
- **Selector de tarjeta de Volkyport:** Durante la instalación se puede elegir SD1/SD2/SD3; Volkyport puede ver y eliminar ports de las tres tarjetas.
- **AmberELEC:** Paridad de 130 sistemas, compatibilidad con SD3, corrección permanente de la desaparición de programas de Tools al arrancar, sonido de arranque reducido a un cuarto y Select+Start corregido.
- **ROCKNIX:** 132 sistemas, carpetas faltantes, correcciones de montaje de DOS/MSX y BIOS, y Select+Start corregido.
- **Batocera:** Escaneo de 218 sistemas, núcleos RetroArch faltantes, corrección de DOS y Select+Start corregido.
- **dArkOS:** Se corrigieron de forma permanente la desaparición de SD3 tras reiniciar y el doble paso del D-pad en ES.
- **Nombres largos de juegos:** Se desplazan tras 3 segundos para poder leer el nombre completo.
- **Volky3DS:** Se añadieron registro, compatibilidad con seeddb y corrección de la pantalla amarilla; las claves de Nintendo y los juegos compilados no se incluyen en la imagen.
- **Creación de imagen con Zstd:** Zstd sustituye a 7z, con partes de 1,9 GB compatibles con FAT32, sumas de comprobación y verificación del tamaño interno. Crear una imagen en el dispositivo en SD2 o SD3 tarda unos **77-78 minutos**, verificación incluida, frente a unos **180 minutos** con 7z.
- **Limpieza más completa:** Se usa un machine-id nuevo; los datos de Wi-Fi, Tailscale y SSH, los prefijos de Wine, las partidas personales y los archivos de prueba quedan fuera de la imagen.
- **Nota de encendido de ROCKNIX:** Si no enciende tras apagarse, mantén pulsado Power durante 10 segundos, suéltalo y vuelve a mantenerlo pulsado 3 segundos.

Syberia no está incluido en la imagen; se publicó por separado en Volkyport.

### Español — Correcciones de la v2.1

- **dArkOS SD3 Ports:** Se corrigió de forma permanente la desaparición de la carpeta Ports al arrancar con SD3 insertada; se eliminó el conflicto entre dos servicios de sincronización y ahora una única sincronización se ejecuta antes de ES.
- **Botón B de Volky3DS:** B ya no cierra el programa en la lista de juegos; en la pantalla de selección de tarjeta, B vuelve a la lista de juegos y Start+Select sale. La corrección se aplicó en los 4 sistemas.

### Español — Correcciones de la v2.2

- **Detección de tarjetas SD2/SD3:** Las tarjetas se identifican por su ranura; un lector de tarjetas vacío ya no cuenta como SD3 insertada.
- **AmberELEC FAT32:** AmberELEC ahora arranca con una tarjeta FAT32 en la ranura SD2 en lugar de apagarse.
- **Batocera:** Se corrigieron el doble escaneo de tarjetas al arrancar y el LED de carga que no se encendía.
- **Menú:** Los submenús ahora dicen **Atrás** y vuelven un menú cada vez; el cursor nunca cae en filas bloqueadas (atenuadas).
- **Creación de imagen Zstd solo en dArkOS:** La fila Z está atenuada en los otros 3 sistemas; el destino es SD2 o SD3 y necesita al menos 16GB libres.

### Instalación
1. Descarga las 7 partes de la v2.2:
   `volkyq4os-sd1-32gb.img.zst.001` ... `.007`
   (https://github.com/Volkybaba/VOLKYQ4OS/releases/tag/v2.2).
   Todas en la misma carpeta.
2. Abre la primera parte (`.001`) con 7-Zip (24.01 o posterior);
   las partes se leen en orden. Obtienes
   `volkyq4os-sd1-32gb.img` (exactamente 32.000.000.000 bytes).
   Si 7-Zip no lo abre, usa la herramienta zstd:
   https://github.com/meta/zstd/releases/tag/v1.6.0
3. Escribe el `.img` en una tarjeta SD de al menos 32GB con Rufus o
   balenaEtcher. **Se borra todo el contenido de la tarjeta.**
4. Al terminar, Windows pedirá formatear las particiones que no
   reconoce, una tras otra. **Cancela todos los avisos.**
   Aceptar uno solo borra esa partición y la tarjeta no arrancará.
5. Pon la tarjeta en la ranura SD1 del RG353P/V/M, deja la segunda
   ranura vacía en el primer arranque, conecta el cargador y
   enciende. **El primer arranque es dArkOS:** aparece un mensaje
   de ampliación de EASYROMS y el área de juegos crece hasta
   ocupar el resto de la tarjeta. No apagues ni reinicies hasta
   que termine. Para cambiar de sistema: Tools > VOLKYQ4OS.

Número de partes: 7 (.001-.006 de 1.992.294.400 bytes cada una,
.007 de 877.993.712 bytes). La antigua v1 sigue en Releases,
en la misma página.

### Notas
- Solo para RG353P/V/M; RG353VS y RG353PS (1GB, solo Linux) no
  están soportados.
- La imagen no incluye juegos, copias de seguridad ni archivos personales.
- En una tarjeta mayor de 32GB, el espacio extra se añade a
  EASYROMS en el primer arranque de dArkOS (unos 95GB para
  juegos en una tarjeta de 128GB).
- Versiones del sistema: dArkOS v11172026 (17 de noviembre de 2026),
  AmberELEC pre-release (compilación del 7 de diciembre de 2026),
  ROCKNIX 20261202 (2 de diciembre de 2026), Batocera 44
  (15 de noviembre de 2026).
- **No actualices los sistemas.** Las actualizaciones posteriores
  rompen el quad-boot; por eso están desactivadas.
- **Si ROCKNIX no enciende con el botón de encendido tras apagarse:**
  Mantén pulsado el botón de encendido 10 segundos, suéltalo y
  vuelve a mantenerlo pulsado 3 segundos.

### Menú VOLKYQ4OS
- Tools > VOLKYQ4OS. Se selecciona con el D-pad y **se confirma con Start**.
  El botón A no confirma.
- El sistema en uso no se puede seleccionar en el menú principal (se ve
  atenuado); elige otro sistema y pulsa Start para reiniciar con él.
- B = Copia de seguridad, R = Restaurar, I = Imagen SD1, X = Salir.
  Solo Salir cierra el menú.
- Las pantallas de confirmación se abren en Cancelar/No, para no confirmar
  por accidente. Cambia con izquierda/derecha, confirma con Start.
- Start+Select es la salida de emergencia: vuelve a EmulationStation si
  el menú se queda bloqueado.
- Copia de seguridad: SD1/SD2/SD3 por separado, se muestra la última copia
  y el espacio libre/total. Una tarjeta ausente se ve atenuada y no se
  puede seleccionar. La copia no empieza con menos de 2GB libres.
  Se guardan la copia más nueva y la anterior.
- Imagen SD1: 32/64/128/256/512GB. M = Montar USB, U = Desmontar USB,
  F = Formatear, Z = Crear imagen zstd (solo en dArkOS; atenuada en los
  otros sistemas). Z pregunta la tarjeta de destino: SD2 o SD3, con al
  menos 16GB libres. F y la selección de tamaño preguntan primero SD o
  USB: SD = se escribe directamente en la tarjeta, USB = exFAT + copia
  .img. El destino es solo la tarjeta/USB elegida o insertada;
  SD1 nunca se toca.
- Los programas están en SD1 y son los mismos en los 4 sistemas; Tools no
  cambia aunque cambie la tarjeta de ROMs.

### Volky3DS
![Menú Volky3DS](volky3ds-menu.png)
- Tools > Volky3DS. Pon el juego de 3DS (.cia/.3ds/.cci) en la carpeta kit:
  `ports/volky3ds/` (`volky-tools/device-kit/` en SD1).
- `aes_keys.txt` y `seeddb.bin` deben estar en la carpeta kit; no están en
  la imagen ni en el paquete, los pones tú. seeddb:
  https://github.com/ihaveamac/3DS-rom-tools/raw/master/seeddb/seeddb.bin
- Elige el juego y la tarjeta de destino en el menú e inicia la
  compilación con Start. La compilación se hace en el dispositivo y tarda
  mucho; mantén el cargador conectado. El resultado se instala en
  `ports/<Nombre del juego>/` en la tarjeta elegida.
- El registro está en `volky3ds.log`, en la carpeta kit.

### Volkyport
![Menú principal de Volkyport](volkyport-menu.png)
- Volkyport está en Ports. Recorre la lista de juegos con el D-pad, abre
  con A, descarga/instala el juego; los juegos instalados se inician
  desde el menú Ports.
- La pantalla VOLKYQ4OS del menú principal: enlaces de descarga y apoyo
  con códigos QR.
- Options > Update actualiza el programa. Desinstalar elimina solo los
  archivos que creó la instalación; tus archivos no se tocan.
- Los juegos se instalan en la tarjeta SD2; el programa está en SD1.

---

## Português (Brasil)

Quatro sistemas em um cartão: **dArkOS + AmberELEC + ROCKNIX +
Batocera**. A troca de sistema, backup/restauração e criação de
imagem SD1 estão no menu **VOLKYQ4OS** (em Tools). O Volkyport
vem instalado no SD1; os jogos vão no cartão SD2.

### Português (Brasil) — Melhorias da v2

- **Listas unificadas entre cartões:** Em Ports e em todos os outros sistemas, os jogos do SD1/SD2/SD3 aparecem em sua própria pasta com o rótulo do cartão e rodam a partir do cartão onde estão.
- **Limpeza de cartão removido:** Ao remover o SD2/SD3, os jogos desse cartão saem das listas e voltam quando o cartão é reinserido.
- **SD1 montado em todos os sistemas:** Ports vem do SD1 em todos os sistemas, mesmo com o SD2 inserido. A condição de corrida na montagem de Ports/BIOS na inicialização do ROCKNIX foi corrigida.
- **Seletor de cartão do Volkyport:** SD1/SD2/SD3 pode ser escolhido durante a instalação; o Volkyport pode ver e remover ports dos três cartões.
- **AmberELEC:** Paridade de 130 sistemas, suporte a SD3, correção permanente do desaparecimento dos programas de Tools na inicialização, som de inicialização reduzido a um quarto e Select+Start corrigido.
- **ROCKNIX:** 132 sistemas, pastas faltantes, correções de montagem de DOS/MSX e BIOS, e Select+Start corrigido.
- **Batocera:** Varredura de 218 sistemas, núcleos RetroArch faltantes, correção de DOS e Select+Start corrigido.
- **dArkOS:** O desaparecimento do SD3 após reiniciar e o passo duplo do D-pad no ES foram corrigidos permanentemente.
- **Nomes longos de jogos:** Eles rolam após 3 segundos para que o nome completo possa ser lido.
- **Volky3DS:** Log, suporte a seeddb e correção da tela amarela foram adicionados; chaves Nintendo e jogos compilados não entram na imagem.
- **Criação de imagem com Zstd:** O Zstd substitui o 7z, com partes de 1,9 GB compatíveis com FAT32, checksums e verificação do tamanho interno. Criar uma imagem no aparelho para SD2 ou SD3 leva cerca de **77-78 minutos**, incluindo a verificação, contra cerca de **180 minutos** com 7z.
- **Limpeza mais forte:** Um machine-id novo é usado; dados de Wi-Fi, Tailscale e SSH, prefixos Wine, saves pessoais e arquivos de teste ficam fora da imagem.
- **Nota de energia do ROCKNIX:** Se ele não ligar após desligar, segure Power por 10 segundos, solte e segure novamente por 3 segundos.

Syberia não está incluído na imagem; foi publicado separadamente no Volkyport.

### Português (Brasil) — Correções da v2.1

- **dArkOS SD3 Ports:** O desaparecimento da pasta Ports na inicialização com o SD3 inserido foi corrigido permanentemente; o conflito entre dois serviços de sincronização foi removido e uma única sincronização agora roda antes do ES.
- **Botão B do Volky3DS:** B não fecha mais o programa na lista de jogos; na tela de seleção de cartão, B volta à lista de jogos e Start+Select sai. A correção foi aplicada nos 4 sistemas.

### Português (Brasil) — Correções da v2.2

- **Detecção de cartões SD2/SD3:** Os cartões são identificados pelo slot; um leitor de cartões vazio não conta mais como SD3 inserido.
- **AmberELEC FAT32:** O AmberELEC agora inicia com um cartão FAT32 no slot SD2 em vez de desligar.
- **Batocera:** A varredura dupla de cartões na inicialização e o LED de carga que não acendia foram corrigidos.
- **Menu:** Os submenus agora dizem **Voltar** e retornam um menu por vez; o cursor nunca cai em linhas bloqueadas (apagadas).
- **Criação de imagem Zstd só no dArkOS:** A linha Z fica apagada nos outros 3 sistemas; o destino é SD2 ou SD3 e precisa de pelo menos 16GB livres.

### Instalação
1. Baixe as 7 partes da v2.2:
   `volkyq4os-sd1-32gb.img.zst.001` ... `.007`
   (https://github.com/Volkybaba/VOLKYQ4OS/releases/tag/v2.2).
   Todas na mesma pasta.
2. Abra a primeira parte (`.001`) com o 7-Zip (24.01 ou mais novo);
   as partes são lidas em sequência. Você obtém
   `volkyq4os-sd1-32gb.img` (exatamente 32.000.000.000 bytes).
   Se o 7-Zip não abrir, use a ferramenta zstd:
   https://github.com/meta/zstd/releases/tag/v1.6.0
3. Grave o `.img` em um cartão SD de pelo menos 32GB com Rufus ou
   balenaEtcher. **Todo o conteúdo do cartão será apagado.**
4. Ao terminar, o Windows pedirá para formatar as partições que não
   reconhece, uma após a outra. **Cancele todos os avisos.**
   Aceitar um só apaga aquela partição e o cartão não iniciará.
5. Coloque o cartão no slot SD1 do RG353P/V/M, deixe o segundo
   slot vazio na primeira inicialização, conecte o carregador e
   ligue. **A primeira inicialização é o dArkOS:** aparece uma
   mensagem de expansão do EASYROMS e a área de jogos cresce até
   ocupar o resto do cartão. Não desligue nem reinicie até
   terminar. Para trocar de sistema: Tools > VOLKYQ4OS.

Número de partes: 7 (.001-.006 com 1.992.294.400 bytes cada,
.007 com 877.993.712 bytes). A antiga v1 continua em Releases,
na mesma página.

### Notas
- Somente para RG353P/V/M; RG353VS e RG353PS (1GB, só Linux) não
  são suportados.
- A imagem não inclui jogos, backups nem arquivos pessoais.
- Em um cartão maior que 32GB, o espaço extra é adicionado ao
  EASYROMS na primeira inicialização do dArkOS (cerca de 95GB para
  jogos em um cartão de 128GB).
- Versões do sistema: dArkOS v11172026 (17 de novembro de 2026),
  AmberELEC pre-release (compilação de 7 de dezembro de 2026),
  ROCKNIX 20261202 (2 de dezembro de 2026), Batocera 44
  (15 de novembro de 2026).
- **Não atualize os sistemas.** Atualizações posteriores quebram o
  quad-boot; por isso estão desativadas.
- **Se o ROCKNIX não ligar pelo botão de energia após desligar:**
  Segure o botão de energia por 10 segundos, solte e segure
  novamente por 3 segundos.

### Menu VOLKYQ4OS
- Tools > VOLKYQ4OS. Selecione com o D-pad e **confirme com Start**.
  O botão A não confirma.
- O sistema em uso não pode ser selecionado no menu principal (aparece
  apagado); escolha outro sistema e aperte Start para reiniciar nele.
- B = Backup, R = Restaurar, I = Imagem SD1, X = Sair.
  Só Sair fecha o menu.
- As telas de confirmação abrem em Cancelar/Não, para nada ser confirmado
  por acidente. Mude com esquerda/direita, confirme com Start.
- Start+Select é a saída de emergência: volta ao EmulationStation se o
  menu travar.
- Backup: SD1/SD2/SD3 separados, mostrando o último backup e o espaço
  livre/total. Cartão ausente aparece apagado e não pode ser selecionado.
  O backup não começa com menos de 2GB livres. São mantidos o backup mais
  novo e o anterior.
- Imagem SD1: 32/64/128/256/512GB. M = Montar USB, U = Desmontar USB,
  F = Formatar, Z = Criar imagem zstd (só no dArkOS; apagada nos outros
  sistemas). Z pergunta o cartão de destino: SD2 ou SD3, com pelo menos
  16GB livres. F e a seleção de tamanho perguntam primeiro SD ou USB:
  SD = escrito direto no cartão, USB = exFAT + cópia .img.
  O destino é só o cartão/USB escolhido ou inserido; o SD1 nunca é tocado.
- Os programas ficam no SD1 e são os mesmos nos 4 sistemas; Tools não
  muda quando o cartão de ROMs muda.

### Volky3DS
![Menu Volky3DS](volky3ds-menu.png)
- Tools > Volky3DS. Coloque o jogo de 3DS (.cia/.3ds/.cci) na pasta kit:
  `ports/volky3ds/` (`volky-tools/device-kit/` no SD1).
- `aes_keys.txt` e `seeddb.bin` precisam estar na pasta kit; eles não
  estão na imagem nem no pacote, você coloca. seeddb:
  https://github.com/ihaveamac/3DS-rom-tools/raw/master/seeddb/seeddb.bin
- Escolha o jogo e o cartão de destino no menu e inicie a compilação com
  Start. A compilação é feita no aparelho e demora bastante; deixe o
  carregador ligado. O resultado é instalado em `ports/<Nome do jogo>/`
  no cartão escolhido.
- O log fica em `volky3ds.log`, na pasta kit.

### Volkyport
![Menu principal do Volkyport](volkyport-menu.png)
- O Volkyport fica em Ports. Navegue na lista de jogos com o D-pad, abra
  com A, baixe/instale o jogo; jogos instalados são iniciados pelo menu
  Ports.
- A tela VOLKYQ4OS no menu principal: links de download e apoio com
  códigos QR.
- Options > Update atualiza o programa. Desinstalar remove só os arquivos
  que a instalação criou; seus arquivos não são tocados.
- Os jogos são instalados no cartão SD2; o programa fica no SD1.

---

## 中文

一张卡，四个系统：**dArkOS + AmberELEC + ROCKNIX + Batocera**。
系统切换、备份/恢复和 SD1 镜像制作都在 **VOLKYQ4OS** 菜单中
（位于 Tools 下）。Volkyport 已预装在 SD1 上；游戏请放在 SD2 卡上。

### 中文 — v2 的改进

- **跨卡统一列表：** 在 Ports 和其他所有系统中，SD1/SD2/SD3 上的游戏都会显示在各自的文件夹中并带有卡标签，并从所在卡运行。
- **拔卡清理：** 拔出 SD2/SD3 后，该卡的游戏会从列表中消失；重新插入后会恢复。
- **每个系统都挂载 SD1：** 即使插入 SD2，每个系统中的 Ports 也来自 SD1。ROCKNIX 启动时 Ports/BIOS 挂载竞态已修复。
- **Volkyport 选卡：** 安装时可选择 SD1/SD2/SD3；Volkyport 可以查看并删除三张卡上的 ports。
- **AmberELEC：** 130 个系统对齐、SD3 支持、永久修复 Tools 程序在启动时消失、启动声音降至四分之一，并修复 Select+Start。
- **ROCKNIX：** 132 个系统、缺失文件夹、DOS/MSX 和 BIOS 挂载修复，并修复 Select+Start。
- **Batocera：** 218 个系统扫描、缺失的 RetroArch 核心、DOS 修复，并修复 Select+Start。
- **dArkOS：** 永久修复重启后 SD3 消失以及 ES 中方向键跳两格的问题。
- **长游戏名：** 3 秒后滚动显示，以便读完完整名称。
- **Volky3DS：** 增加了日志、seeddb 支持和黄屏修复；Nintendo 密钥和已编译游戏不包含在镜像中。
- **Zstd 镜像制作：** 用 Zstd 代替 7z，分卷为适合 FAT32 的 1.9 GB，带校验和与内部大小验证。在设备上向 SD2 或 SD3 制作镜像（含验证）约需 **77-78 分钟**，而 7z 约需 **180 分钟**。
- **更彻底的清理：** 使用新的 machine-id；Wi-Fi、Tailscale 和 SSH 数据、Wine 前缀、个人存档和测试文件都不会进入镜像。
- **ROCKNIX 电源说明：** 如果关机后无法开机，请按住 Power 10 秒后松开，再按住 3 秒。

Syberia 不包含在镜像中；它已单独发布在 Volkyport 中。

### 中文 — v2.1 的修复

- **dArkOS SD3 Ports：** 永久修复插入 SD3 时开机 Ports 文件夹消失的问题；消除了两个同步服务之间的冲突，现在只有一个同步在 ES 之前运行。
- **Volky3DS B 键：** 在游戏列表中 B 不再关闭程序；在选卡画面 B 返回游戏列表，Start+Select 退出。该修复已应用于全部 4 个系统。

### 中文 — v2.2 的修复

- **SD2/SD3 卡识别：** 按卡槽识别卡；空读卡器不再被当作已插入 SD3。
- **AmberELEC FAT32：** SD2 卡槽插入 FAT32 卡时，AmberELEC 现在能正常启动，不再关机。
- **Batocera：** 修复了开机双重扫卡和充电 LED 不亮的问题。
- **菜单：** 子菜单现在显示**返回**，逐级返回上一菜单；光标不会落到锁定（灰色）行上。
- **Zstd 镜像制作仅在 dArkOS 中：** 其他 3 个系统中 Z 行是灰色的；目标可选 SD2 或 SD3，至少需要 16GB 空闲空间。

### 安装
1. 下载 v2.2 的全部 7 个分卷：
   `volkyq4os-sd1-32gb.img.zst.001` ... `.007`
   （https://github.com/Volkybaba/VOLKYQ4OS/releases/tag/v2.2）。
   全部放在同一个文件夹里。
2. 用 7-Zip（24.01 或更新版本）打开第一个分卷（`.001`），
   分卷会依次读取。得到 `volkyq4os-sd1-32gb.img`
   （正好 32,000,000,000 字节）。如果 7-Zip 打不开，
   请使用 zstd 工具：https://github.com/meta/zstd/releases/tag/v1.6.0
3. 用 Rufus 或 balenaEtcher 把 `.img` 写入至少 32GB 的 SD 卡。
   **卡上所有内容都会被清除。**
4. 写入后，Windows 会反复提示格式化它不认识的分区。
   **每个提示都点取消。** 只要确认一个，该分区就会被删除，
   卡将无法启动。
5. 把卡插入 RG353P/V/M 的 SD1 卡槽，首次启动时第二卡槽保持
   空置，插上充电器并开机。**首次启动是 dArkOS：** 屏幕会显示
   EASYROMS 正在扩展，游戏空间会扩大到卡的剩余容量。
   完成前不要关机或重置。切换系统：Tools > VOLKYQ4OS。

分卷数：7（.001-.006 各 1,992,294,400 字节，
.007 为 877,993,712 字节）。旧版 v1 仍在同一页面的
Releases 下。

### 说明
- 仅支持 RG353P/V/M；RG353VS 和 RG353PS（1GB，仅 Linux）不支持。
- 镜像不包含游戏、备份或个人文件。
- 大于 32GB 的卡，额外空间会在首次 dArkOS 启动时加入
  EASYROMS（128GB 卡约有 95GB 游戏空间）。
- 系统版本：dArkOS v11172026（2026 年 11 月 17 日）、
  AmberELEC 预发布版（2026 年 12 月 7 日构建）、
  ROCKNIX 20261202（2026 年 12 月 2 日）、Batocera 44
  （2026 年 11 月 15 日）。
- **不要更新系统。** 后续更新会破坏四系统启动布局；
  因此更新已关闭。
- **如果 ROCKNIX 关机后按电源键无法开机：** 按住电源键 10 秒后
  松开，再按住 3 秒。

### VOLKYQ4OS 菜单
- Tools > VOLKYQ4OS。用方向键选择，**用 Start 确认**。A 键不是确认。
- 主菜单中正在运行的系统无法选择（显示为灰色）；选择其他系统并按
  Start，设备会重启进入该系统。
- B = 备份，R = 恢复，I = SD1 镜像，X = 退出。只有退出能关闭菜单。
- 确认界面默认停在取消/否上，不会误确认。左右切换，Start 确认。
- Start+Select 是紧急退出：菜单卡住时返回 EmulationStation。
- 备份：SD1/SD2/SD3 分开显示，显示上次备份和剩余/总空间。没有卡时
  显示为灰色，无法选择。剩余空间少于 2GB 时备份不会开始。
  保留最新和上一次备份。
- SD1 镜像：32/64/128/256/512GB。M = 挂载 USB，U = 卸载 USB，
  F = 格式化，Z = 制作 zstd 镜像（仅在 dArkOS 中；其他系统中为灰色）。
  Z 会询问目标卡：SD2 或 SD3，至少需要 16GB 空闲空间。
  F 和大小选择会先问 SD 还是 USB：SD = 直接写入卡，
  USB = exFAT + .img 副本。目标只是所选/插入的卡/USB，绝不触碰 SD1。
- 程序在 SD1 上，4 个系统中相同；更换 ROM 卡时 Tools 不变。

### Volky3DS
![Volky3DS 菜单](volky3ds-menu.png)
- Tools > Volky3DS。把 3DS 游戏（.cia/.3ds/.cci）放进 kit 文件夹：
  `ports/volky3ds/`（SD1 上的 `volky-tools/device-kit/`）。
- `aes_keys.txt` 和 `seeddb.bin` 必须在 kit 文件夹中；镜像和安装包里
  没有，需要你自己放。seeddb：
  https://github.com/ihaveamac/3DS-rom-tools/raw/master/seeddb/seeddb.bin
- 在菜单中选择游戏和目标卡，用 Start 开始编译。编译在设备上进行，
  需要很长时间；请插着充电器。结果安装到所选卡的
  `ports/<游戏名>/` 文件夹。
- 日志在 kit 文件夹的 `volky3ds.log` 中。

### Volkyport
![Volkyport 主菜单](volkyport-menu.png)
- Volkyport 在 Ports 下。用方向键浏览游戏列表，用 A 打开，
  下载/安装游戏；已安装的游戏从 Ports 菜单启动。
- 主菜单中的 VOLKYQ4OS 界面：带二维码的下载和支持链接。
- Options > Update 更新程序。卸载只删除安装创建的文件，
  不会动你自己的文件。
- 游戏安装到 SD2 卡；程序在 SD1 上。

---

## 日本語

1枚のカードに4つのシステム：**dArkOS + AmberELEC + ROCKNIX +
Batocera**。システムの切り替え、バックアップ/復元、SD1イメージの
作成は **VOLKYQ4OS** メニュー（Tools 内）で行います。
Volkyport は SD1 にインストール済みです。ゲームは SD2 カードに
入れてください。

### 日本語 — v2の改善点

- **カード横断の統一リスト：** Portsと他のすべてのシステムで、SD1/SD2/SD3のゲームがそれぞれのフォルダにカードラベル付きで表示され、入っているカードから起動します。
- **カード取り外し時の整理：** SD2/SD3を取り外すと、そのカードのゲームはリストから消え、再挿入すると戻ります。
- **すべてのOSでSD1をマウント：** SD2が入っていても、すべてのOSでPortsはSD1から来ます。ROCKNIX起動時のPorts/BIOSマウント競合を修正しました。
- **Volkyportのカード選択：** インストール時にSD1/SD2/SD3を選べます。Volkyportは3枚すべてのカードのportを表示・削除できます。
- **AmberELEC：** 130システムの一致、SD3対応、起動時にToolsのプログラムが消える問題の恒久修正、起動音を4分の1に低減、Select+Startの修正。
- **ROCKNIX：** 132システム、不足フォルダ、DOS/MSXとBIOSマウントの修正、Select+Startの修正。
- **Batocera：** 218システムのスキャン、不足していたRetroArchコア、DOSの修正、Select+Startの修正。
- **dArkOS：** 再起動後にSD3が消える問題と、ESでD-padが2段進む問題を恒久修正しました。
- **長いゲーム名：** 3秒後にスクロールし、名前全体を読めます。
- **Volky3DS：** ログ、seeddb対応、黄色画面の修正を追加しました。Nintendoキーとコンパイル済みゲームはイメージに含まれません。
- **Zstdイメージ作成：** 7zの代わりにZstdを使い、FAT32に適した1.9 GBパート、チェックサム、内部サイズ検証を行います。本体でのSD2／SD3へのイメージ作成は検証込みで約**77-78分**で、7zの約**180分**より短くなりました。
- **より強いクリーニング：** 新しいmachine-idを使い、Wi-Fi、Tailscale、SSHのデータ、Wineプレフィックス、個人セーブ、試行ファイルはイメージに入れません。
- **ROCKNIX電源メモ：** シャットダウン後に電源が入らない場合は、Powerを10秒押し続けて離し、もう一度3秒押し続けます。

Syberiaはイメージに含まれていません。Volkyportで別途公開されています。

### 日本語 — v2.1の修正点

- **dArkOS SD3 Ports：** SD3挿入時に起動時にPortsフォルダが消える問題を恒久修正しました。2つの同期サービスの競合をなくし、ESの前に単一の同期が実行されます。
- **Volky3DS Bボタン：** ゲームリストでBを押してもプログラムが閉じなくなりました。カード選択画面ではBでゲームリストに戻り、Start+Selectで終了します。修正は4つのOSすべてに適用されています。

### 日本語 — v2.2の修正点

- **SD2/SD3カード認識：** カードはスロットで識別されます。空のカードリーダーはSD3挿入として扱われなくなりました。
- **AmberELEC FAT32：** SD2スロットにFAT32カードが入っていても、AmberELECはシャットダウンせず起動するようになりました。
- **Batocera：** 起動時のカード二重スキャンと、充電LEDが点かない問題を修正しました。
- **メニュー：** サブメニューは**戻る**と表示され、1つずつ前のメニューに戻ります。カーソルはロックされた（薄い）行には止まりません。
- **Zstdイメージ作成はdArkOSのみ：** 他の3システムではZ行が薄く表示されます。対象はSD2またはSD3で、16GB以上の空きが必要です。

### インストール
1. v2.2 の全7パートをダウンロードします：
   `volkyq4os-sd1-32gb.img.zst.001` ... `.007`
   （https://github.com/Volkybaba/VOLKYQ4OS/releases/tag/v2.2）。
   すべて同じフォルダーに置いてください。
2. 最初のパート（`.001`）を 7-Zip（24.01 以降）で開きます。
   パートは順番に読み込まれます。
   `volkyq4os-sd1-32gb.img`（ちょうど 32,000,000,000 バイト）が
   得られます。7-Zip で開けない場合は zstd ツールを使ってください：
   https://github.com/meta/zstd/releases/tag/v1.6.0
3. Rufus または balenaEtcher で `.img` を 32GB 以上の SD カードに
   書き込みます。**カードの内容はすべて消去されます。**
4. 書き込み後、Windows は認識できないパーティションの
   フォーマットを繰り返し求めます。**すべてキャンセルしてください。**
   1つでも承認するとそのパーティションが削除され、
   カードは起動しなくなります。
5. カードを RG353P/V/M の SD1 スロットに入れ、初回起動時は
   2つ目のスロットを空のままにし、充電器を接続して電源を入れます。
   **初回起動は dArkOS です：** EASYROMS の拡張中メッセージが表示され、
   ゲーム領域がカードの残り全体に広がります。終わるまで電源を
   切ったりリセットしたりしないでください。
   システムの切り替え：Tools > VOLKYQ4OS。

パート数：7（.001-.006 は各 1,992,294,400 バイト、
.007 は 877,993,712 バイト）。旧 v1 は同じページの
Releases に残っています。

### 注意
- RG353P/V/M 専用です。RG353VS と RG353PS（1GB、Linux のみ）は
  対応していません。
- イメージにゲーム、バックアップ、個人ファイルは含まれていません。
- 32GB より大きいカードでは、余った容量が初回 dArkOS 起動時に
  EASYROMS に追加されます（128GB カードで約 95GB のゲーム領域）。
- システムバージョン：dArkOS v11172026（2026年11月17日）、
  AmberELEC プレリリース（2026年12月7日ビルド）、
  ROCKNIX 20261202（2026年12月2日）、Batocera 44
  （2026年11月15日）。
- **システムを更新しないでください。** 後続の更新はクアッドブート
  構成を壊します。そのため更新はオフになっています。
- **ROCKNIXがシャットダウン後に電源ボタンで起動しない場合：**
  電源ボタンを10秒間押し続けて離し、もう一度3秒間押し続けます。

### VOLKYQ4OS メニュー
- Tools > VOLKYQ4OS。D-padで選択し、**Startで確定**します。
  Aボタンは確定ではありません。
- メインメニューでは実行中のシステムは選択できません（薄く表示）。
  別のシステムを選んでStartを押すと、そのシステムで再起動します。
- B = バックアップ、R = 復元、I = SD1イメージ、X = 終了。
  メニューを閉じるのは終了だけです。
- 確認画面はキャンセル/いいえで開くので、誤って確定しません。
  左右で切り替え、Startで確定します。
- Start+Selectは緊急終了：メニューが固まったらEmulationStationに
  戻ります。
- バックアップ：SD1/SD2/SD3ごとに、最後のバックアップと空き/全体の
  容量を表示します。カードがない場合は薄く表示され選択できません。
  空きが2GB未満だとバックアップは始まりません。
  最新とその前のバックアップが保持されます。
- SD1イメージ：32/64/128/256/512GB。M = USBマウント、
  U = USBアンマウント、F = フォーマット、
  Z = zstdイメージ作成（dArkOSのみ。他のシステムでは薄く表示）。
  Zでは対象カードを聞きます：SD2またはSD3、16GB以上の空きが必要です。
  Fとサイズ選択ではまずSDかUSBかを聞きます：
  SD = カードに直接書き込み、USB = exFAT + .imgコピー。
  対象は選択/挿入されたカード/USBだけで、SD1には触れません。
- プログラムはSD1にあり、4システムとも同じです。ROMカードを替えても
  Toolsは変わりません。

### Volky3DS
![Volky3DS メニュー](volky3ds-menu.png)
- Tools > Volky3DS。3DSゲーム（.cia/.3ds/.cci）をkitフォルダに入れます：
  `ports/volky3ds/`（SD1の `volky-tools/device-kit/`）。
- `aes_keys.txt` と `seeddb.bin` がkitフォルダに必要です。イメージや
  パッケージには含まれていないので、自分で入れてください。seeddb：
  https://github.com/ihaveamac/3DS-rom-tools/raw/master/seeddb/seeddb.bin
- メニューでゲームとインストール先カードを選び、Startでコンパイルを
  開始します。コンパイルは本体で行われ、長い時間がかかります。
  充電器をつないでください。結果は選んだカードの
  `ports/<ゲーム名>/` フォルダにインストールされます。
- ログはkitフォルダの `volky3ds.log` です。

### Volkyport
![Volkyport メインメニュー](volkyport-menu.png)
- VolkyportはPortsの下にあります。D-padでゲーム一覧を見て、Aで開き、
  ゲームをダウンロード/インストールします。インストール済みゲームは
  Portsメニューから起動します。
- メインメニューのVOLKYQ4OS画面：QRコード付きのダウンロードと
  サポートリンク。
- Options > Updateでプログラムを更新します。アンインストールは
  インストールが作ったファイルだけを消し、自分のファイルには触れません。
- ゲームはSD2カードにインストールされ、プログラムはSD1にあります。

---

## 한국어

카드 한 장에 네 개의 시스템: **dArkOS + AmberELEC + ROCKNIX +
Batocera**. 시스템 전환, 백업/복원, SD1 이미지 만들기는
**VOLKYQ4OS** 메뉴(Tools 아래)에서 합니다. Volkyport는 SD1에
미리 설치되어 있습니다. 게임은 SD2 카드에 넣으세요.

### 한국어 — v2 개선 사항

- **카드 간 통합 목록:** Ports와 다른 모든 시스템에서 SD1/SD2/SD3의 게임이 각 폴더에 카드 라벨과 함께 표시되고, 들어 있는 카드에서 실행됩니다.
- **카드 제거 시 정리:** SD2/SD3를 제거하면 그 카드의 게임이 목록에서 사라지고, 다시 꽂으면 돌아옵니다.
- **모든 OS에서 SD1 마운트:** SD2가 꽂혀 있어도 모든 OS에서 Ports는 SD1에서 옵니다. ROCKNIX 부팅 시 Ports/BIOS 마운트 경합을 수정했습니다.
- **Volkyport 카드 선택:** 설치할 때 SD1/SD2/SD3를 선택할 수 있으며, Volkyport는 세 카드의 port를 모두 보고 제거할 수 있습니다.
- **AmberELEC:** 130개 시스템 일치, SD3 지원, 부팅 시 Tools 프로그램이 사라지는 문제의 영구 수정, 부팅 소리를 4분의 1로 줄이고 Select+Start를 수정했습니다.
- **ROCKNIX:** 132개 시스템, 누락된 폴더, DOS/MSX 및 BIOS 마운트 수정, Select+Start 수정.
- **Batocera:** 218개 시스템 스캔, 누락된 RetroArch 코어, DOS 수정, Select+Start 수정.
- **dArkOS:** 재시작 후 SD3가 사라지는 문제와 ES에서 D-pad가 두 칸씩 움직이는 문제를 영구 수정했습니다.
- **긴 게임 이름:** 3초 후 스크롤되어 전체 이름을 읽을 수 있습니다.
- **Volky3DS:** 로그, seeddb 지원, 노란 화면 수정이 추가되었습니다. Nintendo 키와 컴파일된 게임은 이미지에 포함되지 않습니다.
- **Zstd 이미지 만들기:** 7z 대신 Zstd를 사용하며, FAT32에 맞는 1.9 GB 파트, 체크섬, 내부 크기 검증을 제공합니다. 기기에서 SD2 또는 SD3로 이미지를 만드는 데 검증 포함 약 **77-78분**이 걸리며, 7z의 약 **180분**보다 짧습니다.
- **더 강한 정리:** 새 machine-id를 사용하고, Wi-Fi, Tailscale, SSH 데이터, Wine 프리픽스, 개인 세이브, 시험 파일은 이미지에 넣지 않습니다.
- **ROCKNIX 전원 참고:** 종료 후 전원이 켜지지 않으면 Power를 10초간 누르고 있다가 놓고, 다시 3초간 누르세요.

Syberia는 이미지에 포함되어 있지 않으며, Volkyport에 별도로 공개되었습니다.

### 한국어 — v2.1 수정 사항

- **dArkOS SD3 Ports:** SD3가 꽂혀 있을 때 부팅 시 Ports 폴더가 사라지는 문제를 영구 수정했습니다. 두 동기화 서비스의 충돌을 제거했고, 이제 하나의 동기화가 ES 전에 실행됩니다.
- **Volky3DS B 버튼:** 게임 목록에서 B를 눌러도 프로그램이 닫히지 않습니다. 카드 선택 화면에서는 B가 게임 목록으로 돌아가고, Start+Select로 종료합니다. 수정은 4개 OS 모두에 적용되었습니다.

### 한국어 — v2.2 수정 사항

- **SD2/SD3 카드 인식:** 카드는 슬롯으로 식별됩니다. 빈 카드 리더기는 더 이상 SD3가 꽂힌 것으로 취급되지 않습니다.
- **AmberELEC FAT32:** SD2 슬롯에 FAT32 카드가 있어도 AmberELEC가 종료되지 않고 부팅됩니다.
- **Batocera:** 부팅 시 카드 이중 스캔과 충전 LED가 켜지지 않는 문제를 수정했습니다.
- **메뉴:** 하위 메뉴는 **뒤로**로 표시되며 한 단계씩 이전 메뉴로 돌아갑니다. 커서는 잠긴(흐린) 행에 가지 않습니다.
- **Zstd 이미지 만들기는 dArkOS에서만:** 다른 3개 시스템에서는 Z 행이 흐리게 표시됩니다. 대상은 SD2 또는 SD3이며 최소 16GB 여유가 필요합니다.

### 설치
1. v2.2 파트 7개를 모두 다운로드하세요:
   `volkyq4os-sd1-32gb.img.zst.001` ... `.007`
   (https://github.com/Volkybaba/VOLKYQ4OS/releases/tag/v2.2).
   모두 같은 폴더에 있어야 합니다.
2. 첫 번째 파트(`.001`)를 7-Zip(24.01 이상)으로 여세요.
   파트가 순서대로 읽힙니다. `volkyq4os-sd1-32gb.img`
   (정확히 32,000,000,000바이트)가 나옵니다.
   7-Zip으로 열리지 않으면 zstd 도구를 사용하세요:
   https://github.com/meta/zstd/releases/tag/v1.6.0
3. Rufus나 balenaEtcher로 `.img`를 32GB 이상 SD 카드에 쓰세요.
   **카드의 모든 내용이 지워집니다.**
4. 쓴 뒤 Windows가 인식하지 못하는 파티션을 포맷하라고 반복해서
   묻습니다. **모두 취소하세요.** 하나라도 승인하면 그 파티션이
   삭제되어 카드가 부팅되지 않습니다.
5. 카드를 RG353P/V/M의 SD1 슬롯에 넣고, 첫 부팅 때는 두 번째
   슬롯을 비워 둔 채 충전기를 연결하고 전원을 켜세요.
   **첫 부팅은 dArkOS입니다:** EASYROMS 확장 중이라는 메시지가
   뜨고 게임 공간이 카드의 나머지 전체로 늘어납니다. 끝날 때까지
   전원을 끄거나 리셋하지 마세요. 시스템 전환: Tools > VOLKYQ4OS.

파트 수: 7 (.001-.006 각 1,992,294,400바이트,
.007 877,993,712바이트). 구 v1은 같은 페이지의
Releases에 남아 있습니다.

### 참고
- RG353P/V/M 전용입니다. RG353VS와 RG353PS(1GB, Linux 전용)는
  지원되지 않습니다.
- 이미지에는 게임, 백업, 개인 파일이 들어 있지 않습니다.
- 32GB보다 큰 카드에서는 남은 공간이 첫 dArkOS 부팅 때
  EASYROMS에 추가됩니다(128GB 카드에서 약 95GB 게임 공간).
- 시스템 버전: dArkOS v11172026(2026년 11월 17일),
  AmberELEC 프리릴리스(2026년 12월 7일 빌드),
  ROCKNIX 20261202(2026년 12월 2일), Batocera 44
  (2026년 11월 15일).
- **시스템을 업데이트하지 마세요.** 이후 업데이트는 쿼드부트
  구성을 깨뜨립니다. 그래서 업데이트가 꺼져 있습니다.
- **ROCKNIX가 종료 후 전원 버튼으로 켜지지 않으면:** 전원 버튼을
  10초간 누르고 있다가 놓고, 다시 3초간 누르세요.

### VOLKYQ4OS 메뉴
- Tools > VOLKYQ4OS. D-pad로 선택하고 **Start로 확인**합니다.
  A 버튼은 확인이 아닙니다.
- 메인 메뉴에서 실행 중인 시스템은 선택할 수 없습니다(흐리게 표시).
  다른 시스템을 고르고 Start를 누르면 그 시스템으로 다시 시작합니다.
- B = 백업, R = 복원, I = SD1 이미지, X = 종료.
  메뉴를 닫는 것은 종료뿐입니다.
- 확인 화면은 취소/아니요에서 열리므로 실수로 확인되지 않습니다.
  좌/우로 바꾸고 Start로 확인합니다.
- Start+Select는 긴급 종료: 메뉴가 멈추면 EmulationStation으로
  돌아갑니다.
- 백업: SD1/SD2/SD3를 따로, 마지막 백업과 여유/전체 공간을 보여줍니다.
  카드가 없으면 흐리게 표시되고 선택할 수 없습니다. 여유가 2GB보다
  적으면 백업이 시작되지 않습니다. 최신 백업과 그 전 백업이 보관됩니다.
- SD1 이미지: 32/64/128/256/512GB. M = USB 연결, U = USB 해제,
  F = 포맷, Z = zstd 이미지 만들기(dArkOS에서만. 다른 시스템에서는
  흐리게 표시). Z는 대상 카드를 묻습니다: SD2 또는 SD3, 최소 16GB
  여유가 필요합니다. F와 크기 선택은 먼저 SD인지 USB인지 묻습니다:
  SD = 카드에 직접 쓰기, USB = exFAT + .img 복사.
  대상은 선택한/꽂힌 카드/USB뿐이며 SD1은 건드리지 않습니다.
- 프로그램은 SD1에 있고 4개 시스템에서 같습니다. ROM 카드를 바꿔도
  Tools는 바뀌지 않습니다.

### Volky3DS
![Volky3DS 메뉴](volky3ds-menu.png)
- Tools > Volky3DS. 3DS 게임(.cia/.3ds/.cci)을 kit 폴더에 넣으세요:
  `ports/volky3ds/` (SD1의 `volky-tools/device-kit/`).
- `aes_keys.txt`와 `seeddb.bin`이 kit 폴더에 있어야 합니다. 이미지와
  패키지에는 없으니 직접 넣으세요. seeddb:
  https://github.com/ihaveamac/3DS-rom-tools/raw/master/seeddb/seeddb.bin
- 메뉴에서 게임과 설치할 카드를 고르고 Start로 컴파일을 시작하세요.
  컴파일은 기기에서 이루어지며 오래 걸립니다. 충전기를 연결하세요.
  결과는 선택한 카드의 `ports/<게임 이름>/` 폴더에 설치됩니다.
- 로그는 kit 폴더의 `volky3ds.log`에 있습니다.

### Volkyport
![Volkyport 메인 메뉴](volkyport-menu.png)
- Volkyport는 Ports 아래에 있습니다. D-pad로 게임 목록을 보고 A로 열어
  게임을 다운로드/설치하세요. 설치된 게임은 Ports 메뉴에서 시작합니다.
- 메인 메뉴의 VOLKYQ4OS 화면: QR 코드가 있는 다운로드 및 후원 링크.
- Options > Update가 프로그램을 업데이트합니다. 제거는 설치가 만든
  파일만 지우며, 본인 파일은 건드리지 않습니다.
- 게임은 SD2 카드에 설치되고, 프로그램은 SD1에 있습니다.

---

## Destek / Support / Apoyo / Suporte / 支持 / サポート / 지원
- Ko-fi: https://ko-fi.com/volkytolky
- Buy Me a Coffee: https://buymeacoffee.com/volkybaba
- Patreon: https://patreon.com/volkytolky
- YouTube: https://youtube.com/@Volkybaba
