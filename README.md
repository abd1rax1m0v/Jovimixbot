import os
import time
import json
import sqlite3
import requests
import re
import logging
from difflib import get_close_matches
from datetime import datetime, date

# ================== LOGGING ==================
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler("bot.log"),
        logging.StreamHandler()
    ]
)

# ================== CONFIG ==================
BOT_TOKEN = os.getenv("BOT_TOKEN", "8578276115:AAGxOXXUGnLFQiwarjYwAtcX5eXL1LIE2wA")
if BOT_TOKEN == "8578276115:AAGxOXXUGnLFQiwarjYwAtcX5eXL1LIE2wA":
    logging.warning("Iltimos, bot tokenini muhit o‘zgaruvchisiga (BOT_TOKEN) o‘tkazing!")

API = f"https://api.telegram.org/bot{BOT_TOKEN}"

ADMINS = {8009331575}          # admin ID(lar) – o‘zingiznikiga almashtiring
ORDER_GROUP_ID = -1003753496453        # guruh ID manfiy bo‘lishi kerak (to‘g‘rilang)
DB_PATH = "data.db"

# ================== DB ==================
def db():
    return sqlite3.connect(DB_PATH)

def ensure_column(table, col, col_type):
    with db() as c:
        cols = [r[1] for r in c.execute(f"PRAGMA table_info({table})").fetchall()]
        if col not in cols:
            c.execute(f"ALTER TABLE {table} ADD COLUMN {col} {col_type}")

def init_db():
    with db() as c:
        c.execute("""
        CREATE TABLE IF NOT EXISTS products(
            name TEXT PRIMARY KEY,
            price REAL NOT NULL,
            unit TEXT NOT NULL
        )
        """)
        c.execute("""
        CREATE TABLE IF NOT EXISTS orders(
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            user_id INTEGER,
            user_name TEXT,
            phone TEXT,
            raw_text TEXT,
            calc_text TEXT,
            total REAL,
            location TEXT,
            status TEXT,
            created TEXT
        )
        """)

    ensure_column("orders", "user_id", "INTEGER")
    ensure_column("orders", "user_name", "TEXT")
    ensure_column("orders", "phone", "TEXT")
    ensure_column("orders", "raw_text", "TEXT")
    ensure_column("orders", "calc_text", "TEXT")
    ensure_column("orders", "total", "REAL")
    ensure_column("orders", "location", "TEXT")
    ensure_column("orders", "status", "TEXT")
    ensure_column("orders", "created", "TEXT")

# ================== Telegram helpers ==================
def send(chat_id, text, kb=None):
    data = {"chat_id": chat_id, "text": text}
    if kb is not None:
        data["reply_markup"] = json.dumps(kb, ensure_ascii=False)
    try:
        r = requests.post(f"{API}/sendMessage", data=data, timeout=20).json()
        if not r.get("ok"):
            logging.error(f"sendMessage ERROR: {r}")
        return r
    except Exception as e:
        logging.exception("sendMessage EXCEPTION")
        return None

def edit_reply_markup(chat_id, message_id, kb=None):
    data = {"chat_id": chat_id, "message_id": message_id}
    data["reply_markup"] = json.dumps(kb or {"inline_keyboard": []}, ensure_ascii=False)
    try:
        requests.post(f"{API}/editMessageReplyMarkup", data=data, timeout=20)
    except Exception as e:
        logging.exception("editMessageReplyMarkup EXCEPTION")

def answer_cb(cb_id, text="✅"):
    try:
        requests.post(f"{API}/answerCallbackQuery",
                      data={"callback_query_id": cb_id, "text": text},
                      timeout=10)
    except Exception as e:
        logging.exception("answerCallbackQuery EXCEPTION")

def is_admin(uid: int) -> bool:
    return uid in ADMINS

def is_private(msg) -> bool:
    return msg.get("chat", {}).get("type") == "private"

# ================== Keyboards ==================
BTN_ORDER = "📝 Zayavka yuborish"
BTN_ADD = "➕ Mahsulot qo‘shish"
BTN_EDIT = "✏️ Mahsulot tahrirlash"
BTN_DEL = "❌ Mahsulot o‘chirish"
BTN_LIST = "📦 Mahsulotlar"
BTN_TODAY = "📅 Bugungi zayavkalar"
BTN_LAST = "📥 Oxirgi zayavka"
BTN_REPORT = "📊 Hisobot"
BTN_MONTHLY = "📆 Oylik hisobot"

