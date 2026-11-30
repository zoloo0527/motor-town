# MOTOR TOWN

Car customization, garage management and racing simulator. Original game inspired by classic social garage simulators.

## V0.1 — 2026-11-30

Single-file browser prototype: `index.html`. Open locally in Chrome or serve as a static website. No backend required. Progress is stored locally in the browser. Full browser playtesting is pending.

## Хөгжүүлэлтийн төлөвлөгөө

- [x] V0.1 — Гарааш, автомашины худалдаа, тоноглол, үйлчилгээ, уралдааны прототип
- [x] V0.2 — 2.5D изометр гарааш, объект зөөх, байрлуулах, хадгалах (кодын синтакс шалгасан; браузерийн туршилт хүлээгдэж байна)
- [x] V0.3 — Машины график болон тоноглолын каталог (синтакс ба загвар үүсгэх тест амжилттай; браузерийн туршилт хүлээгдэж байна)
- [ ] V0.4 — Гараашийн өргөтгөл, үйлчилгээ, эдийн засгийн баланс
- [ ] V0.5 — Уралдааны механик, машин сэргээн засварлах
- [ ] V0.6 — Бүртгэл, сервер, өгөгдлийн сан
- [ ] V0.7 — Найзууд, онлайн авто зах, multiplayer
- [ ] V1.0 — Туршилт, веб нээлт, гар утасны хувилбар

## Design principles

Original graphics, code and branding. No copied proprietary game assets. Start with a browser MVP; choose additional frameworks and server infrastructure when needed.

## V0.2 — 2026-11-30

- 6×6 isometric garage grid with drag-and-drop, rotation and collision checking.
- Purchasable floor/wall styles, tool cabinet, lift, workbench and plant; storage and restore.
- Existing V0.1 save format retained; garage state added automatically.
- Garage capacity expands the permitted vehicle count; physical floor expansion remains future work.
- JavaScript parsed successfully. Browser and touch interaction testing pending.

## V0.3 — 2026-12-01

- Eight original vehicle profiles; shared procedural SVG isometric art in garage, catalog and tuning preview.
- Eight visual tuning categories with 26 total options: rims, suspension, bumper, spoiler, hood, lights, decals and tint.
- Free parts preview, two viewing orientations, purchase/install and re-equip owned parts at no extra cost; custom paint color.
- Added pickup, classic muscle car and microvan. Legacy car IDs, currency, XP, performance levels and garage save key retained; old wheels/body levels map to visual options on first use.
- JavaScript syntax, all model/part combinations (SVG numeric output) and legacy HP migration smoke-tested. Full browser/UI and mobile testing still pending.
- Parts are visual only; performance remains controlled by the existing upgrade levels. Artwork is original stylized SVG, not full 3D meshes.
