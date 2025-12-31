import os
import asyncio
import shutil
from threading import Thread
from datetime import datetime, timedelta, timezone

# Library Imports
from telethon import TelegramClient, events, Button, functions, types
from telethon.errors import (
    SessionPasswordNeededError, PhoneCodeInvalidError, 
    FloodWaitError, PhoneCodeExpiredError
)
import pyrebase
from flask import Flask

# ===============================
# ⚙️ CONFIGURATION
# ===============================
API_ID = 33051805
API_HASH = '1d1cc0d5d44e87936c7b9fabe7213db3'
BOT_TOKEN = '8238932591:AAH3KlqVHEKeRqUrgQVhRSwo8rpux8fWJtw'
ADMIN_ID = 8404893492

SESSION_DIR = "sessions"
TEMP_SESSION_DIR = "temp_sessions"  # New Temp Directory
if not os.path.exists(SESSION_DIR): os.makedirs(SESSION_DIR)
if not os.path.exists(TEMP_SESSION_DIR): os.makedirs(TEMP_SESSION_DIR)

# Firebase Configuration
firebase_config = {
    "apiKey": "AIzaSyAmPG5lY9Hc6t03NVlhZZgpR0OiWBdiwoM",
    "authDomain": "telegram-bot-7efd8.firebaseapp.com",
    "databaseURL": "https://telegram-bot-7efd8-default-rtdb.firebaseio.com",
    "projectId": "telegram-bot-7efd8",
    "storageBucket": "telegram-bot-7efd8.firebasestorage.app",
    "messagingSenderId": "143531458606",
    "appId": "1:143531458606:web:7a71d68826666c4edc1fbf",
    "measurementId": "G-MKTPVZNS60"
}

try:
    firebase = pyrebase.initialize_app(firebase_config)
    db = firebase.database()
except:
    print("Database Error")

# Main Bot Client
bot = TelegramClient('main_bot', API_ID, API_HASH).start(bot_token=BOT_TOKEN)

# State Management
user_state = {}
temp_data = {} 
bad_account_logs = [] # To store Logs for Admin

# ===============================
# 🌐 KEEP ALIVE SERVER
# ===============================
app = Flask(__name__)

@app.route('/')
def home(): return "Bot is Running..."

def run_web():
    app.run(host="0.0.0.0", port=8080)

def keep_alive():
    t = Thread(target=run_web)
    t.start()

# ===============================
# 🛠 HELPER FUNCTIONS
# ===============================
def get_config(key):
    try: return db.child("settings").child(key).get().val()
    except: return None

def set_config(key, val):
    try: db.child("settings").child(key).set(val)
    except: pass

def update_balance(uid, amount, set_zero=False):
    try:
        current = db.child("users").child(uid).child("balance").get().val() or 0.0
        if set_zero:
            new_bal = 0.0
        else:
            new_bal = round(current + float(amount), 2)
        db.child("users").child(uid).update({"balance": new_bal})
        return new_bal
    except: return 0.0

def get_simple_time():
    utc = datetime.now(timezone.utc) + timedelta(hours=6)
    return utc.strftime("%d/%m/%Y %H:%M:%S")

async def is_joined(user_id):
    ch = get_config("force_channel")
    if not ch: return True
    try:
        # Check if user is participant
        await bot(functions.channels.GetParticipantRequest(channel=ch, participant=user_id))
        return True
    except: return False

def log_bad_account(uid, phone, reason):
    # Logs bad attempts for Admin Reset List
    entry = f"🆔 ID: {uid} | 📱 {phone} | ❌ {reason}"
    bad_account_logs.append(entry)

