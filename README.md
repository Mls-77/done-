import random

a = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"  список символов

password = ""

for i in range(8):повторяем 8 раз
    password += random.choice(a)берём случайный символ

print(password)выводим результат
