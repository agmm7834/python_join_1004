Python’da `join()` — bu **stringlarni birlashtirish** uchun juda muhim metod. Ko‘pincha list, tuple yoki boshqa iterable ichidagi elementlarni **bitta stringga aylantirish** uchun ishlatiladi.

---

# 🔹 1. Eng oddiy misol

```python
words = ["Hello", "world"]
result = " ".join(words)

print(result)
```

👉 Natija:

```
Hello world
```

---

# 🔹 2. Vergul bilan birlashtirish

```python
items = ["apple", "banana", "cherry"]
result = ", ".join(items)

print(result)
```

👉 Natija:

```
apple, banana, cherry
```

---

# 🔹 3. Bo‘sh joysiz join

```python
chars = ["P", "Y", "T", "H", "O", "N"]
result = "".join(chars)

print(result)
```

👉 Natija:

```
PYTHON
```

---

# 🔹 4. Sonlar bilan ishlash (MUHIM!)

❗ `join()` faqat string bilan ishlaydi

```python
numbers = [1, 2, 3, 4]

result = ", ".join(map(str, numbers))
print(result)
```

👉 Natija:

```
1, 2, 3, 4
```

---

# 🔹 5. for loop bilan solishtirish

```python
words = ["I", "love", "Python"]

# noto‘g‘ri usul (sekin)
result = ""
for word in words:
    result += word + " "

print(result)

# to‘g‘ri usul (tez)
result = " ".join(words)
print(result)
```

---

# 🔹 6. Fayl yo‘lini yaratish (path)

```python
folders = ["home", "user", "documents"]
path = "/".join(folders)

print(path)
```

👉 Natija:

```
home/user/documents
```

---

# 🔹 7. Filtrlab join qilish

```python
words = ["Python", "", "Django", None, "API"]

result = " ".join([w for w in words if w])
print(result)
```

👉 Natija:

```
Python Django API
```

---

# 🔹 8. Harflarni ajratish

```python
word = "Python"

result = "-".join(word)
print(result)
```

👉 Natija:

```
P-y-t-h-o-n
```

---

# 🔹 9. Upper + join

```python
words = ["python", "backend", "api"]

result = " | ".join([w.upper() for w in words])
print(result)
```

👉 Natija:

```
PYTHON | BACKEND | API
```

---

# 🔹 10. Dictionary bilan join

```python
data = {"name": "Ali", "age": 20}

result = ", ".join(data.keys())
print(result)
```

👉 Natija:

```
name, age
```

---

# 🔹 11. Real loyiha misol (URL query)

```python
params = {"page": 1, "limit": 10}

query = "&".join([f"{k}={v}" for k, v in params.items()])
url = f"/api?{query}"

print(url)
```

👉 Natija:

```
/api?page=1&limit=10
```

---

# 🔹 12. CSV format yasash

```python
row = ["Ali", "20", "Tashkent"]

csv_line = ",".join(row)
print(csv_line)
```

---


# 🟢 Oddiy masalalar

1. Berilgan listni bitta stringga aylantir:

```python
["Hello", "world"]
```

👉 Natija: `"Hello world"`

---

2. So‘zlarni vergul bilan ajrat:

```python
["apple", "banana", "cherry"]
```

---

3. Harflarni birlashtir:

```python
["P", "y", "t", "h", "o", "n"]
```

---

4. List ichidagi elementlarni `" - "` bilan birlashtir:

```python
["A", "B", "C"]
```

---

5. Quyidagi stringni harflarga ajratib, `*` bilan birlashtir:

```python
"hello"
```

---

6. List ichidagi elementlarni yangi qatordan chiqar (`\n` bilan):

```python
["line1", "line2", "line3"]
```

---

7. Listdagi so‘zlarni `|` bilan birlashtir:

```python
["backend", "frontend", "devops"]
```

---

8. Bo‘sh listni join qil:

```python
[]
```

👉 Nima natija chiqadi?

---

9. Bitta elementli listni join qil:

```python
["Python"]
```

---

10. So‘zlarni bo‘sh joysiz qo‘sh:

```python
["I", "Love", "AI"]
```

---

# 🟡 11–20: O‘rtacha masalalar

11. Sonlarni stringga aylantirib, vergul bilan join qil:

```python
[1, 2, 3, 4, 5]
```

---

12. Faqat bo‘sh bo‘lmagan stringlarni join qil:

```python
["Python", "", "Django", "", "API"]
```

---

13. Listdagi barcha so‘zlarni **katta harfga o‘tkazib**, `" "` bilan join qil:

```python
["python", "backend", "api"]
```

---

14. Dictionary kalitlarini join qil:

```python
{"name": "Ali", "age": 20, "city": "Tashkent"}
```

---

15. URL query string yasang:

```python
{"page": 1, "limit": 10}
```

👉 Natija: `"page=1&limit=10"`

---

16. Har bir so‘z oldiga `#` qo‘yib join qil:

```python
["python", "django", "api"]
```

👉 Natija: `#python #django #api`

---

17. List ichidagi stringlarni teskari qilib join qil:

```python
["abc", "def", "ghi"]
```

---

18. Faqat uzunligi 3 dan katta bo‘lgan so‘zlarni join qil:

```python
["hi", "python", "js", "django"]
```

---

19. Harflar orasiga `"."` qo‘yib string yasang:

```python
"CODE"
```

---

20. Listdan fayl yo‘li (path) yasang:

```python
["home", "user", "downloads", "file.txt"]
```

👉 Natija: `"home/user/downloads/file.txt"`

---



