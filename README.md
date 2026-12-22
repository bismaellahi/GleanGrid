# GleanGrid — VS Code mein kaise chalayein

Ye website **pure static HTML/CSS/JS** hai — koi build step, npm ya framework nahi chahiye. Bas files chahiye aur ek chhota sa server (ya seedha double-click bhi chalega).

## Zaroori files (8)

In files ko apne computer par ek folder mein copy karein, masalan `glean-grid/`:

| File | Kya hai |
|---|---|
| `index.html` | Home page (hero, role cards, how it works) |
| `login.html` | Login page (seeded demo accounts se login hota hai) |
| `vegetables.html` | Vegetables page (real photos, prices, Add to Cart — customer ke liye; farmer ko cart hide) |
| `fruits.html` | Fruits page (real photos, prices, Add to Cart — customer ke liye; farmer ko cart hide) |
| `gleans.html` | Upcoming gleans page (functional Join button) |
| `cart.html` | Cart page (quantity +/-, remove, total, checkout) — customer ke liye |
| `meal-planner.html` | **Meal Planner** — budget + dish daalo, shopping list lo |
| `farmer-dashboard.html` | **Farmer Dashboard** — farmer apni produce list karta hai (add/edit/remove) |

> `glean-grid.html` aur `glean-grid-mobile.html` purane single-page versions hain — inki zaroorat nahi.

## Buttons ab kya karte hain

- **Join (Gleans page)** — click par "Joined ✓" ho jata hai, customers count +1 hota hai, aur state localStorage (`gg_joined`) mein save rehti hai. Dobara click karne par leave.
- **Privacy / Contact (footer)** — ab dead links nahi; dono par proper content wala modal khulta hai (× ya Escape se band).
- **Checkout (cart page)** — order confirm karta hai: "Order placed!" screen, total ke saath, aur cart clear ho jata hai. Ye sab **frontend demo** hai — koi real payment/backend nahi hai.
- Sirf **Google button** aur **forgot password** abhi bhi demo toast dikhati hain.

## Login — seeded demo accounts

Login ab kaam karta hai — ye 4 seed accounts login page par bhi likhe hain (Fill button ke saath):

| Role | Email | Password | Naam |
|---|---|---|---|
| Customer | `ali@example.com` | `ali123` | Ali Khan |
| Customer | `sara@example.com` | `sara123` | Sara Ahmed |
| Farmer | `riaz@gleangrid.pk` | `riaz123` | Riaz Ahmed |
| Coordinator | `sana@gleangrid.pk` | `sana123` | Sana Tariq |

- Galat email/password par **red error message** aata hai; sahi par toast + Home page par navbar mein **"Hi, Ali"** jaisa naam dikhta hai.
- Naam par click karne se **logout** ho jata hai. Session localStorage (`gg_session`) mein hai — browser band karne par bhi logged-in rehte hain.
- **Apne asli emails lagane hain?** Mujhe apni email + password + naam ki list bhejo, main seed data replace kar dunga. (Ye data pure frontend demo hai — koi server nahi, sab kuch browser mein save hota hai.)

## Cart kaise kaam karta hai

- Har card par **farmer + farm** (jaise "Farmer Ali · Green Valley Farm"), **price** (Rs / kg) aur green **Add to Cart** button hai.
- Navbar mein cart icon par **item count badge** hota hai — Add to Cart dabaate hi count barh jata hai.
- Cart **localStorage** mein save hota hai (`gg_cart` key) — page badalne ya browser band karne par bhi items rehte hain.
- Cart page par **quantity −/+**, **remove ×** aur **Order summary** (Subtotal, Free delivery, Total) hai.
- **Prices demo values hain.** Asli prices lagane ke liye har HTML file ke `<script>` ke upar item list mein `price:` values badal dein — ya mujhe bata dein, main update kar dunga.

## Meal Planner kaise kaam karta hai (naya)

`meal-planner.html` ek naya feature hai — customer apna **budget** daalta hai, apni **dish** chunta hai, aur system ek tayar shopping list bana deta hai.

**Flow:**
1. **Budget** input mein Rs daalein (ya quick chip chunein: Rs 500 / 1,000 / 2,000 / 3,000).
2. **Dish** dropdown se chunein — 10 dishes available hain:
   - Vegetable: Aloo Gobi, Mixed Sabzi, Saag, Tomato Soup, Coleslaw, Gajar Halwa
   - Fruit: Fruit Salad, Mango Lassi, Mixed Fruit Bowl, Citrus Punch
3. **Servings** chunein: 1× / 2× / 4× / Family 6× — quantity apne aap scale ho jaati hai.
4. **Shopping list banao** dabayein.

**Result mein kya milta hai:**
- Har ingredient ki thumbnail, name, farmer + farm, **zaroorat** (recipe quantity, e.g. 0.5 kg), **kharidi** (whole sellable units rounded up, e.g. 1 kg), aur **line cost**.
- **Budget summary**: total cost, aapka budget, bachat ya over-budget amount, ek progress meter, aur status pill — green "Budget mein fit!" ya red "Budget se Rs X zyada".
- **Sab items cart mein daalo** button — ek click mein saari ingredients (sahi quantities ke saath) cart mein aa jaati hain. Phir `cart.html` se normally checkout kar sakte hain.