def user_kb():
    return {"keyboard": [[{"text": BTN_ORDER}]], "resize_keyboard": True}

def admin_kb():
    return {
        "keyboard": [
            [{"text": BTN_ADD}],
            [{"text": BTN_EDIT}],
            [{"text": BTN_DEL}],
            [{"text": BTN_LIST}],
            [{"text": BTN_TODAY}],
            [{"text": BTN_LAST}],
            [{"text": BTN_REPORT}],
            [{"text": BTN_MONTHLY}],
            [{"text": BTN_ORDER}],
        ],
        "resize_keyboard": True
    }

def phone_kb():
    return {
        "keyboard": [[{"text": "📞 Telefon raqamni yuborish", "request_contact": True}]],
        "resize_keyboard": True,
        "one_time_keyboard": True
    }

def location_kb():
    return {
        "keyboard": [[{"text": "📍 Lokatsiya yuborish", "request_location": True}]],
        "resize_keyboard": True,
        "one_time_keyboard": True
    }

def order_actions_kb(order_id: int):
    return {
        "inline_keyboard": [[
            {"text": "✅ Chiqib ketdi", "callback_data": f"done:{order_id}"},
            {"text": "❌ Bekor qilindi", "callback_data": f"cancel:{order_id}"}
        ]]
    }

# ================== Products ops ==================
def add_or_update_product(name: str, price: float, unit: str):
    name = name.strip().lower()
    unit = unit.strip()
    with db() as c:
        c.execute("INSERT OR REPLACE INTO products(name, price, unit) VALUES(?,?,?)",
                  (name, float(price), unit))

def delete_product(name: str):
    with db() as c:
        c.execute("DELETE FROM products WHERE name=?", (name.strip().lower(),))

def product_exists(name: str) -> bool:
    with db() as c:
        return c.execute("SELECT 1 FROM products WHERE name=?", (name.strip().lower(),)).fetchone() is not None

def get_products():
    with db() as c:
        return c.execute("SELECT name, price, unit FROM products ORDER BY name").fetchall()

# ================== Orders ops ==================
def save_order(user_id, user_name, phone, raw_text, calc_text, total, location):
    with db() as c:
        c.execute("""
        INSERT INTO orders(user_id,user_name,phone,raw_text,calc_text,total,location,status,created)
        VALUES(?,?,?,?,?,?,?,?,?)
        """, (user_id, user_name, phone, raw_text, calc_text, float(total), location, "new", datetime.now().isoformat()))
        return c.execute("SELECT last_insert_rowid()").fetchone()[0]

def get_order(order_id: int):
    with db() as c:
        return c.execute("""
        SELECT id, user_id, user_name, phone, raw_text, calc_text, total, location, status, created
        FROM orders WHERE id=?
        """, (int(order_id),)).fetchone()

def set_order_status_if_new(order_id: int, new_status: str) -> bool:
    with db() as c:
        row = c.execute("SELECT status FROM orders WHERE id=?", (int(order_id),)).fetchone()
        if not row:
            return False
        status = row[0] or "new"
        if status != "new":
            return False
        c.execute("UPDATE orders SET status=? WHERE id=?", (new_status, int(order_id)))
        return True

def last_order():
    with db() as c:
        return c.execute("""
        SELECT id, user_id, user_name, phone, raw_text, calc_text, total, location, status, created
        FROM orders ORDER BY id DESC LIMIT 1
        """).fetchone()

def today_orders(limit=15):
    today = date.today().isoformat()
    with db() as c:
        return c.execute("""
        SELECT id, user_name, total, status, created
        FROM orders
        WHERE substr(created, 1, 10) = ?
        ORDER BY id DESC
        LIMIT ?
        """, (today, int(limit))).fetchall()

def report_all():
    with db() as c:
        total_cnt = c.execute("SELECT COUNT(*) FROM orders").fetchone()[0]
        done_cnt = c.execute("SELECT COUNT(*) FROM orders WHERE status='done'").fetchone()[0]
        canc_cnt = c.execute("SELECT COUNT(*) FROM orders WHERE status='cancelled'").fetchone()[0]
        sum_all = c.execute("SELECT COALESCE(SUM(total),0) FROM orders").fetchone()[0]
        sum_done = c.execute("SELECT COALESCE(SUM(total),0) FROM orders WHERE status='done'").fetchone()[0]
        return total_cnt, done_cnt, canc_cnt, sum_all, sum_done

