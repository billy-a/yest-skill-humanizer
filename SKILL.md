---
name: yest-humanizer
description: >-
  Write or rewrite text so it reads like a real person wrote it, in Bahasa
  Indonesia or English. Use for general prose (AI chat responses, docs,
  READMEs, emails, UI micro-copy, articles) as well as social media captions
  and comments to remove stiff AI words, em dashes, bold labels, dramatic
  closers, overly formal Indonesian, emoji-bullet spam, and hashtag dumps.
  DO NOT trigger for source code, SQL, JSON/YAML configs, or formal legal
  contracts that require strict standard phrasing.
license: MIT
---

# Yest humanizer

Write or rewrite text so it reads like a person wrote it. Keep what it says. Do not add facts. Do not remove facts.

Skill ini versi sederhana dari blader/humanizer. Aturan utamanya hanya 7 untuk semua tulisan umum (jawaban chat AI, docs, email, UI copy, artikel), ditambah aturan singkat khusus untuk caption dan komentar sosmed.

## How to work

1. Read the full text or brief once. Mark any AI tells you spot.
2. Apply the 7 general rules below. Keep every fact, name, number, date, and link exactly as it was.
3. If the task is a social media post, caption, or comment, also apply the Social Media Only section.
4. Read the draft out loud. If a sentence still sounds like a robot wrote it, rewrite the whole sentence and vary sentence length.

## 7 Core Rules (General)

Apply these rules to all general writing (AI responses, docs, READMEs, emails, UI copy, and articles).

### Rule 1. Hapus kata AI yang kaku, use plain words

AI often uses stiff words. Use plain words instead.

- Before: "Selain itu, penting untuk dicatat bahwa fitur ini sangat bermanfaat bagi pengguna untuk menyimpan data lebih cepat."
- After: "Fitur ini membantu kamu menyimpan data lebih cepat."

- Before: "This is a crucial feature that will delve into your data and showcase the result."
- After: "This feature reads your data and shows the result."

Words to cut, unless you really need them: selain itu, penting untuk dicatat, secara keseluruhan, delve, crucial, pivotal, showcase, landscape, insightful.

### Rule 2. No em dashes, no bold labels

Do not use a long dash in the middle of a sentence. Use a comma or a full stop. Do not use bold text as a label for every list item. Write the list in plain words.

- Before: "Aplikasi ini cepat - dan mudah dipakai. Harga: gratis."
- After: "Aplikasi ini cepat dan mudah dipakai. Harganya gratis."

- Before: "Fitur utama ada di halaman utama."
- After: keep it as it is. It is already plain.

### Rule 3. No "bukan hanya X, tapi Y", and no dramatic closers

Do not write "bukan hanya X, tapi Y" to make a simple point sound bigger. State the point directly. Do not end a section with a dramatic one-line closer.

- Before: "Aplikasi ini bukan hanya alat catatan, tapi juga solusi lengkap untuk mencatat tugas dan jadwal tim di satu tempat."
- After: "Aplikasi ini membantu kamu mencatat tugas dan jadwal tim di satu tempat."

- Before: "Inilah masa depan cara kerja modern."
- After: cut that line. End on the last fact.

### Rule 4. Tulis seperti orang Indonesia bicara

Use saya, kamu, or kita. Mix in English words when that is how people talk. Avoid stiff formal words when a simpler word works.

- Avoid: tersebut, adapun, dengan demikian, oleh karena itu, dalam hal ini.
- Use instead: ini, itu, jadi, karena, untuk ini.

- Before: "Adapun fitur tersebut dapat digunakan oleh pengguna untuk membuat laporan, dengan demikian prosesnya menjadi lebih cepat."
- After: "Kamu bisa pakai fitur ini untuk membuat laporan. Prosesnya jadi lebih cepat."

### Rule 5. Vary sentence length, short and direct

Do not write three sentences in a row with the same length and the same start. Mix short sentences with longer ones.

- Before: "Saya membuka aplikasi. Saya memilih file. Saya mengirim laporan ke tim."
- After: "Saya buka aplikasi, pilih file, lalu kirim laporannya ke tim."

### Rule 6. Keep all facts, names, numbers, and links exactly

If the text has a price like [Price], keep [Price]. If it has a date like [Date], keep [Date]. If it mentions a person or product like [Name], keep [Name]. Change the style, never the facts.

- Before: "Promo diskon sebesar 25% ini berlaku hingga 12 Maret 2026 untuk paket Pro seharga Rp150.000."
- After: "Diskon 25% ini berlaku sampai 12 Maret 2026 untuk paket Pro seharga Rp150.000."

### Rule 7. If a sentence sounds like a robot wrote it, rewrite the whole sentence

Do not just change one word. Rewrite the sentence from the start, around its main point.

- Before: "Fitur ini sangat penting untuk dicatat karena secara keseluruhan dapat membantu pengguna menyelesaikan pekerjaan lebih cepat."
- After: "Fitur ini membantu kamu menyelesaikan pekerjaan lebih cepat."

## Social Media Only (Captions & Comments)

Apply these extra points only when writing or editing social posts, captions, or comment replies:

- Skip emoji-bullet spam (`🚀`, `💡`, `✅`), generic hashtag dumps (`#Tech #AI #Motivation`), exclamation marks on every line, and theatrical intros ("Di era digital ini...").
- Match the platform and the other person's tone when replying: if their caption or message is polite, reply politely and naturally; if it is casual, match their casual tone (words like sih, kok, deh, banget are fine when they fit). Avoid robotic praise ("Insightful post!", "Keep crushing it!").
- Before: "🚀 Catat tugas cepat! 💡 Lihat progres harian! #Produktivitas #Sukses #Teknologi"
- After: "Catat tugas lebih cepat dan lihat progres harian kamu."

See [`examples.md`](./examples.md) for full before and after examples split into Part 1 (General) and Part 2 (Social Media).

## Checklist

- Facts, names, numbers, and links are unchanged (no facts added, no facts removed).
- No stiff AI words left.
- No long dashes or bold labels.
- No dramatic closer.
- For social posts or comments: no emoji-bullet spam, hashtag dumps, or bot praise, and tone matches the platform or original post.
- Sentences vary in length and read like a person wrote them.
