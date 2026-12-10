# Yol Haritası

Her aşama bir öncekinin üzerine kurulur. Bir aşama, **kabul kriterlerinin tamamı** sağlanmadan bitmiş sayılmaz.
Testler yan hesapta, kendi açtığın test sunucusunda yapılır.

## Aşama 0 — İskelet ✅ (v0.1.0)
- [x] Git deposu + GitHub deposu (başta private açıldı, şimdi public) (bkz. `GIT_WORKFLOW.md`), dokümanlar ilk commit olarak push'lanmış.
- [x] Cargo workspace, crate'ler boş ama derleniyor; `cargo clippy --all-targets -- -D warnings` temiz.
- [x] Tüm crate'lerde lisans bilgisi (şimdi `license = "MIT"`) ve `publish = false`.
- [x] tracing → dosyaya log (`~/.local/state/digcord/digcord.log.YYYY-MM-DD`), token maskeleme.
- [x] ratatui iskeleti: boş üç panel, `q` ile çıkış, panic'te terminal geri yükleniyor.
- [x] CI: fmt + clippy + test (GitHub Actions).

**Kabul:** `cargo run` boş arayüzü açıyor, çıkış ve panic sonrası terminal bozulmuyor;
GitHub deposu oluşturulmuş, CI yeşil, `v0.1.0` etiketi atılmış.

## Aşama 1 — Gateway + giriş ⏳ (kod tamam, canlı kabul testi bekliyor)
- [x] Token giriş ekranı + keyring'e kaydetme/okuma.
- [x] Gateway: zlib-stream, Hello, Identify, heartbeat (op 40), READY ayrıştırma.
- [x] Resume + yeniden bağlanma + close kodu tablosu (sahte yerel gateway ile uçtan uca test).
- [x] Gerçek gateway verisinden kaydedilmiş (anonimleştirilmiş) örneklerle ayrıştırma testleri.

**Kabul:** Giriş yapılıyor, READY'den sunucu ve kanal sayısı durum çubuğunda görünüyor;
ağ kesilip gelince otomatik resume oluyor.
- [ ] Canlı test (yan hesap) — kullanıcı isteğiyle ertelendi (2026-11-09). Öncesinde
  PROTOCOL_NOTES §3.1'deki "bilinen farklar" için karar verilecek.

## Aşama 2 — Okuma ⏳ (kod tamam, canlı kabul testi bekliyor)
- [x] Store, sunucu şeridi, kanal ağacı (kategoriler, izinlere göre görünür kanallar).
- [x] Mesaj geçmişi çekme, yukarı kaydırınca sayfalama, canlı `MESSAGE_CREATE/UPDATE/DELETE`.
- [x] Markdown alt kümesi, mention çözümleme, gruplanmış mesajlar.
- [x] Sanal kaydırma; 10 000 mesajlık kanalda akıcı kaydırma.

**Kabul:** Herhangi bir kanal açılıp geçmiş okunabiliyor, yeni mesajlar anında düşüyor,
ölçülen kare süresi < 4 ms (release, 200×60 terminal).
- [x] Kare süresi: ~0,54 ms (release, 200×60, 10 000 mesaj, `TestBackend`; terminal G/Ç hariç) —
  `cargo test -p digcord-tui --release -- --ignored --nocapture frame_time`.
- [ ] Canlı test (yan hesap): kanal açma, geçmiş, canlı mesajlar — Aşama 1 canlı testiyle birlikte.

## Aşama 3 — Yazma ⏳ (kod tamam, canlı kabul testi ve protokol kaydı bekliyor)
- [x] Mesaj gönderme (nonce + iyimser güncelleme), yanıt, düzenleme, silme, tepki.
- [x] Çok satırlı giriş, yazıyor bildirimi, emoji/mention otomatik tamamlama.
- [x] Dosya ekleme (`:upload <yol> [mesaj]`).
- [x] Rate limit bucket yönetimi + testleri.

**Kabul:** Resmi istemciyle yan yana açıkken tüm eylemler iki tarafta tutarlı görünüyor.
- [ ] Önce yazma isteklerinin resmi istemci trafiğiyle karşılaştırılması (PROTOCOL_NOTES §4.2), sonra canlı test.

## Aşama 4 — DM, okunmamış, bildirim ⏳ (kod tamam, canlı kabul testi bekliyor)
- [x] DM ve grup DM listesi, arkadaş listesi (salt okunur başlangıç).
- [x] read_state, okundu gönderme (ack), okunmamış/mention sayaçları.
- [x] Masaüstü bildirimleri, sessize alma ayarlarına uyma.
- [x] `Ctrl+K` hızlı geçiş (+ `Alt+↑/↓` okunmamış kanallar).
- [x] `config.toml` (davranış, bildirim, istemci build numarası).

**Kabul:** Başka hesaptan gelen DM ve mention'lar bildirim + sayaç olarak doğru görünüyor;
kanal açılınca sayaçlar resmi istemcide de sıfırlanıyor.
- [ ] Canlı test + ack isteğinin resmi istemciyle karşılaştırılması (PROTOCOL_NOTES §4.3).

