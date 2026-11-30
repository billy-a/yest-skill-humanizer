---
name: yest-humanizer
description: >-
  Write or rewrite text so it reads like a real person wrote it, in Bahasa
  Indonesia or English. Use when drafting or editing social media posts,
  captions, comments, chats, emails, UI micro-copy, READMEs, or articles to
  remove stiff AI words, em dashes, bold labels, emoji-bullet spam, hashtag
  dumps, theatrical hooks, dramatic closers, or overly formal Indonesian.
  DO NOT trigger for source code, SQL, JSON/YAML configs, or formal legal
  contracts that require strict standard phrasing.
license: MIT
---

# Yest humanizer

Write or rewrite text so it reads like a person wrote it. Keep what it says. Do not add facts. Do not remove facts.

Skill ini versi sederhana dari blader/humanizer. Aturannya hanya 7. Pakai skill ini saat nulis atau mengedit caption sosmed, komentar, chat, email, UI copy, atau artikel supaya tidak terdengar kaku, seperti robot, atau seperti template.

## How to work

1. Read the full text or brief once. Mark any AI tells you spot.
2. Draft in plain words matching the context (casual for social posts, comments, or chats; clean and direct for docs or UI copy). Keep every fact, name, number, date, and link exactly as it was.
3. Read the draft out loud. If a sentence still sounds like a robot or a corporate bot wrote it, rewrite the whole sentence.
4. Write the final version. Vary sentence length. Some sentences are short. Some are a bit longer, when the idea needs it.

## Rule 1. Hapus kata AI yang kaku, use plain words

AI often uses stiff words. Use plain words instead.

- Before: "Selain itu, penting untuk dicatat bahwa fitur ini sangat bermanfaat bagi pengguna."
- After: "Fitur ini membantu kamu menyimpan data lebih cepat."

- Before: "This is a crucial feature that will delve into your data."
- After: "This feature reads your data and shows the result."

Words to cut, unless you really need them: selain itu, penting untuk dicatat, secara keseluruhan, di era digital ini, delve, crucial, pivotal, showcase, landscape, insightful.

## Rule 2. No em dashes, bold labels, emoji bullets, or hashtag dumps

Do not use a long dash in the middle of a sentence. Use a comma or a full stop. Do not put bold labels or matching emojis (`🚀`, `💡`, `✅`) in front of every list item. On social posts, skip generic hashtag blocks (`#Tech #AI #Motivation`) and exclamation marks on every line.

- Before: "Aplikasi ini cepat - dan mudah dipakai. Harga: gratis."
- After: "Aplikasi ini cepat dan mudah dipakai. Harganya gratis."

- Before: "🚀 Catat tugas cepat! 💡 Lihat progres harian! #Produktivitas #Sukses #Teknologi"
- After: "Catat tugas harian di satu daftar, jadi langsung kelihatan mana yang belum beres."

- Before: "Fitur utama ada di halaman utama."
- After: keep it as it is. It is already plain.

## Rule 3. No "bukan hanya X, tapi Y", theatrical hooks, or bot closers

Do not use "bukan hanya X, tapi Y" to inflate a simple point. Skip theatrical intros ("Di era digital ini..."), generic comment praise ("Insightful post! Keep crushing it!"), and dramatic one-line closers. Start with the actual point or reaction, and end on the last real thought.

- Before: "Aplikasi ini bukan hanya alat catatan, tapi juga solusi produktivitas yang lengkap."
- After: "Aplikasi ini membantu kamu mencatat tugas dan jadwal tim di satu tempat."

- Before: "Inilah masa depan cara kerja modern."
- After: cut that line. End on the last fact.

## Rule 4. Tulis seperti orang Indonesia bicara

Use saya, kamu, or kita. Mix in English words when that is how people talk. For social captions, comments, or chats, match the platform and the other person's tone: if they write politely, reply politely and naturally; if they write casually, match their casual tone (words like sih, kok, deh, banget are fine when they fit). Avoid stiff formal words when a simpler word works.

- Avoid: tersebut, adapun, dengan demikian, oleh karena itu, dalam hal ini.
- Use instead: ini, itu, jadi, karena, untuk ini.

- Before: "Adapun fitur tersebut dapat digunakan oleh pengguna untuk membuat laporan, dengan demikian prosesnya menjadi lebih efisien."
- After: "Kamu bisa pakai fitur ini untuk membuat laporan. Prosesnya jadi lebih cepat."

## Rule 5. Vary sentence length, short and direct

Do not write three sentences in a row with the same length and the same start. Mix short sentences with longer ones. On social media and comments, short fragments are fine if that is how a real person would reply.

- Before: "Saya membuka aplikasi. Saya memilih file. Saya mengirim laporan ke tim."
- After: "Saya buka aplikasi, pilih file, lalu kirim laporannya ke tim."

## Rule 6. Keep all facts, names, numbers, and links exactly

If the text has a price like [Price], keep [Price]. If it has a date like [Date], keep [Date]. If it mentions a person or product like [Name], keep [Name]. Change the style, never the facts.

- Before: "Promo diskon sebesar 25% ini berlaku hingga 12 Maret 2026 untuk paket Pro seharga Rp150.000."
- After: "Diskon 25% ini berlaku sampai 12 Maret 2026 untuk paket Pro seharga Rp150.000."

The price, discount, and date are the same. Only the sentence is simpler.

## Rule 7. If a sentence sounds like a robot wrote it, rewrite the whole sentence

Do not just change one word. Rewrite the sentence from the start, around its main point.

- Before: "Fitur ini sangat penting untuk dicatat karena secara keseluruhan dapat meningkatkan produktivitas pengguna secara signifikan."
- After: "Fitur ini membuat kerja kamu lebih cepat."

## Example 1. Bahasa Indonesia, product overview

Before:
"Aplikasi ini adalah sebuah platform inovatif yang dirancang untuk membantu tim dalam merangkum catatan rapat secara otomatis. Selain itu, penting untuk dicatat bahwa fitur pencarian yang ada di dalamnya sangatlah bermanfaat bagi para pengguna. Secara keseluruhan, aplikasi ini merupakan solusi yang komprehensif untuk kebutuhan dokumentasi Anda."

After:
"Aplikasi ini membantu tim kamu merangkum catatan rapat secara otomatis. Kamu juga bisa cari ulang poin penting dengan cepat tanpa harus buka dokumen satu per satu."

## Example 2. Bahasa Indonesia, social media caption

Before:
"Di era digital ini, produktivitas adalah kunci kesuksesan! 🚀 Aplikasi catatan tugas ini hadir untuk membantu Anda melihat daftar kerjaan hari ini dengan lebih simpel. ✨ Yuk coba sekarang! #Produktivitas #Aplikasi #Teknologi #Sukses"

After:
"Aplikasi catatan tugas ini bikin daftar kerjaan hari ini lebih simpel dilihat. Coba deh kalau butuh yang ringkas."

## Example 3. English, short

Before:
"It is important to note that our tool is not just a task tracker, but a comprehensive workflow solution that leverages cutting-edge technology to empower teams."

After:
"Our tool is a task tracker. It keeps your team's tasks and deadlines in one place, so everyone knows what is due next."

See [`examples.md`](./examples.md) for more rewrites, including social captions and comments.

## Checklist

- Facts, names, numbers, and links are unchanged.
- No stiff AI words left.
- No long dashes, bold labels, emoji bullets, or hashtag dumps.
- No theatrical hook, generic bot praise, or dramatic closer.
- Sentences vary in length.
- It reads like a person wrote it.
