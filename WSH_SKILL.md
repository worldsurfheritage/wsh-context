# WSH — World Surf Heritage · Project Skill

Этот скилл содержит полный контекст проекта WSH. Загружай его в начале любого нового чата командой "загрузи WSH скилл".

---

## Владелец
- **Игорь** — igor@worldsurfheritage.com / WhatsApp +380683509582
- Google: worldsurfheritage@gmail.com

## Продукт
Handcrafted деревянные сёрфборды — настенный декор для B2B (отели, бары, рестораны, сёрф-шопы).
- 53 дизайна, 3 размера
- 72" (183cm) = $735
- 80" (203cm) = $960  
- 90" (229cm) = $1,340
- Пакеты: Starter 3 boards от $2,205 / Gallery 6 boards от $4,410 / Local Edition +10%
- Numbered & Certified. Free worldwide shipping.
- **ВАЖНО: NO FINS — никогда и ни на каком изображении досок**

## Сайт и инфраструктура
- Сайт: **worldsurfheritage.com** (Cloudflare Pages)
- GitHub: https://github.com/worldsurfheritage/worldsurfheritage.git
- Стек: React + Vite + Bun, Cloudflare Pages + D1 (SQLite)
- Deploy: `bash /home/user/worldsurfheritage/deploy.sh`
- Dev server: `cd /home/user/worldsurfheritage && bun dev --port 8080`
- Все файлы сайта: `/home/user/worldsurfheritage/`

## Cloudinary
- Используется как CDN для хранения и раздачи изображений
- Папка: WSH (создаётся)
- Игорь зарегистрирован на cloudinary.com

## USA Collection (9 досок)
- California: vintage_60s_malibu, usa_pipeline, usa_rincon, usa_huntington, san_onofre_exact, vintage_60s_1
- Hawaii: vintage_60s_hawaii, hawaii_makaha, hawaii_sunset

## Бренд / дизайн
- Цвета: `#1E3A4A` (navy), `#C49A2B` (gold), `#F2ECD8` (parchment)
- Шрифты: Playfair Display, Lato, Special Elite
- Стиль: vintage 1960s surf heritage, состаренная бумага, ретро travel poster
- Тон: не "купи декор" — "принеси историю в своё пространство"
- Бренд-feeling: "память хорошего прошлого" (nostalgic artifact, не декоративный сёрф)

## Merch логотип
- Цель: молодые люди, пляж, лето — Supreme/Stussy/Billabong энергия
- Стиль: round badge, distressed navy, vintage 1960s California surf
- Формат: single-color white on black (screen print)
- Статус: в разработке, круглые варианты v1-v3 готовы
- Файлы: `/home/user/wsh_docs/logo-explorations/`

## Готовые материалы
- Буклет PDF (10 слайдов, одобрен): `/home/user/wsh_docs/WSH_Business_USA.pdf`
- Слайды HTML: `/home/user/wsh_docs/WSH_Business_USA.html-slides/`
- Lifestyle фото (100+ файлов): `/home/user/wsh_docs/`
- Принт Huntington: `/home/user/wsh_docs/huntington_print_300dpi.pdf`
- Сертификат: `/home/user/wsh_docs/WSH_Certificate.pdf`
- Ассеты досок: `/home/user/worldsurfheritage/public/boards/`

## Структура работы (разные чаты)
- **WSH-Main** — общий контекст, логотип, бренд
- **WSH-Prints** — принты для досок (400×2000px → PDF 300dpi)
- **WSH-Etsy** — листинги Etsy (Hokusai boards и другие)
- **WSH-Marketing** — контент, тексты, соцсети
- **WSH-Site** — сайт worldsurfheritage.com

## Pending задачи
- [ ] Etsy setup — Hokusai boards (japan_board_hokusai_cream/navy/red.png)
- [ ] Print files для новых досок (400×2000px → Topaz → PDF 300dpi)
- [ ] Video embed на страницах досок
- [ ] Fistral board — available: false (решение pending)
- [ ] Mounting hardware — крепление без сверления доски
- [ ] Merch логотип — финализировать round badge
- [ ] Cloudinary — настроить папку WSH для контента
- [ ] Автоматизация контента (Cloudinary → Etsy pipeline)

## Известные технические нюансы
- PDF export через PIL падает с KeyError: 'JPEG' — использовать reportlab
- `mem` и `upload` команды могут не работать если CLI_URL не установлен
- Sandbox постоянный но может сброситься — бэкап в GitHub
- Dev сервер нужно стартовать вручную после открытия чата

## Как обновить этот скилл
В конце рабочей сессии попроси чат: **"обнови WSH скилл"** — он допишет что было сделано.