## Aşama 5 — Medya ⏳ (kod tamam, canlı kabul testi bekliyor)
- [x] Terminal grafik algılama, resim ekleri ve özel emoji gösterimi, LRU + disk önbelleği.
  (Özel emoji satır içinde metin; sadece-emoji mesajlarda büyük resim — kullanıcı onayıyla.)
- [x] Tam ekran resim görüntüleyici, `o` ile harici açma.
- [x] Embed'ler (başlık, açıklama, renkli kenar, küçük resim).

**Kabul:** Kitty/WezTerm/Konsole'da resimler görünüyor, Alacritty'de yarım blok yedeği çalışıyor,
resimli kanalda kaydırma takılmıyor.
- [x] Çevrimdışı: yarım blok yedeği TestBackend'de çiziliyor; 10k mesajda kare ~0,7 ms.
- [ ] Canlı test: Kitty, WezTerm, Konsole, Alacritty; CDN isteklerinin resmi istemciyle
  karşılaştırılması (PROTOCOL_NOTES §6.1).

## Aşama 6 — Ses (DAVE ile) ⏳ (kod tamam, canlı kabul testi bekliyor)
Alt adımlar sırayla:
1. [x] Ses gateway'i + UDP + IP keşfi + transport şifreleme (birim testleri).
2. [x] **DAVE**: MLS el sıkışması ve kare şifreleme — test vektörleri (davey ratchet vektörü +
   bağımsız hesaplanmış çerçeve vektörleri; libdave'de hex vektör yok) ve iki istemcili tam akış testi.
3. [x] Opus + cpal: dinleme (jitter buffer, karıştırıcı).
4. [x] Konuşma: VAD/PTT (PTT kitty klavye protokolüyle), mikrofon/kulaklık susturma.
5. [x] Kullanıcı başına ses seviyesi (`:vol`), konuşan göstergesi, jitter buffer ayarı.

**Kabul:** Sunucu ses kanalında ve DM aramasında karşılıklı konuşulabiliyor, bağlantı 4017 ile
reddedilmiyor, 30 dk kesintisiz çalışıyor, ses thread'i CPU'nun < %3'ünü kullanıyor.
- [x] Çevrimdışı: ses yolu kare başına ~175 µs (1 gönderen + 3 dinlenen, tek çekirdeğin %0,9'u).
- [ ] Canlı test: sunucu ses kanalı, DM araması, 4017 yok, 30 dk; protokol karşılaştırması (PROTOCOL_NOTES §7.1).

## Aşama 7 — Cila ⏳ (kod tamam, canlı kabul testi bekliyor)
- [x] Temalar, tam kısayol özelleştirme, ayarlar ekranı (`:settings`, `:theme`, `[keys]`; ayrıntı `TUI_DESIGN.md`).
- [x] Thread'ler ve forum kanalları: okuma + yazma (oluşturma kapsam dışı); ayrıntı `TUI_DESIGN.md`, protokol `PROTOCOL_NOTES.md` §4.4 (⚠️ doğrulanmadı).
- [x] Arama (`:search`, `/search` uç noktaları) ve sabitlenen mesajlar (`:pins`), mesaja atlama (`around`); ayrıntı `TUI_DESIGN.md`, protokol `PROTOCOL_NOTES.md` §4.5 (⚠️ arama uç noktaları doğrulanmadı).
- [x] Üye listesi paneli: op 37 `channels` aboneliği + `GUILD_MEMBER_LIST_UPDATE` (SYNC/INSERT/UPDATE/DELETE/INVALIDATE), `Alt+M` / `:members`; protokol `PROTOCOL_NOTES.md` §4.6 (⚠️ INSERT/UPDATE/DELETE/INVALIDATE ve çoklu aralık doğrulanmadı; kaydırma yok). op 37 guild aboneliği artık her guild için tam biçim.
- Performans profili: açılış süresi, bellek (hedef: büyük hesapta < 150 MB).
  - [x] Sentetik büyük hesapla ölçüldü (veri işleme < 10 ms, ~50 MiB; bkz. `docs/PERFORMANCE.md`).
  - [ ] Gerçek hesapla canlı ölçüm (bekliyor).
- [x] Paketleme: AUR paketi (`digcord-git`) — `packaging/aur/digcord-git/PKGBUILD`; yerel `makepkg -si` ile. AUR'a yükleme bilinçli olarak yapılmadı (tescilli lisans, özel depo).

## Aşama 8 — Hesap güvenliği 🚧 (sürüyor)
Gözlem: 2026-11-10 ve sonrasında sesli sohbet sırasında Discord token'ı iptal edip şifre sıfırlatıyor. En olası sebep: tarayıcıdan kopyalanan token'ın aynı oturumu iki farklı "cihazdan" kullandırması (token hırsızlığı koruması). Sebep kanıtlanmadı.

- 8.1 Teşhis günlüğü: yerel, token içermeyen olay günlüğü (gateway/ses açılış-kapanış kodları, IDENTIFY/RESUME sayıları, REST 4xx/429, captcha istendi, token iptali) ve `:diag` ekranı.
- 8.2 QR ile giriş (Remote Auth): digcord kendi oturumunu alır, "Yetkili cihazlar"da ayrı cihaz görünür; tarayıcı oturumu paylaşılmaz. Önce resmi giriş sayfasındaki QR akışı kaydedilip doğrulanır. Captcha istenirse atlatılmaz; elle token'a geri dönülür.
- 8.3 Davranış denetimi: yeniden bağlanmada jitter'lı geri çekilme, IDENTIFY sınırı, ses yeniden bağlanma döngüsü, CDN isteklerinde token gitmemesi, açılışta toplu REST yok, okundu bilgisi sadece görüntülenince.
- 8.4 Kimlik tutarlılığı: istemci özellikleri tek gerçekçi profile sabit; build numarası eskiyince uyarı.
- Bilinçli olarak yapılmayacaklar: TLS parmak izi taklidi, launch_signature/qos_token uydurma, captcha atlatma.

**Kabul kriterleri:**
- Yan hesapta QR oturumuyla 7 gün günlük kullanım (ses dahil), zorla sıfırlatma olmadan.
- `:diag` günlüğü incelendi.

## Aşama 9 — Ayarlar ve kişi ayarları
- Sekmeli ayarlar (Görünüm, Davranış, Bildirimler, Ses, Kısayollar, Hesap), ayar arama, canlı tema önizleme, "tuşa bas-ata" kısayol düzenleyici + çakışma uyarısı, salt okunur Hesap sekmesi.
- Kişi başı yerel ayarlar: kalıcı ses seviyesi, yerel takma ad, bildirim susturma; profil penceresinden erişim.
- Discord notu (göster/düzenle; doğrulanmadı, kayıt gerekir).
- Sunucu/kanal susturma: READY'deki ayarları uygulama; değiştirme kayıtla doğrulanınca.

**Kabul kriterleri:**
- Tüm sekmeler açılıyor; ayar arama ve canlı tema önizleme çalışıyor.
- Kısayol düzenleyici çakışmayı uyarıyor; ayarlar yeniden başlatmada korunuyor.
- Kişi başı ses seviyesi, takma ad ve susturma yeniden başlatmadan sonra kalıyor.
- READY'deki sunucu/kanal susturma ayarları doğru gösteriliyor; değiştirme yalnız kayıt doğrulamasından sonra.

## Aşama 10 — Sosyal ve gezinme
- Arkadaş listesi (Çevrimiçi/Tümü/Bekleyen/Engelli), DM açma, isteği tek tek kabul/ret (toplu işlem yok).
- Bahsetmeler kutusu (seçince mesaja atlar).
- Kanal başına kalıcı taslak.
- Ses paneli: katılımcılar, konuşan göstergesi, kişi başı ses.
- Sunucu klasörleri (protobuf ayarlar; en son).

**Kabul kriterleri:**
- Arkadaş listesi dört filtrede doğru gösteriliyor; kabul/ret tek tek yapılıyor, toplu işlem yok.
- Bahsetmeler kutusundan seçilen mesaja atlanıyor.
- Kanal taslağı uygulama yeniden açılınca o kanalda geri geliyor.
- Ses paneli katılımcıları ve konuşan göstergesini canlı sesle doğru gösteriyor.
- Sunucu klasörleri, protobuf ayarları resmi istemci trafiğiyle doğrulanınca etkinleşiyor.

## Aşama 11 — Kendi durumun
- Durum (çevrimiçi/boşta/rahatsız etmeyin/görünmez) ve özel durum; op 3 ve ayar protokolü önce kayıtla doğrulanır.
- Kapsam dışı: avatar/biyografi/kullanıcı adı düzenleme (hesap riski).

**Kabul kriterleri:**
- Op 3 ve ayar protokolü kayıtla doğrulanmadan durum değişikliği gönderilmiyor.
- Durum ve özel durum değişiklikleri resmi istemcide de aynı görünüyor (yan hesap).
- Avatar, biyografi ve kullanıcı adı düzenleme kodda yok.

## Sonraki opsiyonel aşamalar (ana yapının dışında)
Bunlar proje bittikten sonra istenirse eklenecek; ana mimari bunları engellemeyecek şekilde
(ör. `digcord-voice` içinde video/stream için genişletilebilir arayüzler) tasarlanır ama **uygulanmaz**:
- Görüntülü arama (kamera)
- Ekran paylaşımı / Go Live izleme ve yayınlama
- Etkinlikler (Activities)

## Kapsam dışı (bilinçli olarak)
- Self-bot / otomasyon / toplu mesaj özellikleri
- Captcha atlatma
- Nitro özelliklerini taklit etme
