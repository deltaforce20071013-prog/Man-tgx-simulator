# MAN TGX 2020 browser simulator

## Ishga tushirish
1. ZIP faylni oching.
2. Papkani VS Code orqali oching.
3. Terminalda `python -m http.server 8000` buyrug‘ini bajaring.
4. Brauzerda `http://localhost:8000` manzilini oching.

Internet kerak: Three.js kutubxonasi CDN orqali olinadi.

## Boshqaruv
- W / yuqoriga: gaz
- S / pastga: tormoz va orqaga yurish
- A / D: burilish
- C: tashqi / kabina kamerasi
- SPACE: qo‘l tormozi

## Muhim texnik eslatmalar
- Asl ZIP ichida `source/man_tgx_2020.glb` modeli bor edi. Loyiha ichiga `public/models/man_tgx_2020.glb` sifatida chiqarildi.
- Modelda 86 mesh va 173 node bor, lekin glTF animatsiya kliplari yo‘q.
- Ushbu starterda boshqaruvning soddalashtirilgan fizikasi va to‘rtta jonli kamera feedi bor. Blind-spot feedlari keng burchakli kuzatuv kameralaridir.
- Model mesh nomlari umumiy `desirefx.me_*` ko‘rinishida. Shu sabab g‘ildirak, rul, oynalar, salon tugmalari va eshiklarni aniq ajratish uchun Blender’da mesh/node’larni nomlash yoki alohida model qismlarini belgilash talab qilinadi.
- Bu hali to‘liq ETS2 darajasidagi simulyator emas: to‘qnashuv fizikasi, tirkama, real transmissiya, wheel collider, animatsiyalangan kabina boshqaruvlari va sozlangan ko‘zgu joylashuvi keyingi bosqichlarda qo‘shiladi.
