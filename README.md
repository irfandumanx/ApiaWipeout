# ApiaWipeout

*Bir tek Asuman eksik!*

ApiaWipeout, *Wipeout* televizyon yarışmasından esinlenen bir Minecraft Java Edition parkur eklentisidir. Oyuncular hareketli engelleri aşarak bitişe ulaşmaya çalışır. Eklenti bitirme sürelerini kaydeder, oyuncuları sıralar ve dereceye göre ödül verir.

## Parkur kurma

Yönetim komutlarını kullanmak için `wipeout.admin` izni gerekir.

1. Oyuncuların döneceği ana noktaya gidin ve `/wipeout baselocation set` komutunu çalıştırın.
2. `/wipeout selector` ile seçiciyi alın. Bölgenin bir köşesindeki bloğa sol tıklayın, karşı köşedeki bloğa sağ tıklayın.
3. Başlangıç bariyerini `/wipeout set startline`, bitiş alanını `/wipeout set finish` ile tanımlayın. Her bölge için köşeleri yeniden seçin.
4. [Parkur bölgeleri](#parkur-bölgeleri) bölümündeki komutlarla engelleri ve su alanlarını tanımlayın.
5. `/wipeout showregion` ile kayıtlı bölgelerin köşelerini altın blok işaretleriyle kontrol edin. `/wipeout start` oyunu hemen başlatır, `/wipeout starttimer` geri sayım başlatır.

## Parkur bölgeleri

### Startline · Başlangıç çizgisi

`/wipeout set startline` seçilen blokları başlangıç bariyeri olarak kaydeder. Yarış başladığında bloklar kalkar ve parkur açılır.

![Oyun başladığında parkurun önündeki başlangıç bariyerinin açılması](docs/media/startline.gif)

### DownUp · Alçalıp yükselen platform

`/wipeout set downup` bölgedeki blokları üstten alta doğru katman katman kaldırır, ardından alttan üste doğru geri getirir. `config.yml` içindeki `animation` bölümünde `down_speed` ve `up_speed` katman geçişlerini, `wait_down_time` ve `wait_up_time` ise iki hareketin başlangıcındaki beklemeyi belirler. Örneğin `down_speed: 5` ve `wait_down_time: 6` ile ilk katman 30 tick sonra kalkar.

| DownUp platformları | Farklı animasyon ayarlarıyla DownUp |
| --- | --- |
| ![Suyun üstünde alçalıp yükselen DownUp platformları](docs/media/downup.gif) | ![DownUp platformlarında farklı hareket hızı örneği](docs/media/downup-ayarli.gif) |

### Fall · Düşen bloklar

`/wipeout set fall` ile kaydedilen bir bloğa basıldığında blok düşer ve yeniden oluşur. `fall_block_speed` basıştan düşmeye, `fall_block_replace` düşüşten sonra bloğun geri gelmesine kadar geçen süreyi belirler.

Kum kullanacaksanız önce altına destek blokları koyup kumu yerleştirin. Bölgeyi `fall` olarak kaydettikten sonra destekleri kırabilirsiniz.

| Düşen platform | Kumla kurulum |
| --- | --- |
| ![Oyuncunun ayağının altından düşüp geri gelen Fall blokları](docs/media/fall.gif) | ![Fall bölgesinde kum bloklarının kullanılması](docs/media/fall-kum.gif) |

### Yumruk duvarı · Yapışkan pistonlar

Seçici elinizdeyken `Shift` + sağ tık ile piston moduna geçin. Bir yapışkan pistona sol tıklayarak onu parkura ekleyin, sağ tıklayarak kaydını kaldırın. `piston_extension_chance` pistonun blok itme olasılığını yüzde olarak, `piston_extension_time` ve `piston_retract_time` ise çalışma aralığını ve geri çekilme gecikmesini tick olarak ayarlar.

![Yapışkan pistonların duvardan blokları dışarı itmesi](docs/media/piston.gif)

### Flow · Su akışı

`/wipeout set flow` belirli aralıklarla su akıtan bir bölge oluşturur. İlk akışın gecikmesini `water_flow_start_time`, suyun çekilme süresini `water_pull_time`, yeni akışın aralığını `water_reflow_time` belirler.

![Flow engelinde parkura su akması ve suyun geri çekilmesi](docs/media/flow.gif)

### Throw · Fırlatma alanı

`/wipeout set throw <güç>` bölgeye giren oyuncuyu yukarı fırlatır. Gücü tam sayı olarak girin. Örneğin `/wipeout set throw 8` kullanabilirsiniz. Fırlatma sırasında uygulanan körlüğü kapatmak için `config.yml` dosyasında `get_blind_when_jumping: false` ayarlayın.

![Throw bölgesinin oyuncuyu havaya fırlatması](docs/media/throw.gif)

### OneTap · Kaybolup gelen bloklar

`/wipeout set onetap` seçilen blokları belirli aralıklarla kaldırıp yeniden oluşturur. Tek blok veya birden çok blok seçebilirsiniz. Döngü aralığı `onetap_block_remove` ile, blokların geri gelme gecikmesi `onetap_block_replace` ile ayarlanır.

![OneTap engelindeki blokların kaybolup yeniden oluşması](docs/media/onetap.gif)

### Water · Ana konum ve kontrol noktası

- **Ana konuma dönüş.** Su bölgesini seçip `/wipeout set water` çalıştırın. Oyuncu suya düşerse daha önce `/wipeout baselocation set` ile kaydettiğiniz yere döner.
- **Kontrol noktasına dönüş.** Oyuncunun döneceği yerde `/wipeout checkpoint create orta` çalıştırın. Ardından su bölgesini seçip `/wipeout set water orta` komutuyla bu noktaya bağlayın.

| Ana konuma dönüş | Kontrol noktasına dönüş |
| --- | --- |
| ![Suya düşen oyuncunun ana konuma ışınlanması](docs/media/water.gif) | ![Suya düşen oyuncunun seçili kontrol noktasına ışınlanması](docs/media/water-checkpoint.gif) |

### Ramp · Hareketli platform

`/wipeout set ramp <yön> <mesafe>` platformu belirtilen yönde blok cinsinden mesafe kadar hareket ettirip geri döndürür. Yön için `NORTH`, `SOUTH`, `EAST` veya `WEST` kullanın. Örneğin `/wipeout set ramp NORTH 4` platformu dört blok kuzeye götürür. Hareket hızı `ramp_move_speed`, yön değiştirmeden önceki bekleme `ramp_wait_time` ile ayarlanır.

![Ramp platformunun yatay olarak ileri geri hareket etmesi](docs/media/ramp.gif)

### Rotrod · Döner engel

`/wipeout set rotrod <malzeme> <boyut> <yarıçap> <yön>` oyuncuya çarptığında onu iten döner bir kol oluşturur. Boyut koldaki blok sayısını belirler. Dönüş yönü için `+` veya `-` kullanın. Örneğin `/wipeout set rotrod STONE 5 2 +` komutu beş taş bloklu bir kol oluşturur. Dönüş aralığı `rotrod_rotate_speed` ile ayarlanır. Bu engel için Paper önerilir.

![Rotrod kolunun merkez etrafında dönmesi](docs/media/rotrod.gif)

### Finish · Bitiş çizgisi

`/wipeout set finish` bitiş alanını işaretler. Oyuncu bu alana ulaştığında eklenti süresini ve derecesini kaydeder, ödülünü verir ve ana dönüş noktası ayarlanmışsa oyuncuyu oraya ışınlar.

![Bitiş çizgisini geçen oyuncunun parkuru tamamlaması](docs/media/finish.gif)

## Yönetim komutları

| Komut | İşlev |
| --- | --- |
| `/wipeout help` | Oyun içi yardım mesajlarını gösterir. |
| `/wipeout reload` | Eklentinin yapılandırma ve mesaj dosyalarını yeniden yükler. |
| `/wipeout selector` | Parkur seçicisini envantere verir. |
| `/wipeout set <tür> [parametreler]` | Seçilen bölgeye parkur işlevi atar. |
| `/wipeout delete` | Seçili bölgenin parkur işlevini kaldırır. |
| `/wipeout showregion` | Kayıtlı bölgelerin köşelerini altın blok olarak gösterir. |
| `/wipeout checkpoint create <ad>` / `/wipeout checkpoint delete <ad>` | Bulunduğunuz konumda bir kontrol noktası oluşturur veya adı verilen noktayı siler. |
| `/wipeout baselocation set` / `/wipeout baselocation delete` | Ana dönüş noktasını bulunduğunuz konuma ayarlar veya kaldırır. |
| `/wipeout hologram create` / `/wipeout hologram delete` | Bulunduğunuz konumda sonuç hologramını oluşturur veya mevcut hologramı kaldırır. |
| `/wipeout start` / `/wipeout stop` | Oyunu hemen başlatır veya bitirir. |
| `/wipeout starttimer` / `/wipeout stoptimer` | Başlangıç geri sayımını başlatır veya iptal eder. |

## Yapılandırma

Eklenti ayarları `plugins/ApiaWipeout/config.yml`, oyun içi metinler ve hologram ayarları `plugins/ApiaWipeout/messages.yml` dosyasındadır. Kaynakta varsayılan dosyalar `Core/src/main/resources/` altında bulunur.

- **Engeller.** `animation` bölümündeki süreler tick cinsindendir. Sunucu 20 TPS'de çalışırken 20 tick bir saniyedir. Engeller oyun başladığında çalışmaya başlar. Aynı anda hareket eden blok sayısı parkurun sunucuya yükünü etkiler.
- **Suya düşme hakkı.** `limited_fall_count` oyuncunun ana konuma gönderilmeden önce kontrol noktasına kaç kez dönebileceğini belirler. Varsayılan sınır üç düşüştür. Sınırı kaldırmak için `0` yazın.

### Dereceye göre ödüller

`config.yml` içindeki `prizes` bölümünde her dereceye ayrı ödül tanımlayabilirsiniz. Aşağıdaki dağılımda ilk beşe özel ödül, altıncı ve sonraki oyunculara `default` ödülü verilir. Altıncı ya da yedinciye ayrı ödül vermek için `'6'` veya `'7'` anahtarı ekleyin. Dördüncü ve beşinciye `default` ödülü vermek için `'4'` ve `'5'` bölümlerini kaldırın.

Birincilik ödülü 300.000 oyun parası ve Koruma IV, Kırılmazlık III büyülerine sahip dört parçalık elmas settir. Örnekteki `eco give` komutunu ve büyü, ad ve açıklama alan `give` komutunu sunucunuzun sağlaması gerekir.

```yaml
can_take_prize_again: true

prizes:
  '1':
    - 'title;&aParkuru bitirdin!;&f300.000 ve elmas set'
    - 'actionbar;&aBirincilik ödülü'
    - 'broadcast;&e%player% &fyarışı %rank%. sırada tamamladı.'
    - 'message;&aDerecen &f%rank%.'
    - 'command;eco give %player% 300000'
    - 'command;give %player% diamond_helmet 1 name:&bP4_Kask lore:&7Wipeout_birincilik_ödülü protect:4 unbreaking:3'
    - 'command;give %player% diamond_chestplate 1 name:&bP4_Zırh lore:&7Wipeout_birincilik_ödülü protect:4 unbreaking:3'
    - 'command;give %player% diamond_leggings 1 name:&bP4_Pantolon lore:&7Wipeout_birincilik_ödülü protect:4 unbreaking:3'
    - 'command;give %player% diamond_boots 1 name:&bP4_Bot lore:&7Wipeout_birincilik_ödülü protect:4 unbreaking:3'
  '2':
    - 'title;&aParkuru bitirdin!;&f300.000'
    - 'broadcast;&e%player% &fyarışı %rank%. sırada tamamladı.'
    - 'message;&aDerecen &f%rank%.'
    - 'command;eco give %player% 300000'
  '3':
    - 'title;&aParkuru bitirdin!;&f250.000'
    - 'broadcast;&e%player% &fyarışı %rank%. sırada tamamladı.'
    - 'message;&aDerecen &f%rank%.'
    - 'command;eco give %player% 250000'
  '4':
    - 'title;&aParkuru bitirdin!;&f200.000'
    - 'broadcast;&e%player% &fyarışı %rank%. sırada tamamladı.'
    - 'message;&aDerecen &f%rank%.'
    - 'command;eco give %player% 200000'
  '5':
    - 'title;&aParkuru bitirdin!;&f150.000'
    - 'broadcast;&e%player% &fyarışı %rank%. sırada tamamladı.'
    - 'message;&aDerecen &f%rank%.'
    - 'command;eco give %player% 150000'
  default:
    - 'title;&aParkuru bitirdin!;&f50.000'
    - 'broadcast;&e%player% &fyarışı %rank%. sırada tamamladı.'
    - 'message;&aDerecen &f%rank%.'
    - 'command;eco give %player% 50000'
```

Her ödül satırı bir işlemle başlar. `title` ekran başlığı ve alt başlığı, `actionbar` aksiyon çubuğunu, `broadcast` sunucu duyurusunu, `message` oyuncuya özel mesajı gösterir. `command` satırında komutu başında `/` olmadan yazın. Eklenti komutu konsoldan çalıştırır. `%player%` oyuncu adıyla, bildirimlerdeki `%rank%` bitirme sırasıyla değiştirilir.

Oyuncu ilk bitirişte hangi dereceyi almış olursa olsun, `can_take_prize_again: true` ile aynı turdaki sonraki bitirişlerinde `default` ödülünü alır. Ayar `false` olduğunda ödül yalnızca ilk bitirişte verilir.

### Otomatik başlatma

`config.yml` içindeki `wipeout_dates` bölümünde birden çok etkinlik saati tanımlayabilirsiniz. Her kayıt için ayrı bir ad, gün, saat, dakika ve başlatma türü yazın. Zamanlama sunucunun Java saat dilimini kullanır.

```yaml
wipeout_dates:
  enabled: true
  carsamba:
    day: WEDNESDAY
    hour: 0
    minute: 0
    type: start
  hafta-ici:
    day: WEEKDAY
    hour: 9
    minute: 20
    type: start
  hafta-sonu:
    day: WEEKEND
    hour: 15
    minute: 30
    type: start
  her-gun:
    day: EVERYDAY
    hour: 19
    minute: 0
    type: starttimer
```

- **Gün ve saat.** `day` için `MONDAY` ile `SUNDAY` arasındaki İngilizce gün adlarından birini ya da `WEEKDAY`, `WEEKEND`, `EVERYDAY` değerlerinden birini kullanın. `hour` alanı 0–23, `minute` alanı 0–59 aralığındadır.
- **Başlatma türü.** `start` oyunu belirlenen saatte açar. `starttimer` o saatte geri sayımı başlatır. Oyun `wipeout_command_start_time` kadar saniye sonra açılır. Geri sayım, ayarlanan saniyelerde ekran başlığı, aksiyon çubuğu ve genel duyuru gösterebilir.
- **Süre ve duyurular.** `wipeout_start_time_notification` başlangıç, `wipeout_stop_time_notification` bitiş duyurularının ne kadar süre kala gösterileceğini saniye olarak belirler. `wipeout_game_time` oyun süresini dakika olarak ayarlar.

![Çarşamba saat 00.00 için otomatik başlatma ayarı ve sunucu konsolundaki başlangıç kaydı](docs/media/otomatik-baslatma.png)

Otomatik başlatmayı kapatmak için `wipeout_dates` altında `enabled: false` kullanın.

### Tıklanabilir sonuç hologramı

Hologram entegrasyonu HolographicDisplays 2.4.0 API'sini hedefler. `/wipeout hologram create` ile oluşturulan hologram, bitiren oyuncuların sırasını, adını ve süresini gösterir. Oyuncular sağ tıkla sonraki, `Shift` + sağ tıkla önceki sayfaya geçer. Her oyuncunun baktığı sayfa ayrı tutulur.

![Oyuncunun tıklayarak sonuç hologramının sayfaları arasında geçmesi](docs/media/hologram-sayfa-1.gif)

![Oyun içinde sonuç hologramının ikinci gösterimi](docs/media/hologram-sayfa-2.gif)

`messages.yml` içindeki `messages` bölümünde `wipeout_hologram_page` ile sayfa sayısını, `wipeout_hologram_player_limit` ile sayfa başına oyuncu limitini belirleyebilirsiniz. `wipeout_hologram_format` her sıranın görünümünü ayarlar. `%rank%` dereceyi, `%player%` oyuncu adını, `%player_time%` bitirme süresini gösterir.

```yaml
messages:
  wipeout_hologram_page: 3
  wipeout_hologram_player_limit: 5
  wipeout_hologram_format: '&3%rank%. &b%player% &7- &e%player_time%'
  waiting_player: '&8Bekleniyor'
```

Boş sıralardaki **Bekleniyor** satırlarını gizlemek için aynı bölümde `waiting_player: ''` kullanın.

| `waiting_player: '&8Bekleniyor'` | `waiting_player: ''` |
| --- | --- |
| ![Sonuç hologramında boş sıralar Bekleniyor olarak görünüyor](docs/media/hologram-bekleniyor.png) | ![Boş sıralar gizlendiğinde yalnızca yarışı bitiren oyuncu görünüyor](docs/media/hologram-bos-siralar-gizli.png) |
