# Multilingual Wordle

A desktop [Wordle](https://www.nytimes.com/games/wordle/index.html) clone in Python and [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter). Guess the 5-letter word in six tries.

![English UI](assets/app_screenshot_en.jpeg)

[Demo video](assets/demo.mp4)

## Features

- **Languages:** English, Norwegian, Ukrainian. The interface and the word list both switch.
- **Themes:** Classic Dark/Light, High Contrast Dark/Light, Midnight Blue & Rose, Blush & Teal.
- **On-screen keyboard:** optional. It shows which letters you've used and can be used to type.
- **Guess checks:** warns about invalid or repeated words.

## Run

```bash
pip install customtkinter
python main.py
```

## Project layout

```
main.py         # the whole game: UI, themes, translations, game logic
dictionaries/   # word lists, one CSV per language
assets/         # screenshots and demo video
```

## Screenshots

| Norwegian | Ukrainian |
|---|---|
| ![Norwegian UI](assets/app_screenshot_no.jpeg) | ![Ukrainian UI](assets/app_screenshot_ua.jpeg) |
