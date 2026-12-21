# VOLKYQ4OS v1 — RG353P/V/M Quad-Boot SD1 İmgesi (32GB)

## Türkçe

Tek kartta 4 sistem: **dArkOS + AmberELEC + ROCKNIX + Batocera**.
Sistem seçimi, yedek alma/geri yükleme ve SD1 imgesi oluşturma
**VOLKYQ4OS** menüsünden yapılır (Tools altında).
Volkyport programı SD1'de hazır gelir; oyunlar SD2 kartına konur.

### Kurulum
1. Bütün parçaları indir: `volkyq4os-32gb.img.7z.001`, `.002`, ...
   Hepsi aynı klasörde olmalı.
2. İlk parçaya (`.001`) sağ tıklayıp 7-Zip ile çıkart.
   Çıkan dosya: `volkyq4os-32gb.img` (tam 32.000.000.000 bayt).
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

SHA256 (.img): `204db14485db624119cf98dd6dff0a45ff2f94ed8d5dc5798278e2822f78846c`
Parça sayısı: 6

| Dosya / File / Archivo | Boyut (bayt) | SHA256 |
|---|---|---|
| volkyq4os-32gb.img.7z.001 | 1992294400 | 2be4e1182c0b01d0d1403fcc743d91c44617032cb08e26d806628a8b3a768712 |
| volkyq4os-32gb.img.7z.002 | 1992294400 | 7d74dae5c7de034cd9ad5c76814def15c231517fb05256d593fddd80f0441117 |
| volkyq4os-32gb.img.7z.003 | 1992294400 | 25338e17662b91a067d8eee6ce12fd63cf834e6b4a92ae718fbd785e4938bf41 |
| volkyq4os-32gb.img.7z.004 | 1992294400 | fd428dc1e4fb63cf31d7409e117db979efcacfc98323e764bac9868414d8b9b9 |
| volkyq4os-32gb.img.7z.005 | 1992294400 | 9e168946a64a6c54afb008e3118c9ffaa4deb695388fce2f944aa739d597dd39 |
| volkyq4os-32gb.img.7z.006 | 1253355611 | cd79ce005cff69c5c269c2de6435a7a6c7c0f70d80d8915fd3a62d88b9b2098e |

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

---

## English

Four systems on one card: **dArkOS + AmberELEC + ROCKNIX + Batocera**.
OS switching, backup/restore and SD1 image creation live in the
**VOLKYQ4OS** menu (under Tools). Volkyport comes preinstalled on
SD1; put your games on the SD2 card.

### Install
1. Download all parts: `volkyq4os-32gb.img.7z.001`, `.002`, ...
   Keep them in the same folder.
2. Extract the first part (`.001`) with 7-Zip.
   You get `volkyq4os-32gb.img` (exactly 32,000,000,000 bytes).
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

SHA256 (.img): `204db14485db624119cf98dd6dff0a45ff2f94ed8d5dc5798278e2822f78846c`
Number of parts: 6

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

---

## Español

Cuatro sistemas en una tarjeta: **dArkOS + AmberELEC + ROCKNIX +
Batocera**. El cambio de sistema, la copia de seguridad/restauración
y la creación de imagen SD1 están en el menú **VOLKYQ4OS**
(en Tools). Volkyport viene instalado en SD1; los juegos van en la
tarjeta SD2.

### Instalación
1. Descarga todas las partes: `volkyq4os-32gb.img.7z.001`,
   `.002`, ... Todas en la misma carpeta.
2. Extrae la primera parte (`.001`) con 7-Zip.
   Obtienes `volkyq4os-32gb.img` (exactamente 32.000.000.000 bytes).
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

SHA256 (.img): `204db14485db624119cf98dd6dff0a45ff2f94ed8d5dc5798278e2822f78846c`
Número de partes: 6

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
