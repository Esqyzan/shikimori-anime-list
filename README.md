# 🌸 Shikimori Anime List

> A complete snapshot of **every anime title** listed on [Shikimori.one](https://shikimori.one) — captured on **March 11, 2026**.

---

## 📖 About

[Shikimori.one](https://shikimori.one) is one of the largest Russian-language anime & manga databases and community platforms. It is comparable to MyAnimeList and AniDB, hosting tens of thousands of anime entries along with ratings, reviews, episode tracking, and an active community.

This repository preserves a **full list of all anime titles** available on Shikimori as of the snapshot date. It can be used for:

- 🔍 Offline search and reference
- 🤖 Machine learning / NLP datasets
- 📊 Data analysis and statistics
- 🛠️ Building tools, bots, or applications around anime metadata

---

## 📁 Repository Structure

```
shikimori_anime_list/
└── titles.txt        # Plain-text list of all anime titles, one per line
```

---

## 📄 Data Format

The file `titles.txt` contains anime titles in plain text format — **one title per line**.

**Example:**
```
Naruto
Bleach
One Piece
Attack on Titan
Fullmetal Alchemist: Brotherhood
...
```

---

## 🚀 Usage

### Clone the repository

```bash
git clone https://github.com/Esqyzan/shikimori_anime_list.git
cd shikimori_anime_list
```

### Count total titles

```bash
wc -l titles.txt
```

### Search for a specific title

```bash
grep -i "naruto" titles.txt
```

### Load in Python

```python
with open("titles.txt", "r", encoding="utf-8") as f:
    titles = [line.strip() for line in f if line.strip()]

print(f"Total anime titles: {len(titles)}")
```

---

## 📊 Stats

| Property        | Value                        |
|-----------------|------------------------------|
| 📅 Snapshot Date | March 11, 2026               |
| 🌐 Source        | [shikimori.one](https://shikimori.one) |
| 📄 Format        | Plain text (`.txt`)          |
| 🗂️ Encoding      | UTF-8                        |

---

## 📜 License

This project is provided for **educational and research purposes** only. All anime title data belongs to their respective copyright holders. Shikimori.one is the original source of this data.

---

## 🤝 Contributing

Feel free to open an issue or pull request if you'd like to suggest improvements — such as adding metadata (IDs, genres, years) or providing the data in additional formats (CSV, JSON, etc.).

---

<p align="center">
  Made with ❤️ for the anime community
</p>