# fittaom-bot
AI Telegram bot for food calorie tracking and nutrition analysis
import os
import asyncio
from aiogram import Bot, Dispatcher, F
from aiogram.filters import CommandStart
from aiogram.types import Message

TOKEN = os.getenv("BOT_TOKEN")

bot = Bot(token=TOKEN)
dp = Dispatcher()


@dp.message(CommandStart())
async def start(message: Message):
    await message.answer(
        "🍽 Salom! Ovqat rasmini yuboring.\nMen kaloriyasini hisoblayman."
    )


@dp.message(F.photo)
async def photo_handler(message: Message):
    await message.answer("📷 Ovqat analiz qilinyapti...")

    await message.answer(
        "🍛 Ovqat topildi\n\n"
        "🔥 Kaloriya: 520 kcal\n"
        "🥩 Protein: 18g\n"
        "🍞 Carbs: 60g\n"
        "🧈 Fat: 19g\n\n"
        "⚠️ Hozircha test rejimi"
    )


async def main():
    await dp.start_polling(bot)


if __name__ == "__main__":
    asyncio.run(main())