# ===============================
# 👨‍✈️ ADMIN PANEL FUNCTION
# ===============================
async def send_admin_panel(event):
    msg = "👮‍♂️ **Admin Dashboard**"
    buttons = [
        [Button.inline("👥 Users", "adm_users"), Button.inline("📂 Sessions", "adm_sess")],
        [Button.inline("💹 Capacity", "adm_cap"), Button.inline("⚙️ Settings", "adm_set")],
        [Button.inline("🗑 Reset List / Logs", "adm_logs")], # New Button
        [Button.inline("❌ Close", "close")]
    ]
    await event.respond(msg, buttons=buttons)

# ===============================
# 🏠 USER INTERFACE
# ===============================

@bot.on(events.NewMessage(pattern='/start'))
async def start_handler(event):
    uid = str(event.sender_id)
    
    # Clean State on Start
    if uid in user_state: user_state.pop(uid)

    u_data = db.child("users").child(uid).get().val()
    if not u_data:
        db.child("users").child(uid).set({
            "name": event.sender.first_name,
            "username": event.sender.username or "None",
            "balance": 0.0,
            "banned": False,
            "joined": str(datetime.now())
        })
    
    if db.child("users").child(uid).child("banned").get().val():
        return await event.respond("❌ You are BANNED.")

    # Force Join Check (Strict)
    if not await is_joined(event.sender_id):
        ch = get_config("force_channel")
        await event.respond(f"⚠️ To use this bot, you must join our channel.\nChannel: {ch}", 
                            buttons=[[Button.url("Join Channel", f"https://t.me/{ch.replace('@','')}")], 
                                     [Button.inline("✅ Joined", "check_join")]])
        return

    await main_menu(event)

async def main_menu(event):
    uid = str(event.chat_id)
    msg = f"👋 **Hello {event.chat.first_name}!**\nSelect an option below:"
    
    buttons = [
        [Button.text("📤 Send Account", resize=True)],
        [Button.text("👤 User Dashboard", resize=True), Button.text("💰 Withdraw", resize=True)],
        [Button.text("☎️ Support", resize=True)]
    ]
    
    if int(uid) == ADMIN_ID:
        buttons.append([Button.text("/admin", resize=True)])
        
    await bot.send_message(event.chat_id, msg, buttons=buttons)

