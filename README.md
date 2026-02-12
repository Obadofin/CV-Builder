# CV Builder App (Flutter)

## 📌 Overview

This project is a mobile CV builder application developed with Flutter to explore
how structured data can be transformed into a clean, user-friendly résumé creation experience.

The goal is not just to build a UI form, but to design a system that can:
- Manage structured CV data
- Scale to support templates and exports
- Separate business logic from presentation
- Simulate real-world product architecture

This repository is being used as a learning ground for applying
**clean architecture principles to mobile development.**

---

## ❓ Problem This Project Solves

Many lightweight CV builders are:
- UI-heavy but poorly structured internally
- Hard to extend (e.g., adding templates, export formats)
- Tightly coupled between UI and data logic

This project explores how to design a CV builder that is:
- Maintainable
- Extendable
- Architecturally clean
- Ready for backend or cloud sync in the future

---

## 🛠️ Tech Stack

- **Framework:** Flutter (Dart)
- **Architecture Style:** Layered / Clean Architecture (in progress)
- **State Handling:** Local state (will evolve to structured state management)
- **Data Handling:** Model-driven design
- **Version Control:** Git + GitHub

---

## 🏗️ Architecture Approach

Instead of designing screens first, development follows a **logic-first workflow**:

1. Define models and data structures  
2. Implement business logic (add/update/delete CV sections)  
3. Validate behaviour and data flow  
4. Then build UI on top of stable logic

This mirrors real production environments where systems must work
before they are styled.

---

## 📂 Project Structure (Evolving)

