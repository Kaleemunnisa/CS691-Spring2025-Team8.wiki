# 🚀 Sprint Progress – PaceCart Capstone (CS 691 – Spring 2025 - Team 8)

---

### 🏁 Sprint 1 – Project Kickoff and Requirements Gathering (Jan 30 – Feb 12, 2025)
**Sprint Goal:** Identify objectives, setup repository, assign roles.

**Progress Summary:**
- Finalized the problem: Grocery recommendation based on sequential patterns
- Formed team and roles
- Created GitHub repository
- Drafted use cases and data schema

---

### 🏁 Sprint 2 – Database Setup and Backend Planning (Feb 13 – Feb 26, 2025)
**Sprint Goal:** Initialize database and backend recommendation logic.

**Progress Summary:**
- Designed MySQL schema
- Created all backend tables and relationships
- Built `app.py` routes for login/signup, cart, product views
- Developed early HUSPM logic and started Flask backend

**Team Roles:**
- Naga Sahithya: MySQL + Flask CRUD
- Meghana: HUSPM logic skeleton
- Saketh: Table creation & testing

---

### 🏁 Sprint 3 – Frontend Design and Backend Integration (Feb 27 – Mar 12, 2025)
**Sprint Goal:** Connect backend routes with styled frontend pages.

**Progress Summary:**
- Designed Tailwind-based UI for home, login, signup, and cart
- Connected category/product detail pages with dynamic data
- Implemented `recommendations` route from backend models
- Initial recommendation engine functional

**Team Roles:**
- Keerthi: Frontend and cart UI
- Naga Sahithya: Backend linking and Flask session handling

---

### 🏁 Sprint 4 – Deep Learning Model and Recommendation Refinement (Mar 13 – Mar 26, 2025)
**Sprint Goal:** Improve personalization using click and browsing history.

**Progress Summary:**
- Implemented deep learning utility score model
- Combined HUSPM + collaborative + content filtering in hybrid logic
- Browsing data logged, utility scores normalized

**Team Roles:**
- Meghana: TensorFlow-based score model
- Sahithya: Integration of browsing & click data

---

### 🏁 Sprint 5 – UI Improvements and Advanced Filtering (Mar 27 – Apr 9, 2025)
**Sprint Goal:** Make the website more intuitive and improve filters.

**Progress Summary:**
- Added sort by price, rating, clicks
- Implemented category dropdown
- Refined `recommend similar` and `recently viewed`

---

### 🏁 Sprint 6 – Profile, Rating, and Final Testing (Apr 10 – Apr 23, 2025)
**Sprint Goal:** Enable users to manage profile, rate orders, and fix bugs.

**Progress Summary:**
- Created editable `profile.html`
- Validated cart quantity update and flash messages

---

### 🏁 Sprint 7 – Final Deployment and Documentation (Apr 24 – May 5, 2025)
**Sprint Goal:** Wrap up, document, and deploy stable version.

**Progress Summary:**
- Final presentation submitted
- Created README, deployment manual, wiki
- All routes tested, project deployed locally