# ===============================
# 📩 TEXT HANDLER (LOGIC FIXED)
# ===============================
@bot.on(events.NewMessage)
async def message_handler(event):
    if not event.is_private: return
    text = event.text
    uid = str(event.sender_id)
    
    # --- PRIORITY 1: ADMIN COMMAND ---
    if text == "/admin":
        if int(uid) == ADMIN_ID:
            if uid in user_state: user_state.pop(uid)
            await send_admin_panel(event)
        return

    # --- PRIORITY 0: STRICT FORCE JOIN CHECK ---
    # Bot will not respond to ANY text if not joined (Except /start which is handled above)
    if text != "/start" and not await is_joined(event.sender_id):
        ch = get_config("force_channel")
        await event.respond(f"⚠️ **Access Denied!**\nYou must join {ch} to use this bot.", 
                            buttons=[[Button.url("Join Channel", f"https://t.me/{ch.replace('@','')}")], 
                                     [Button.inline("✅ Check Join", "check_join")]])
        return

    # --- PRIORITY 2: GLOBAL COMMANDS & MENUS ---
    if text == "/start": return 
    
    if text == "🔙 Back":
        if uid in user_state: user_state.pop(uid)
        await main_menu(event)
        return

    # Check for Menu Buttons
    if text == "/cap":
        if uid in user_state: user_state.pop(uid)
        caps = db.child("capacity").get().val()
        if not caps: return await event.respond("❌ No rates available.")
        msg = "📉 **Available Countries:**\n\n"
        for cc, d in caps.items():
            if d.get('limit', 0) > 0:
                msg += f"🏳️ `{cc}` = ${d['rate']} (Limit: {d['limit']})\n"
        await event.respond(msg)
        return

    elif text == "📤 Send Account":
        if uid in user_state: user_state.pop(uid)
        msg = """
🎊 Welcome to Robot!

Enter your phone number with the country code.
Example: +62xxxxxxx

Type /cap to see available countries.
        """
        user_state[uid] = {"step": "input_num"}
        await event.respond(msg, buttons=[[Button.text("🔙 Back", resize=True)]])
        return

    elif text == "👤 User Dashboard":
        if uid in user_state: user_state.pop(uid)
        u = db.child("users").child(uid).get().val()
        hist = db.child("history").child(uid).get().val() or {}
        verified = sum(1 for k, v in hist.items() if v.get('status') == 'Approved')
        pending = sum(1 for k, v in hist.items() if v.get('status') == 'Pending')
        
        dashboard = f"""
👤 User Dashboard
━━━━━━━━━━━━━━━
🟡 Pending: {pending}

🟢 Verified: {verified}

💰 Balance: ${u.get('balance', 0.0)}

🆔 User ID: {uid}

👤 Username: @{u.get('username', 'None')}

⏱ {get_simple_time()}
        """
        await event.respond(dashboard)
        return

    elif text == "💰 Withdraw":
        if uid in user_state: user_state.pop(uid)
        min_w = get_config("min_withdraw") or 1.0
        bal = db.child("users").child(uid).child("balance").get().val() or 0.0
        
        if bal < min_w:
            await event.respond(f"❌ Minimum withdraw is ${min_w}\nYour Balance: ${bal}")
        else:
            msg = f"💰 **Withdrawal Request**\n\nYour Balance: ${bal}\n\nPlease Enter your **Card Info / Number** to receive payment:"
            user_state[uid] = {"step": "w_card_info", "bal": bal}
            await event.respond(msg, buttons=[[Button.text("🔙 Back", resize=True)]])
        return

    elif text == "☎️ Support":
        if uid in user_state: user_state.pop(uid)
        sup = get_config("support_user") or "@Developer_Nishat"
        await event.respond(f"📞 Support: {sup}")
        return

    # --- PRIORITY 3: ADMIN INPUTS ---
    if uid in user_state and int(uid) == ADMIN_ID and user_state[uid] in ["add_cap", "set_bk", "set_wd", "set_fc", "set_mw", "set_sp"]:
        await admin_input_handler(event, uid, text)
        return

    # --- PRIORITY 4: USER INPUT PROCESSING ---
    if uid in user_state:
        await user_process_handler(event, uid, text)
        return


