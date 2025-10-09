# Daily Skill Tracker

A simple, single-page web app built with **HTML, CSS, and JavaScript** to help you track your daily learning and productivity tasks.

---

## 🌟 Overview

This project provides a clean and minimal interface to help you **track daily tasks** with checkboxes. The tasks are **static** (the same every day), and only the **checkbox states** are dynamic — they save locally for the current date and reset automatically the next day.

You can use it to manage a consistent daily learning schedule — for example:

* Practicing C# for 45 minutes
* Working on React + TypeScript for 3 hours
* Studying UI/UX concepts
* Doing SQL, CSS, and JavaScript practice
* Completing small personal or work-related activities like cooking, cleaning, or watching a show

  ## Snippet
<img width="1272" height="888" alt="skills_tracker" src="https://github.com/user-attachments/assets/405c71e4-1976-4d2c-ba8e-fd967de5ed5f" />

---

## 🧩 Features

* ✅ **Static Task List:** Fixed daily tasks with predefined durations.
* 💾 **Local Storage Saving:** Your checked tasks are saved for the current date.
* 🔁 **Daily Reset:** Checkboxes automatically reset when a new day starts.
* 📊 **Progress Tracker:** Displays how many tasks you’ve completed and a progress bar.
* 📋 **Export Functionality:** Copy your completed tasks to the clipboard with one click.
* 🧹 **Clear Button:** Quickly uncheck all boxes for a fresh start.
* 🕓 **Lightweight and Fast:** No dependencies — just pure HTML, CSS, and vanilla JavaScript.

---

## 🖥️ How to Use

1. **Download or copy** the contents of `daily-skill-tracker.html`.
2. Save it as `index.html` on your computer.
3. **Open it in your browser.**
4. Check off tasks as you complete them throughout your day.
5. Your progress will automatically save locally until midnight.

---

## 🗂️ Project Structure

```
project-folder/
│
├── index.html      # Main single-page application
└── README.md       # Project documentation
```

---

## 🧠 How It Works

* Each checkbox has a `data-id` attribute to uniquely identify it.
* When you check or uncheck a box, the app saves the state in your browser’s `localStorage` under the current date.
* Every midnight (or if the page is reloaded on a new day), the app detects the date change and resets all tasks.

---

## 🚀 Future Improvements

Possible features to add next:

* 📅 Weekly summary to track consistency.
* ⚙️ Editable or customizable task list.
* 🎨 UI enhancements (themes, icons, animations).
* ☁️ Optional cloud sync for cross-device progress tracking.

---

## 📄 License

This project is open-source and free to use for personal learning and productivity purposes.
