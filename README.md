# VOLKYQ4OS v1 — RG353P/V/M Quad-Boot SD1 İmgesi (32GB)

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
- SD1 imgesi: 32/64/128/256/512GB. İmge SD3'e yazılır, SD3 yoksa
  boyutlar seçilemez. M = USB bağla, U = USB çıkar, F = Format,
  Z = 7z bölme. F ve boyut seçimi önce SD mi USB mi diye sorar:
  SD = doğrudan karta yazılır, USB = exFAT + .img kopyası.
  Hedef yalnız takılı kart/USB'dir, SD1/SD2'ye dokunulmaz.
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

---

## Português (Brasil)

Quatro sistemas em um cartão: **dArkOS + AmberELEC + ROCKNIX +
Batocera**. A troca de sistema, backup/restauração e criação de
imagem SD1 estão no menu **VOLKYQ4OS** (em Tools). O Volkyport
vem instalado no SD1; os jogos vão no cartão SD2.

### Instalação
1. Baixe todas as partes: `volkyq4os-32gb.img.7z.001`,
   `.002`, ... Todas na mesma pasta.
2. Extraia a primeira parte (`.001`) com o 7-Zip.
   Você obtém `volkyq4os-32gb.img` (exatamente 32.000.000.000 bytes).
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

SHA256 (.img): `204db14485db624119cf98dd6dff0a45ff2f94ed8d5dc5798278e2822f78846c`
Número de partes: 6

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

---

## 中文

一张卡，四个系统：**dArkOS + AmberELEC + ROCKNIX + Batocera**。
系统切换、备份/恢复和 SD1 镜像制作都在 **VOLKYQ4OS** 菜单中
（位于 Tools 下）。Volkyport 已预装在 SD1 上；游戏请放在 SD2 卡上。

### 安装
1. 下载全部 6 个分卷：`volkyq4os-32gb.img.7z.001`、`.002` 等，
   全部放在同一个文件夹里。
2. 用 7-Zip 解压第一个分卷（`.001`）。
   得到 `volkyq4os-32gb.img`（正好 32,000,000,000 字节）。
3. 用 Rufus 或 balenaEtcher 把 `.img` 写入至少 32GB 的 SD 卡。
   **卡上所有内容都会被清除。**
4. 写入后，Windows 会反复提示格式化它不认识的分区。
   **每个提示都点取消。** 只要确认一个，该分区就会被删除，
   卡将无法启动。
5. 把卡插入 RG353P/V/M 的 SD1 卡槽，首次启动时第二卡槽保持
   空置，插上充电器并开机。**首次启动是 dArkOS：** 屏幕会显示
   EASYROMS 正在扩展，游戏空间会扩大到卡的剩余容量。
   完成前不要关机或重置。切换系统：Tools > VOLKYQ4OS。

SHA256 (.img)：`204db14485db624119cf98dd6dff0a45ff2f94ed8d5dc5798278e2822f78846c`
分卷数：6（各分卷大小与 SHA256 见上方表格）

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

---

## 日本語

1枚のカードに4つのシステム：**dArkOS + AmberELEC + ROCKNIX +
Batocera**。システムの切り替え、バックアップ/復元、SD1イメージの
作成は **VOLKYQ4OS** メニュー（Tools 内）で行います。
Volkyport は SD1 にインストール済みです。ゲームは SD2 カードに
入れてください。

### インストール
1. 全6パートをダウンロードします：
   `volkyq4os-32gb.img.7z.001`、`.002` など。
   すべて同じフォルダーに置いてください。
2. 最初のパート（`.001`）を 7-Zip で展開します。
   `volkyq4os-32gb.img`（ちょうど 32,000,000,000 バイト）が
   得られます。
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

SHA256 (.img)：`204db14485db624119cf98dd6dff0a45ff2f94ed8d5dc5798278e2822f78846c`
パート数：6（各パートのサイズと SHA256 は上の表を参照）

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

---

## 한국어

카드 한 장에 네 개의 시스템: **dArkOS + AmberELEC + ROCKNIX +
Batocera**. 시스템 전환, 백업/복원, SD1 이미지 만들기는
**VOLKYQ4OS** 메뉴(Tools 아래)에서 합니다. Volkyport는 SD1에
미리 설치되어 있습니다. 게임은 SD2 카드에 넣으세요.

### 설치
1. 6개 파트를 모두 다운로드하세요:
   `volkyq4os-32gb.img.7z.001`, `.002` 등.
   모두 같은 폴더에 있어야 합니다.
2. 첫 번째 파트(`.001`)를 7-Zip으로 압축 해제하세요.
   `volkyq4os-32gb.img`(정확히 32,000,000,000바이트)가 나옵니다.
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

SHA256 (.img): `204db14485db624119cf98dd6dff0a45ff2f94ed8d5dc5798278e2822f78846c`
파트 수: 6 (각 파트 크기와 SHA256은 위 표 참조)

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

---

## Destek / Support / Apoyo / Suporte / 支持 / サポート / 지원
- Ko-fi: https://ko-fi.com/volkytolky
- Buy Me a Coffee: https://buymeacoffee.com/volkybaba
- Patreon: https://patreon.com/volkytolky
- YouTube: https://youtube.com/@Volkybaba
