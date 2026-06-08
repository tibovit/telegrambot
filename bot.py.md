import os

from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup

from telegram.ext import ApplicationBuilder, CommandHandler, CallbackQueryHandler, ContextTypes



TOKEN = os.getenv("TOKEN")



async def start(update: Update, context: ContextTypes.DEFAULT\_TYPE):

&#x20;   keyboard = \[

&#x20;       \[InlineKeyboardButton("📱 Telefonlar", callback\_data="telefon")]

&#x20;   ]



&#x20;   await update.message.reply\_text(

&#x20;       "📦 Menü:",

&#x20;       reply\_markup=InlineKeyboardMarkup(keyboard)

&#x20;   )



async def button(update: Update, context: ContextTypes.DEFAULT\_TYPE):

&#x20;   q = update.callback\_query

&#x20;   await q.answer()



&#x20;   if q.data == "telefon":

&#x20;       await q.edit\_message\_text("📱 iPhone 15\\n📱 Samsung S24")



app = ApplicationBuilder().token(TOKEN).build()



app.add\_handler(CommandHandler("start", start))

app.add\_handler(CallbackQueryHandler(button))



app.run\_polling()