# ================== Monthly report ==================
def get_monthly_report(month_str: str):
    with db() as c:
        orders = c.execute("""
        SELECT calc_text FROM orders
        WHERE status='done' AND substr(created,1,7) = ?
        """, (month_str,)).fetchall()

    result = {}
    for (calc_text,) in orders:
        if not calc_text:
            continue
        lines = calc_text.split('\n')
        for line in lines:
            m = re.match(r'•\s*(.+?):\s*([\d\.]+)\s*(\S+)\s*×\s*[\d,]+\s*=\s*[\d,]+\s*so‘m', line)
            if m:
                product = m.group(1).strip()
                qty = float(m.group(2))
                unit = m.group(3)
                if product not in result:
                    with db() as c2:
                        row = c2.execute("SELECT unit FROM products WHERE name=?", (product,)).fetchone()
                        unit_from_db = row[0] if row else unit
                    result[product] = {"qty": 0.0, "total": 0.0, "unit": unit_from_db}
                result[product]["qty"] += qty
                price_match = re.search(r'×\s*([\d,]+)\s*=', line)
                if price_match:
                    price = float(price_match.group(1).replace(',', ''))
                    result[product]["total"] += qty * price
    return result

# ================== Calc / Parsing (MUHIM!) ==================
def norm(s: str) -> str:
    s = s.lower()
    s = re.sub(r"[^0-9a-zA-Zа-яА-ЯёЁўЎқҚғҒҳҲ\s']", " ", s)
    s = re.sub(r"\s+", " ", s).strip()
    return s

def compute_calc(raw_text: str):
    rows = get_products()
    if not rows:
        return "", 0.0

    # Mahsulotlarni nom uzunligi bo‘yicha kamayish tartibida saralash (uzun nom avval)
    products = sorted(rows, key=lambda x: len(x[0]), reverse=True)
    names = [r[0] for r in products]
    price_unit = {r[0]: (float(r[1]), r[2]) for r in products}

    details = []
    total = 0.0

    for line in raw_text.splitlines():
        line = norm(line)
        if not line:
            continue

        # Satrdagi barcha raqamlarni topish
        numbers = re.findall(r"\b(\d+(?:\.\d+)?)\b", line)
        if not numbers:
            continue

        found = False
        for qty_str in reversed(numbers):
            qty = float(qty_str)
            # Raqamni satrdan olib tashlash
            candidate = line.replace(qty_str, '', 1).strip()
            # Birlik so‘zlarini olib tashlash (lotin + kiril)
            candidate = re.sub(r"\b(qop|qop\.|kv|kv\.|kg|dona|ta|metr|m|дона|кг|метр|м)\b", " ", candidate, flags=re.IGNORECASE)
            candidate = re.sub(r"\s+", " ", candidate).strip()

            # 1. To‘g‘ridan-to‘g‘ri nom candidate ichida borligini tekshir (substring)
            best = None
            for name in names:
                if name in candidate:
                    best = name
                    break

            # 2. Agar topilmasa, yaqinlik bo‘yicha qidir (cutoff 0.75)
            if not best:
                matches = get_close_matches(candidate, names, n=1, cutoff=0.75)
                if matches:
                    best = matches[0]

            if best:
                price, unit = price_unit[best]
                s = price * qty
                total += s
                details.append(f"• {best}: {qty:g} {unit} × {int(price):,} = {int(s):,} so‘m")
                found = True
                break

        if not found:
            continue

    return ("\n".join(details) if details else ""), total

# ================== Session / State ==================
SESS = {}

def set_flow(uid, flow):
    SESS.setdefault(uid, {})["flow"] = flow

def get_flow(uid):
    return SESS.get(uid, {}).get("flow")

def clear_flow(uid):
    SESS.pop(uid, None)

