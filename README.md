import telebot
from telebot import types
import threading
import time
from datetime import datetime, timedelta
from keep_alive import keep_alive  # For Flask server to keep bot alive on Replit

bot = telebot.TeleBot("8235063150:AAHJ36StNxzucvmuBatMjyfp-CkScmwOK80")

users = {}
ads_per_day = 40
tokens_per_ad = 300
referral_bonus_percent = 10
min_withdraw = 10000
admin_id = 5399380778  # Replace with your admin Telegram user ID

@bot.message_handler(commands=['start'])
def start(message):
    user_id = message.from_user.id
    ref = message.text.split(' ')[1] if len(message.text.split()) > 1 else None
    if user_id not in users:
        users[user_id] = {"balance": 0, "referred_by": ref, "ads_watched": 0}
        if ref and ref.isdigit() and int(ref) != user_id:
            referrer_id = int(ref)
            if referrer_id in users:
                bonus = int((tokens_per_ad * ads_per_day * referral_bonus_percent) / 100)
                users[referrer_id]["balance"] += bonus
                bot.send_message(referrer_id, f"🎉 You earned {bonus} SHIB tokens from your referral!")
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    markup.row("🎯 Ad Task", "👤 Profile")
    markup.row("💸 Refer", "📢 Withdraw")
    bot.send_message(user_id, "Welcome to the SHIB Ad Bot!", reply_markup=markup)

@bot.message_handler(func=lambda message: message.text == "🎯 Ad Task")
def ad_task(message):
    user_id = message.from_user.id
    user = users.get(user_id, {})
    if user.get("ads_watched", 0) >= ads_per_day:
        bot.send_message(user_id, "✅ You have already completed today's 40 ads.")
        return
    users[user_id]["balance"] += tokens_per_ad
    users[user_id]["ads_watched"] += 1
    bot.send_message(user_id, f"🎁 You earned {tokens_per_ad} SHIB tokens!\n✅ Total Ads Watched: {users[user_id]['ads_watched']}")

@bot.message_handler(func=lambda message: message.text == "👤 Profile")
def profile(message):
    user_id = message.from_user.id
    user = users.get(user_id, {"balance": 0, "ads_watched": 0})
    bot.send_message(user_id, f"👤 Your Balance: {user['balance']} SHIB\n📺 Ads Watched Today: {user['ads_watched']}")

@bot.message_handler(func=lambda message: message.text == "💸 Refer")
def refer(message):
    user_id = message.from_user.id
    bot.send_message(user_id, f"📢 Invite your friends!\nLink: https://t.me/FRIENDSCLUB5BOT?start={user_id}")

@bot.message_handler(func=lambda message: message.text == "📢 Withdraw")
def withdraw(message):
    user_id = message.from_user.id
    user = users.get(user_id, {})
    if user.get("balance", 0) < min_withdraw:
        bot.send_message(user_id, f"🚫 Minimum withdrawal amount is {min_withdraw} SHIB tokens.")
        return
    bot.send_message(user_id, "✅ Please send your Binance Pay ID or write 'Mobile Recharge'. Admin will contact you soon.")
    bot.send_message(admin_id, f"📥 Withdraw Request from {user_id}: {user.get('balance', 0)} SHIB tokens")

def reset_ads_daily():
    while True:
        now = datetime.now()
        next_reset = (now + timedelta(days=1)).replace(hour=0, minute=0, second=0, microsecond=0)
        seconds_until_reset = (next_reset - now).total_seconds()
        time.sleep(seconds_until_reset)
        for user_id in users:
            users[user_id]["ads_watched"] = 0
        print("🕛 Daily ads count reset at midnight.")

reset_thread = threading.Thread(target=reset_ads_daily, daemon=True)
reset_thread.start()

keep_alive()  # Start Flask server to keep the bot alive on Replit
bot.polling()
