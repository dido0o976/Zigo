# Kiko — World Anime Telegram Bot

## ZIP tarkibi
- `bot.py` — to'liq bot kodi va backup ichiga joylangan ma'lumotlar.
- `requirements.txt` — kerakli Python kutubxonalari.
- `.env.example` — muhit o'zgaruvchilari namunasi.
- `render.yaml` — Render Web Service sozlamasi.

## Ichiga tiklangan backup
- 10 ta anime (nom, tavsif, janr, yil, til, poster file_id).
- 147 ta qism (qism raqami, Telegram file_id va fayl turi).
- 1 ta majburiy guruh/kanal va 1 ta post kanali.
- 2 ta qo'shilish so'rovi yozuvi.
- 8 ta avvaldan rejalashtirilgan post.
- 2 ta foydalanuvchi.
- Kunlik tasodifiy post sozlamasi boshlang'ich holatda 4 ta/kun.

Agar `DB_PATH` fayli mavjud bo'lmasa yoki bo'sh bo'lsa, backup avtomatik tiklanadi. Mavjud ma'lumotli DB ustidan yozilmaydi.

## Anime ro'yxati va tafsilotlari
`Barcha animelar` va `Sevimlilar` ro'yxatlarida anime nomi, to'liq janri va qismlar soni ko'rinadi. Anime ochilganda tavsif, kod, janr, yil, til, ko'rishlar va qism tugmalari chiqadi. Poster yuborilmasa ham matnli tafsilotlar ko'rsatiladi.

## MUHIM: video va poster file_id
Backupda video va posterlarning o'zi emas, Telegram `file_id`lari saqlangan. Telegram file_id odatda uni olgan bot tokeniga bog'liq. Agar yangi loyiha bilan **eski bot tokenining o'zidan** foydalansangiz, media file_idlar ishlashi mumkin. Agar BotFather'dan **yangi bot tokeni** olsangiz, eski file_idlar yangi botda ishlamasligi mumkin; bunday holatda 147 ta videoni va posterlarni yangi botga qayta yuklash kerak bo'ladi. Kod xatoni ushlab, foydalanuvchiga sababini ko'rsatadi.

## Tasodifiy post
Admin panel → `🎲 Kunlik tasodifiy post`: 4, 8, 12, 16 yoki 20 ta anime/kun. Har bir post uchun 09:00–22:59 oralig'ida alohida, takrorlanmaydigan vaqt tanlanadi. 10 ta anime mavjud bo'lgani uchun 12/16/20 tanlanganda ayrim anime bir kunda qayta tanlanadi.

## Render
Build: `pip install -r requirements.txt`
Start: `python bot.py`

Environment Variables:
- `BOT_TOKEN` — BotFather tokeni.
- `ADMIN_IDS` — bot egasining Telegram ID raqami.
- `DB_PATH` — `bot.db`.
- `TIMEZONE` — `Asia/Tashkent`.

Botni majburiy guruh va post kanaliga kerakli admin huquqlari bilan qo'shing. Join requestlarni olish uchun bot maxfiy guruhda administrator bo'lishi va taklif so'rovlarini boshqarish huquqiga ega bo'lishi kerak. Render Free uxlab qolishi mumkin va mahalliy SQLite fayli deploy/restartda yo'qolishi mumkin; admin paneldan backup olib saqlang.


## Toza o‘rnatish (backup ma’lumotlarisiz)
Ushbu ZIP ichiga eski SQLite backup joylashtirilmagan. Bot birinchi ishga tushganda bo‘sh `bot.db` yaratadi. Anime va qismlarni admin panel orqali qo‘shing. Admin paneldagi qo‘lda backup yaratish/tiklash funksiyalari saqlangan.