# ===============================
# 🔄 PROCESS LOGIC
# ===============================
async def user_process_handler(event, uid, text):
    st = user_state[uid]

    if st['step'] == "input_num":
        phone = text.replace(" ", "").replace("-", "").strip()
        caps = db.child("capacity").get().val() or {}
        found_cc = None
        for cc in caps:
            if phone.startswith(cc):
                found_cc = cc
                break
        
        if not found_cc:
            return await event.respond(f"❌ Country code not supported or Limit Full.\nCheck /cap")
        
        if caps[found_cc]['limit'] <= 0:
            return await event.respond("❌ This country limit is full.")

        msg = await event.respond(f"🔄 **Connecting...**\nSending OTP to {phone}")
        
        # USE TEMP DIR - File won't be in main folder yet
        sess_path = f"{TEMP_SESSION_DIR}/{phone}"
        client = TelegramClient(sess_path, API_ID, API_HASH)
        
        try:
            await client.connect()
            if not await client.is_user_authorized():
                s = await client.send_code_request(phone)
                user_state[uid].update({
                    "step": "input_code", "phone": phone, "hash": s.phone_code_hash, "cc": found_cc
                })
                temp_data[uid] = {"client": client, "phone": phone, "cc": found_cc}
                
                await bot.edit_message(event.chat_id, msg.id, "✅ **Code Sent!**\nEnter the OTP code below:", buttons=[[Button.text("🔙 Back")]])
            else:
                await bot.edit_message(event.chat_id, msg.id, "⚠️ Account already exists!")
                await client.disconnect()
                # Clean up temp file
                if os.path.exists(sess_path + ".session"): os.remove(sess_path + ".session")

        except Exception as e:
            await bot.edit_message(event.chat_id, msg.id, f"❌ Failed: {e}")
            if client.is_connected(): await client.disconnect()
            if os.path.exists(sess_path + ".session"): os.remove(sess_path + ".session")
            log_bad_account(uid, phone, f"Login Init Error: {e}")

    elif st['step'] == "input_code":
        if uid not in temp_data: return await event.respond("❌ Session Time Out. Start again.")
        
        client = temp_data[uid]['client']
        phone = temp_data[uid]['phone']
        sess_path = f"{TEMP_SESSION_DIR}/{phone}.session"
        
        try:
            await client.sign_in(phone, text, phone_code_hash=st['hash'])
            
            msg = f"""
✅ **Login Successful!**

⚠️ **Important Step:**
1. Go to Telegram Settings > Devices.
2. Terminate/Logout **ALL other sessions**.
3. Come back here and click **Confirm**.

If you don't logout others, system will reject.
            """
            await event.respond(msg, buttons=[[Button.inline("✅ Confirm / Done", "conf_login")]])
            user_state.pop(uid)

        except SessionPasswordNeededError:
            await event.respond("⚠️ 2FA Password Detected! Please remove it.")
            await client.disconnect()
            if os.path.exists(sess_path): os.remove(sess_path)
            log_bad_account(uid, phone, "2FA Detected")
            
        except PhoneCodeInvalidError:
            await event.respond("❌ Invalid OTP.")
            # Don't delete session yet, give chance to retry or let it timeout
            
        except Exception as e:
            await event.respond(f"❌ Error: {e}")
            if client.is_connected(): await client.disconnect()
            if os.path.exists(sess_path): os.remove(sess_path)
            log_bad_account(uid, phone, f"OTP Error: {e}")

    elif st['step'] == "w_card_info":
        card_info = text 
        amount = st['bal']
        u = db.child("users").child(uid).get().val()
        
        update_balance(uid, 0, set_zero=True)
        
        receipt = f"""
💸 **Withdrawal Request Sent!**

𝙲𝚊𝚛𝚍/𝙸𝚗𝚏𝚘: {card_info}
𝙽𝚊𝚖𝚎: {u.get('name')}
𝙸𝚍: {uid}
Amount: ${amount}

📅 {get_simple_time()}
        """
        await event.respond(receipt, buttons=[[Button.text("🔙 Back")]])
        
        w_ch = get_config("withdraw_channel")
        try:
            if w_ch: await bot.send_message(int(w_ch), receipt)
            await bot.send_message(ADMIN_ID, receipt)
        except: pass
        
        user_state.pop(uid)