# ================== Handlers ==================
def handle_message(msg):
    uid = msg["from"]["id"]
    chat_id = msg["chat"]["id"]
    text = msg.get("text", "")
    name = msg["from"].get("first_name", "") or ""

    if text == "/myid":
        send(chat_id, f"chat_id: {chat_id}\nuser_id: {uid}")
        return

    if text == "/cancel":
        clear_flow(uid)
        send(chat_id, "Amal bekor qilindi.", admin_kb() if is_admin(uid) else user_kb())
        return

    if text == "/start":
        clear_flow(uid)
        if is_admin(uid):
            send(chat_id, "👑 Admin panel", admin_kb())
        else:
            send(chat_id, "👋 Xush kelibsiz!", user_kb())
        return

    # ========== ADMIN PANEL ==========
    if is_admin(uid):
        flow = get_flow(uid)

        if text == BTN_MONTHLY:
            set_flow(uid, "MONTHLY_REPORT")
            send(chat_id, "📆 Oyni kiriting (YYYY-MM formatida):\nMasalan: 2025-03", admin_kb())
            return

        if text == BTN_ADD:
            set_flow(uid, "ADD_PROD")
            send(chat_id, "➕ Mahsulot qo‘shish:\nnom narx birlik\nMasalan:\neleron 01 35000 dona", admin_kb())
            return

        if text == BTN_EDIT:
            set_flow(uid, "EDIT_PROD")
            send(chat_id, "✏️ Tahrirlash:\neski | yangi | narx | birlik\nMasalan:\nkafel kley | kafel kley premium | 25000 | qop", admin_kb())
            return

        if text == BTN_DEL:
            set_flow(uid, "DEL_PROD")
            send(chat_id, "❌ O‘chirish:\nMahsulot nomini yozing.\nMasalan: eleron 01", admin_kb())
            return

        if text == BTN_LIST:
            rows = get_products()
            if not rows:
                send(chat_id, "Mahsulotlar yo‘q.", admin_kb())
                return
            out = "📦 Mahsulotlar:\n\n"
            for n, p, u in rows:
                out += f"• {n} — {int(p):,} so‘m / {u}\n"
            send(chat_id, out, admin_kb())
            return

        if text == BTN_TODAY:
            rows = today_orders(limit=15)
            if not rows:
                send(chat_id, "Bugun zayavka yo‘q.", admin_kb())
                return
            out = "📅 Bugungi zayavkalar:\n\n"
            for oid, uname, total, status, created in rows:
                st = status or "new"
                out += f"#{oid} • {uname} • {int(total or 0):,} • {st} • {created[11:19]}\n"
            send(chat_id, out, admin_kb())
            return

        if text == BTN_LAST:
            o = last_order()
            if not o:
                send(chat_id, "Hozircha zayavka yo‘q.", admin_kb())
                return
            oid, user_id, uname, phone, raw, calc, total, loc, status, created = o
            msg_out = (
                f"📥 Oxirgi zayavka #{oid}\n\n"
                f"👤 {uname} (ID: {user_id})\n"
                f"📞 {phone}\n\n"
                f"📝 Matn:\n{raw}\n\n"
            )
            msg_out += f"🧾 Hisob-kitob:\n{calc if calc else '(mos mahsulot topilmadi)'}\n\n"
            msg_out += f"💰 JAMI: {int(total or 0):,} so‘m\n"
            msg_out += f"📍 {loc}\n"
            msg_out += f"Status: {status}\n🕒 {created[:19].replace('T',' ')}"
            send(chat_id, msg_out, admin_kb())
            return

        if text == BTN_REPORT:
            total_cnt, done_cnt, canc_cnt, sum_all, sum_done = report_all()
            out = (
                "📊 Hisobot\n\n"
                f"🧾 Jami: {total_cnt}\n"
                f"✅ Chiqib ketgan: {done_cnt}\n"
                f"❌ Bekor qilingan: {canc_cnt}\n\n"
                f"💰 Jami summa: {int(sum_all):,} so‘m\n"
                f"💰 Done summasi: {int(sum_done):,} so‘m"
            )
            send(chat_id, out, admin_kb())
            return

        # Admin product flows
        if flow == "ADD_PROD":
            parts = text.strip().split()
            if len(parts) < 3:
                send(chat_id, "Format: nom narx birlik\nMasalan: eleron 01 35000 dona", admin_kb())
                return
            unit = parts[-1]
            price_s = parts[-2].replace(",", "")
            if not price_s.isdigit():
                send(chat_id, "Narx son bo‘lsin.\nMasalan: eleron 01 35000 dona", admin_kb())
                return
            pname = " ".join(parts[:-2]).strip().lower()
            # nomda raqam bo‘lishi mumkin – cheklov olib tashlangan
            add_or_update_product(pname, float(price_s), unit)
            clear_flow(uid)
            send(chat_id, f"✅ Saqlandi: {pname} — {int(float(price_s)):,}/{unit}", admin_kb())
            return

        if flow == "EDIT_PROD":
            parts = [p.strip() for p in text.split("|")]
            if len(parts) != 4:
                send(chat_id, "Format: eski | yangi | narx | birlik", admin_kb())
                return
            oldn, newn, price_s, unit = parts
            oldn = oldn.lower()
            newn = newn.lower()
            price_s = price_s.replace(",", "")
            if not product_exists(oldn):
                send(chat_id, "Eski mahsulot topilmadi.", admin_kb())
                return
            if not price_s.isdigit():
                send(chat_id, "Narx son bo‘lsin.", admin_kb())
                return
            add_or_update_product(newn, float(price_s), unit)
            if oldn != newn:
                delete_product(oldn)
            clear_flow(uid)
            send(chat_id, f"✅ Tahrirlandi: {oldn} ➜ {newn} — {int(float(price_s)):,}/{unit}", admin_kb())
            return

        if flow == "DEL_PROD":
            n = text.strip().lower()
            if not product_exists(n):
                send(chat_id, "Mahsulot topilmadi.", admin_kb())
                return
            delete_product(n)
            clear_flow(uid)
            send(chat_id, f"✅ O‘chirildi: {n}", admin_kb())
            return

        if flow == "MONTHLY_REPORT":
            month_str = text.strip()
            if not re.match(r"^\d{4}-\d{2}$", month_str):
                send(chat_id, "Noto‘g‘ri format. YYYY-MM ko‘rinishida kiriting.\nMasalan: 2025-03", admin_kb())
                return
            report = get_monthly_report(month_str)
            if not report:
                send(chat_id, f"📆 {month_str} oyida hech qanday 'chiqib ketgan' zayavka topilmadi.", admin_kb())
            else:
                out = f"📆 {month_str} oyidagi chiqib ketgan mahsulotlar:\n\n"
                for prod, data in report.items():
                    out += f"• {prod}: {data['qty']:g} {data['unit']} — {int(data['total']):,} so‘m\n"
                send(chat_id, out, admin_kb())
            clear_flow(uid)
            return

    # ========== USER FLOW (faqat private chat) ==========
    if not is_private(msg):
        if text == BTN_ORDER:
            send(chat_id, "Zayavka yuborish uchun botga shaxsiy (private) yozing: /start")
        return

    flow = get_flow(uid)

    # 1. "Zayavka yuborish" tugmasi bosilganda mahsulotlar ro‘yxatini ko‘rsatamiz va keyingi bosqichga o‘tamiz
    if text == BTN_ORDER:
        clear_flow(uid)
        rows = get_products()
        if not rows:
            send(chat_id, "📭 Hozircha mahsulotlar mavjud emas. Iltimos, keyinroq urinib ko‘ring.", user_kb())
            return
        # Mahsulotlar ro‘yxati (faqat nom va birlik)
        prod_list = "📋 Mavjud mahsulotlar:\n\n"
        for n, p, u in rows:
            prod_list += f"• {n} — {u}\n"
        prod_list += "\n✍️ Zayavkani quyidagi formatda yozing:\nMasalan:\neleron 01 2 qop\nsement 5 qop"
        send(chat_id, prod_list, user_kb())
        set_flow(uid, "ORDER_TEXT")
        return

    # Keyingi bosqichlar
    if flow == "ORDER_TEXT" and text:
        SESS.setdefault(uid, {})["order_text"] = text
        set_flow(uid, "ORDER_PHONE")
        send(chat_id, "📞 Telefon raqamingizni tugma orqali yuboring", phone_kb())
        return

    if flow == "ORDER_PHONE" and "contact" in msg:
        phone = msg["contact"].get("phone_number", "")
        if not phone:
            send(chat_id, "Telefon raqam kelmadi. Qayta yuboring.", phone_kb())
            return
        SESS.setdefault(uid, {})["phone"] = phone
        set_flow(uid, "ORDER_LOCATION")
        send(chat_id, "📍 Lokatsiyani tugma orqali yuboring", location_kb())
        return

    if flow == "ORDER_LOCATION" and "location" in msg:
        lat = msg["location"]["latitude"]
        lon = msg["location"]["longitude"]
        loc = f"https://www.google.com/maps/search/?api=1&query={lat},{lon}"

        raw = SESS.get(uid, {}).get("order_text", "")
        phone = SESS.get(uid, {}).get("phone", "")

        calc, total = compute_calc(raw)
        oid = save_order(uid, msg["from"].get("first_name", "") or "", phone, raw, calc, total, loc)

        admin_text = (
            f"📥 Yangi zayavka #{oid}\n\n"
            f"👤 {name} (ID: {uid})\n"
            f"📞 {phone}\n\n"
            f"📝 Matn:\n{raw}\n\n"
            f"🧾 Hisob-kitob:\n{calc if calc else '(mos mahsulot topilmadi)'}\n\n"
            f"💰 JAMI: {int(total):,} so‘m\n"
            f"📍 {loc}"
        )

        for a in ADMINS:
            send(a, admin_text, order_actions_kb(oid))

        if ORDER_GROUP_ID is not None and ORDER_GROUP_ID < 0:
            send(ORDER_GROUP_ID, admin_text, order_actions_kb(oid))
        elif ORDER_GROUP_ID is not None:
            logging.warning("ORDER_GROUP_ID manfiy bo‘lishi kerak!")

        send(chat_id, "✅ Zayavkangiz yuborildi. Admin javobini kuting.", user_kb())
        clear_flow(uid)
        return

    # Agar bosqichga mos kelmasa, yo‘naltirish
    if flow == "ORDER_PHONE":
        send(chat_id, "📞 Telefonni tugma orqali yuboring.", phone_kb())
        return
    if flow == "ORDER_LOCATION":
        send(chat_id, "📍 Lokatsiyani tugma orqali yuboring.", location_kb())
        return

