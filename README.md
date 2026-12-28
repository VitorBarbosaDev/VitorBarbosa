# 🕹️ Vitor Barbosa — Personal Site & Portfolio

> *"Hi, I'm Vitor! I'm a game developer and software engineer living the indie dev life—building games, tinkering with code, writing devlogs, and doing what I love (while hopefully getting paid for software development along the way!)."*

Welcome to the repository for my personal portfolio and blog site! ✨

I built this space from scratch to showcase my full-stack and game development endeavors, share devlogs, and document my journey creating indie games and software.

---

## 🚀 About the Site

This website is custom-crafted to be fast, responsive, and completely content-managed via Django:

- **🎮 Project Showcase:** Deep dives into my game development projects and full-stack software applications with trailers, screenshots, galleries, and live demo / download links.
- **📝 Devlog & Blog:** Interactive devlogs featuring rich media, gameplay GIFs, YouTube video breakdowns, and reader likes/views tracking.
- **✨ Dark Indie Theme:** Sleek, retro-modern dark UI built for developers and gamers alike.
- **🛡️ Secure & Robust:** Powered by Django with Two-Factor Authentication (MFA/TOTP) protecting the admin panel and Supabase PostgreSQL with Row Level Security.

---

## 🛠️ Built With

- **Backend:** Python / [Django 4.2](https://www.djangoproject.com/)
- **Frontend:** Bootstrap 5, Custom CSS, jQuery, Font Awesome
- **Database:** PostgreSQL ([Supabase](https://supabase.com/))
- **Media & Storage:** [Cloudinary](https://cloudinary.com/) (Media assets & screenshots) & WhiteNoise (Static files)
- **Deployment:** [Heroku](https://www.heroku.com/) / Gunicorn

---

## 💻 Running Locally

If you'd like to check out the code or run it on your machine:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/vitorbarbosadev/VitorBarbosa.git
   cd VitorBarbosa
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv myenv
   # Windows (PowerShell):
   .\myenv\Scripts\Activate.ps1
   # macOS / Linux:
   source myenv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables:**
   Create an `env.py` file in the project root with the necessary keys (`SECRET_KEY`, `DEVELOPMENT="True"`, etc.).

5. **Run migrations & start the dev server:**
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```
   Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser!

---

## 👾 Connect & Play

- **Portfolio:** [vitorbarbosadev.com](https://vitorbarbosadev.com)
- **GitHub:** [@vitorbarbosadev](https://github.com/vitorbarbosadev)
- **Itch.io:** Check out my indie games and prototypes on [itch.io](https://itch.io)!

---

*Thanks for stopping by! Happy coding and happy gaming! 🎮✨*