# ===============================
# 👮‍♂️ CALLBACK HANDLER
# ===============================
@bot.on(events.CallbackQuery)
async def callback_handler(event):
    uid = event.sender_id
    uid_str = str(uid)
    data = event.data.decode()
    
    # --- LOGIN CONFIRMATION ---
    if data == "conf_login":
        if uid_str not in temp_data:
            await event.answer("❌ Session expired!", alert=True)
            return
            
        dt = temp_data[uid_str]
        client = dt['client']
        phone = dt['phone']
        cc = dt['cc']
        temp_file = f"{TEMP_SESSION_DIR}/{phone}.session"
        final_file = f"{SESSION_DIR}/{phone}.session"
        
        try:
            try:
                auths = await client(functions.account.GetAuthorizationsRequest())
                if len(auths.authorizations) > 1:
                    await event.answer("❌ Other devices found! Logout them first.", alert=True)
                    return # Don't disconnect yet, let them retry
            except: pass 
            
            cap_data = db.child("capacity").child(cc).get().val()
            if cap_data.get('pass'):
                try: await client.edit_2fa(new_password=cap_data['pass'])
                except: pass

            await client.disconnect()
            
            # MOVE SESSION FILE TO MAIN DIR ONLY AFTER SUCCESS
            if os.path.exists(temp_file):
                shutil.move(temp_file, final_file)
            
            new_limit = int(cap_data['limit']) - 1
            db.child("capacity").child(cc).update({"limit": new_limit})
            rate = cap_data['rate']
            update_balance(uid_str, rate)
            
            db.child("history").child(uid_str).child(phone).set({
                "date": str(datetime.now()), "rate": rate, "status": "Approved"
            })
            
            bk_ch = get_config("backup_channel")
            if bk_ch:
                cap = f"✅ New Session\nPhone: `{phone}`\nPrice: ${rate}"
                try: await bot.send_file(int(bk_ch), final_file, caption=cap)
                except: pass

            await event.edit(f"✅ **Account Verified!**\n💰 ${rate} added to balance.")
            temp_data.pop(uid_str)
            
        except Exception as e:
            await event.answer(f"Error: {e}", alert=True)
            log_bad_account(uid_str, phone, f"Confirm Error: {e}")

    # --- ADMIN ACTIONS ---
    if data == "check_join":
        if await is_joined(uid):
            await event.answer("✅ Verified!", alert=True)
            await event.delete()
            # Clean state to be safe
            if uid_str in user_state: user_state.pop(uid_str)
            await main_menu(event)
        else: await event.answer("❌ Not Joined!", alert=True)
        return

    if uid != ADMIN_ID: return

    if data == "close": await event.delete()
    if data == "back_adm": await send_admin_panel(event)

    # --- ADMIN RESET LIST ---
    if data == "adm_logs":
        if not bad_account_logs:
            await event.answer("✅ Logs are clean!", alert=True)
            return
        
        log_text = "🗑 **Deleted / Bad Accounts Log:**\n\n"
        # Show last 15 logs
        for l in bad_account_logs[-15:]:
            log_text += f"{l}\n"
        
        await event.edit(log_text, buttons=[
            [Button.inline("🧹 Clear All Logs", "clear_logs")],
            [Button.inline("🔙 Back", "back_adm")]
        ])
    
    elif data == "clear_logs":
        bad_account_logs.clear()
        await event.answer("Logs Cleared!", alert=True)
        await send_admin_panel(event)

    # --- SESSION MANAGER ---
    elif data == "adm_sess":
        caps = db.child("capacity").get().val() or {}
        files = [f for f in os.listdir(SESSION_DIR) if f.endswith(".session")]
        
        bts = []
        for cc in caps.keys():
            count = sum(1 for f in files if f.startswith(cc))
            if count > 0:
                bts.append(Button.inline(f"📂 {cc} ({count})", f"view_cc_{cc}"))
        
        bts = [bts[i:i+2] for i in range(0, len(bts), 2)]
        bts.append([Button.inline("📂 Show All", "view_all"), Button.inline("🔙 Back", "back_adm")])
        await event.edit("📂 **Session Manager**", buttons=bts)

    elif data.startswith("view_cc_"):
        cc = data.split("_")[2]
        await event.edit(f"📂 **Folder: {cc}**\nSelect Action:", buttons=[
            [Button.inline("#️⃣ Get OTPs", f"otp_list_{cc}")],
            [Button.inline("📥 Download Zip", f"dl_zip_{cc}")],
            [Button.inline("🔙 Back", "adm_sess")]
        ])

    elif data.startswith("dl_zip_"):
        cc = data.split("_")[2]
        files = [f for f in os.listdir(SESSION_DIR) if f.startswith(cc)]
        if not files: return await event.answer("No files", alert=True)
        
        tmp_dir = f"temp_{cc}"
        os.makedirs(tmp_dir, exist_ok=True)
        for f in files: shutil.copy(f"{SESSION_DIR}/{f}", f"{tmp_dir}/{f}")
        
        shutil.make_archive(f"sessions_{cc}", 'zip', tmp_dir)
        await bot.send_file(ADMIN_ID, f"sessions_{cc}.zip", caption=f"📦 Sessions for {cc}")
        
        shutil.rmtree(tmp_dir)
        os.remove(f"sessions_{cc}.zip")
        await event.answer("Sent!")

    elif data.startswith("otp_list_"):
        cc = data.split("_")[2]
        files = [f for f in os.listdir(SESSION_DIR) if f.startswith(cc)]
        bts = [[Button.inline(f"📲 {f[:-8]}", f"get_otp_{f}")] for f in files[:30]]
        bts.append([Button.inline("🔙 Back", "adm_sess")])
        await event.edit(f"👇 **Select Number ({cc}):**", buttons=bts)

    elif data.startswith("get_otp_"):
        fname = data.split("_")[2]
        phone_num = fname[:-8]
        try:
            async with TelegramClient(f"{SESSION_DIR}/{fname}", API_ID, API_HASH) as c:
                msgs = await c.get_messages(777000, limit=1)
                otp_txt = msgs[0].text if msgs else "No OTP yet."
                
                msg = f"""
📱 **Number:** `{phone_num}` 
(Tap to copy)

📩 **Latest Message:**
{otp_txt}
                """
                await bot.send_message(ADMIN_ID, msg)
                await event.answer("Check messages!")
        except Exception as e: await event.answer(f"Error: {e}", alert=True)

    # --- CAPACITY & SETTINGS ---
    elif data == "adm_cap":
        caps = db.child("capacity").get().val() or {}
        bts = [[Button.inline(f"🗑 {k} ({v['limit']})", f"del_{k}")] for k,v in caps.items()]
        bts.append([Button.inline("➕ Add New", "add_cap"), Button.inline("🔙 Back", "back_adm")])
        await event.edit("💹 **Manage Capacity**", buttons=bts)

    elif data == "add_cap":
        user_state[uid_str] = "add_cap"
        await event.respond("📝 Format: `+Code Rate Limit Time Pass`")

    elif data.startswith("del_"):
        db.child("capacity").child(data.split("_")[1]).remove()
        await event.answer("Deleted!")
        await send_admin_panel(event)

    elif data == "adm_set":
        await event.edit("⚙️ **Settings**", buttons=[
            [Button.inline("Backup CH", "set_bk"), Button.inline("Withdraw CH", "set_wd")],
            [Button.inline("Force CH", "set_fc"), Button.inline("Min Withdraw", "set_mw")],
            [Button.inline("Support", "set_sp"), Button.inline("🔙 Back", "back_adm")]
        ])
    
    elif data in ["set_bk", "set_wd", "set_fc", "set_mw", "set_sp"]:
        user_state[uid_str] = data
        await event.respond("📝 Enter Value:")

async def admin_input_handler(event, uid, text):
    st = user_state[uid]
    
    if st == "add_cap":
        try:
            p = text.split()
            db.child("capacity").child(p[0]).set({"rate": float(p[1]), "limit": int(p[2]), "time": int(p[3]), "pass": p[4]})
            await event.respond("✅ Added")
        except: await event.respond("❌ Error")
    
    elif st == "set_bk": set_config("backup_channel", int(text)); await event.respond("✅ Set")
    elif st == "set_wd": set_config("withdraw_channel", int(text)); await event.respond("✅ Set")
    elif st == "set_fc": set_config("force_channel", text); await event.respond("✅ Set")
    elif st == "set_mw": set_config("min_withdraw", float(text)); await event.respond("✅ Set")
    elif st == "set_sp": set_config("support_user", text); await event.respond("✅ Set")
    
    user_state.pop(uid)

if __name__ == '__main__':
    keep_alive()
    print("Bot Started...")
    bot.run_until_disconnected()