def handle_callback(cb):
    cb_id = cb["id"]
    uid = cb["from"]["id"]
    data = cb.get("data", "")

    if not is_admin(uid):
        answer_cb(cb_id, "Ruxsat yo‘q")
        return

    if ":" not in data:
        answer_cb(cb_id, "Noto‘g‘ri")
        return

    action, oid_s = data.split(":", 1)
    if not oid_s.isdigit():
        answer_cb(cb_id, "Noto‘g‘ri")
        return

    oid = int(oid_s)
    order = get_order(oid)
    if not order:
        answer_cb(cb_id, "Topilmadi")
        return

    _, user_id, user_name, phone, raw, calc, total, loc, status, created = order
    status = status or "new"

    if action == "done":
        ok = set_order_status_if_new(oid, "done")
        if not ok:
            answer_cb(cb_id, "Allaqachon ishlangan")
            return
        send(user_id, "🚚 Zayavkangiz YO‘LGA CHIQDI ✅")
        answer_cb(cb_id, "Chiqib ketdi")
    elif action == "cancel":
        ok = set_order_status_if_new(oid, "cancelled")
        if not ok:
            answer_cb(cb_id, "Allaqachon ishlangan")
            return
        send(user_id, "❌ Zayavkangiz BEKOR QILINDI")
        answer_cb(cb_id, "Bekor qilindi")
    else:
        answer_cb(cb_id, "Noma’lum")
        return

    msg = cb.get("message", {})
    chat_id = msg.get("chat", {}).get("id")
    message_id = msg.get("message_id")
    if chat_id is not None and message_id is not None:
        edit_reply_markup(chat_id, message_id, {"inline_keyboard": []})

    if ORDER_GROUP_ID is not None and ORDER_GROUP_ID < 0:
        if action == "done":
            send(ORDER_GROUP_ID, f"✅ Zayavka #{oid} chiqib ketdi")
        else:
            send(ORDER_GROUP_ID, f"❌ Zayavka #{oid} bekor qilindi")

# ================== LOOP ==================
def main():
    init_db()
    offset = None
    logging.info("Bot ishga tushdi...")

    while True:
        try:
            r = requests.get(f"{API}/getUpdates",
                             params={"offset": offset, "timeout": 30},
                             timeout=40).json()

            for upd in r.get("result", []):
                offset = upd["update_id"] + 1

                if "message" in upd:
                    handle_message(upd["message"])
                elif "callback_query" in upd:
                    handle_callback(upd["callback_query"])

        except Exception as e:
            logging.exception("LOOP ERROR")
            time.sleep(2)

if __name__ == "__main__":
    main()