**Dishes / prices kahan edit karein:**
- `meal-planner.html` ke `<script>` block mein do objects hain:
  - `CATALOG` — har item ki price/farm/farmer (ye `vegetables.html` aur `fruits.html` ke prices ke barabar hai; agar wahan price badlein to yahan bhi badlein).
  - `DISHES` — har dish ke ingredients (`id` catalog key, `need` quantity per 1 serving). Naya dish add karna ho to bas yahan ek entry jod dein.
- Plan generate karne par kuch bhi server par nahi jaata — sab kuch browser mein calculate hota hai.

## Role-based UI — farmer vs buyer (naya)

Ab farmer aur buyer (customer) ka experience alag hai. `localStorage.gg_session.role` ke hisaab se UI badalta hai.

**Customer / Buyer (default):**
- Vegetables/Fruits pages par har card mein green **"Add to Cart"** button.
- Navbar mein cart icon + badge dikhta hai.
- Cart page par quantity ±/checkout.
- Meal Planner use kar sakta hai.

**Farmer (login as `riaz@gleangrid.pk` / `riaz123`):**
- Vegetables/Fruits pages par **"Add to Cart" buttons hide** ho jaate hain — banner dikhta hai: "As a farmer, you can't buy from here."
- Navbar se **cart icon hide** ho jaata hai.
- Hero (home) page ka **Farmer card** seedha `farmer-dashboard.html` par link ho jaata hai.
- Naya page `farmer-dashboard.html` khulta hai jahan farmer apni produce list karta hai:
  - **List new produce**: name, category (Vegetable/Fruit), quantity, unit (kg/bunch/piece/dozen), price, optional notes.
  - **Existing listings**: har card par Edit / Pause-Publish / Remove buttons + Live/Paused status pill.
  - **Summary card**: total listings, live count, total units, estimated value.
  - Listings localStorage (`gg_farmer_list_<email>`) mein save hoti hain — har farmer ka apna set.
  - Agar farmer login nahi hai to dashboard par "Farmer login required" prompt + login button dikhta hai.

**Demo accounts:**
| Role | Email | Password | Use |
|---|---|---|---|
| Customer | `ali@example.com` | `ali123` | Buyer experience — cart, checkout, meal planner |
| Customer | `sara@example.com` | `sara123` | Same as above |
| Farmer | `riaz@gleangrid.pk` | `riaz123` | Farmer Dashboard — list produce, no cart |
| Coordinator | `sana@gleangrid.pk` | `sana123` | (Same as customer for now) |

## Tarika 1 — VS Code + Live Server (recommended, live reload ke saath)

1. **VS Code** kholein → `File > Open Folder` → apna `glean-grid/` folder select karein.
2. Left sidebar mein **Extensions** icon (Ctrl+Shift+X) → **"Live Server"** (Ritwick Dey) search karein → **Install**.
3. File explorer mein `index.html` pe **right-click** → **"Open with Live Server"**.
4. Browser khud khul jayega: `http://127.0.0.1:5500` — yahan poori website chal rahi hogi.
5. Ab jab bhi code mein kuch change karein aur save karein (Ctrl+S), browser **khud refresh** ho jayega.

## Tarika 2 — Python se server (agar Python installed hai)

VS Code mein **Terminal** kholein (`Terminal > New Terminal`) aur folder ke andar ye chalayein:

```bash
python -m http.server 3000
```

Phir browser mein: `http://localhost:3000` (macOS/Linux par `python3` likhein).

## Tarika 3 — Node se server (agar Node.js installed hai)

```bash
npx serve .
```

Ya:

```bash
npx http-server -p 3000
```

Phir browser mein dikhaye gaya URL kholein (`http://localhost:3000`).

## Tarika 0 — Bina server (sab se seedha)

`index.html` ko **double-click** karein — wo browser mein `file://` par khul jayegi aur poori website waise hi chalegi (navigation, login card, photos sab kaam karenge). Farq sirf ye hai ke save par auto-refresh nahi milega, isi liye kaam ke liye Live Server behtar hai.

## Note: Photos internet se load hoti hain

Vegetables/fruits pages ki real food photos CDN URLs se aati hain (jaise
`https://z-cdn.chatglm.cn/images-ppt/...`), is liye **internet connection chahiye**.
Agar aapko bilkul offline chahiye (photos bhi folder mein ho), to mujhe bata dein —
main images download kar ke ek offline version bana dunga.

## Design tokens (agar aap code edit karna chahein)

Saari styling har file ke `<style>` block mein hai — colors CSS variables mein:

```css
--green-900:#2b570e;  --green-700:#3f7d16;  --green-500:#5aa52e;
--btn-green:#3e7015;  --accent:#4a7c1e;     --cream:#f4f6ec;
--tile:#eef1e2;       --ink:#1f2b11;        --muted:#9aa08c;
```

Font: **Nunito** (Google Fonts se load hota hai, weights 400–900).
