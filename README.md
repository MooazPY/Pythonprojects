# Python projects

A collection of the Python projects and exercises I built while learning. Each folder is standalone, with its own code and, where it needs one, its own `requirements.txt`.

| Folder | What it is | Stack |
| :--- | :--- | :--- |
| [`bots/quran_bot`](./bots/quran_bot) | Discord bot that posts a random Mushaf page from a public Quran API once a day, and answers lookup commands. Runs as a systemd service on my EC2 instance. | discord.py, aiohttp, Docker |
| [`bots/arabic_mod_bot`](./bots/arabic_mod_bot) | The moderation bot, also published on its own at [haris-bot](https://github.com/MooazPY/haris-bot) | discord.py, aiohttp, SQLite |
| [`Workout_Tracking`](./Workout_Tracking) | Takes a sentence like "ran 3 km and did 20 push-ups" and logs it to a Google Sheet | Nutritionix API, Sheety, requests |
| [`ISS_Tracker`](./ISS_Tracker) | Checks where the ISS is and emails me when it will pass overhead at night | requests, SMTP |
| [`WebScraping`](./WebScraping) | Scraper that walks a multi-page listing and dumps the result to a file | BeautifulSoup4 |
| [`Password_Manager`](./Password_Manager) | Desktop password manager with a master password, search, and clipboard clearing | Tkinter, JSON, encryption |
| [`Caesar_Cipher`](./Caesar_Cipher) | Shift cipher encode/decode | Python |
| [`Coffee_Machine_System`](./Coffee_Machine_System) | Coffee machine simulation: coins, stock and state transitions | Python OOP |
| [`Quizzler`](./Quizzler) | Quiz app pulling questions from the Open Trivia Database | Tkinter, requests |
| [`Snake_Game`](./Snake_Game) | Snake | Turtle |
| [`Pong_game`](./Pong_game) | Pong | Turtle |
| [`Turtle_Crossing`](./Turtle_Crossing) | Frogger-style crossing game | Turtle |
| [`Turtles_Race`](./Turtles_Race) | Turtle race simulation | Turtle |
| [`Hangman_Game`](./Hangman_Game) | Hangman in the terminal | Python |
| [`Higher-Lower Game`](./Higher-Lower%20Game) | Higher/lower guessing game | Python |
| [`US_states`](./US_states) | Map quiz: name the US state | Pandas, Turtle |
| [`Hirst_Painting`](./Hirst_Painting) | Extracts colours from an image and paints a dot grid | colorgram |

## Stack

Python 3, requests, BeautifulSoup4, Pandas, Tkinter, Turtle, discord.py, aiohttp, pytest.

## Running a folder

```bash
git clone https://github.com/MooazPY/Pythonprojects.git
cd Pythonprojects

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r Workout_Tracking/requirements.txt   # or the folder you want
python Workout_Tracking/main.py
```

Some folders need API keys or an email account (Nutritionix, Sheety, the SMTP account in `ISS_Tracker`). Each one reads them from its own environment or config file, and none are committed here.

## Notes

- This is a learning collection, not a library: the code style and structure differ from folder to folder.
- The two bots are the parts that ran for real, on my own server.
