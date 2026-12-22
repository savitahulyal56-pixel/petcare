# 🐾 PawCare

PawCare is a pet care app prototype for dog and cat owners: sign up, add pet details, track feeding, health, grooming, exercise and training, set reminders, save records and view progress in one place.

> **Status:** UI/UX prototype. The screens are clickable, but there is no backend yet.

---

## Table of Contents

- [Features](#features)
- [User Flow](#user-flow)
- [Screens](#screens)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)

---

## Features

- **Sign up and login** with validation on every field
- **Account verification** with a 4-digit code
- **Pet profile**: name, age, breed and photo
- **Pet type selection**: dog, cat or other
- **Home dashboard** with eight care sections:
  - Daily Care: feeding, water and toilet
  - Food & Nutrition: schedule and diet
  - Health Care: vaccinations and vet checkups
  - Grooming: bath, brushing and nail care
  - Exercise & Activities: walking and playtime
  - Training & Behaviour: basic training and habits
  - Emergency Help: find the nearest vet
  - Reminders: medicine and appointment alerts
- **Save pet care records** in one tap
- **Pet progress** overview with an overall score and a bar for each care area

---

## User Flow

```
Start
  ↓
Open Pet Care App
  ↓
Sign Up / Login
  ↓
Add Pet Details (name, age, breed, photo)
  ↓
Select Pet Type (Dog / Cat / Other)
  ↓
Home Dashboard
  ├── Daily Care            → Feeding, water, toilet
  ├── Food & Nutrition      → Food schedule & diet
  ├── Health Care           → Vaccination & vet checkup
  ├── Grooming              → Bath, brushing, nail care
  ├── Exercise & Activities → Walking & playtime
  ├── Training & Behaviour  → Basic training & habits
  ├── Emergency Help        → Find nearest vet
  └── Reminders             → Medicine & appointment alerts
  ↓
Save Pet Care Records
  ↓
View Pet Progress
  ↓
End
```

---

## Screens

| # | Screen | File |
|---|--------|------|
| 1 | Splash, Login, Add Pet, Pet Type, Dashboard | `petcare-screens.html` |
| 2 | Sign Up, Verify, Add Pet, Pet Type, Success | `petcare-signup.html` |
| 3 | Final success page | `petcare-success.html` |
| 4 | Save Pet Care Records | `petcare-save-records.html` |
| 5 | Records saved (image) | `records-saved-successful.png` |
| 6 | Pet Progress (image) | `pet-progress.png` |

To show screenshots here, put the images in an `images/` folder and add lines like:

```markdown
![Records saved](images/records-saved-successful.png)
![Pet progress](images/pet-progress.png)
```

---

## Getting Started

No installation is needed. The screens are plain HTML files.

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git

# 2. Go into the project folder
cd <your-repo-name>

# 3. Open any screen in your browser
open petcare-screens.html        # macOS
start petcare-screens.html       # Windows
xdg-open petcare-screens.html    # Linux
```

Use the **Next screen** and **Back** buttons on each page to move through the flow.

---

## Project Structure

```
PawCare/
├── petcare-screens.html         # Splash → Login → Pet details → Pet type → Dashboard
├── petcare-signup.html          # Sign up → Verify → Pet details → Pet type → Success
├── petcare-success.html         # Final success page
├── petcare-save-records.html    # Save Pet Care Records screen
├── images/
│   ├── records-saved-successful.png
│   └── pet-progress.png
└── README.md
```

Adjust the names above if your repository is organised differently.

---

## Tech Stack

- HTML5
- CSS3, with light and dark theme support
- JavaScript (vanilla)

---

## Future Improvements

- Backend with real authentication and a database
- Push notifications for reminders
- Map-based nearest vet finder
- Support for multiple pets per account
- Screens for each of the eight dashboard sections
- Charts for long-term progress tracking

---

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a pull request

---

## License

This project is licensed under the MIT License. Add a `LICENSE` file to the repository, or change this section if you use a different license.
