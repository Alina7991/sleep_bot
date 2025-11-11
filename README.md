
**Готовый код**

```
import os
import telebot
import json
from datetime import datetime

SECRET_KEY = os.getenv("KEY")
API_TOKEN = os.getenv("API_TOKEN")
DATA_FILE = "sleep_data.json"

def login():
    global sleep_data
    input_secret_token = input("Введите секретный код: ")
    if input_secret_token != SECRET_KEY:
        print("Вы ввели неправильный ключ, доступ запрещен!")
        exit()
    else:
        print("Доступ открыт!")
        sleep_data = load_data()

def load_data():
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE, "r", encoding="utf-8") as file:
            return json.load(file)
    return {}

def save_data():
    global sleep_data
    with open(DATA_FILE, "w", encoding="utf-8") as file:
        json.dump(sleep_data, file, ensure_ascii=False, indent=4, default=str)

sleep_data = {}
login()
bot = telebot.TeleBot(API_TOKEN)


@bot.message_handler(commands=['start'])
def start(message):
    bot.send_message(message.chat.id, "Приветствую! Я буду помогать тебе отслеживать параметры сна. Используй команды /sleep, /wake, /quality и /notes.")

@bot.message_handler(commands=['sleep'])
def sleep(message):
    user_id = message.chat.id
    start_time = datetime.now()
    sleep_data[user_id] = {'sleep': start_time}
    save_data()
    bot.send_message(message.chat.id, "Спокойной ночи! Не забудь сообщить мне когда ты проснешься командой /wake")

@bot.message_handler(commands=['wake'])
def wake(message):
    user_id = message.chat.id
    if user_id in sleep_data and 'sleep' in sleep_data[user_id]:
        wake_time = datetime.now()
        sleep_time = sleep_data[user_id]['sleep']
        duration = wake_time - sleep_time
        sleep_data[user_id]['wake'] = wake_time
        sleep_data[user_id]['duration'] = duration
        save_data()

        bot.send_message(message.chat.id,
                         f"Доброе утро! Ты спал {duration}. Теперь ты можешь оценить качество сна командой /quality или оставить заметки с помощью команды /notes.")
    else:
        bot.send_message(message.chat.id,
                         "Я не нашел информацию о начале твоего сна. Используй команду /sleep перед сном.")


@bot.message_handler(commands=['quality'])
def quality(message):
    user_id = message.chat.id
    if user_id in sleep_data and 'duration' in sleep_data[user_id]:
        bot.send_message(message.chat.id, "Оцени качество своего сна от 1 до 10.")
        bot.register_next_step_handler(message, save_quality)
    else:
        bot.send_message(message.chat.id, "Сначала используй команды /sleep и /wake, чтобы я мог отслеживать твой сон.")

def save_quality(message):
    user_id = message.chat.id
    try:
        quality = int(message.text)
        if 1 <= quality <= 10:
            sleep_data[user_id]['quality'] = quality
            bot.send_message(message.chat.id, f"Ты оценил свой сон на {quality}/10. Спасибо!")
        else:
            bot.send_message(message.chat.id, "Оценка должна быть числом от 1 до 10. Попробуй снова.")
    except ValueError:
        bot.send_message(message.chat.id, "Пожалуйста, введи числовую оценку от 1 до 10.")

@bot.message_handler(commands=['notes'])
def notes(message):
    user_id = message.chat.id
    if user_id in sleep_data and 'duration' in sleep_data[user_id]:
        bot.send_message(message.chat.id, "Оставь заметку о своем сне.")
        bot.register_next_step_handler(message, save_note)
    else:
        bot.send_message(message.chat.id, "Сначала используй команды /sleep и /wake, чтобы я мог отслеживать твой сон.")

def save_note(message):
    user_id = message.chat.id
    note = message.text
    sleep_data[user_id]['note'] = note
    save_data()
    bot.send_message(message.chat.id, "Спасибо! Твоя заметка сохранена.")

bot.polling(none_stop=True)
```
