# Lab 5: Scenario Questions (FoodShare)

**Name:** Upendra Khadka
**Module:** Software Engineering (CMP-N204-0)

**Student ID:** A00032662

---

## Question 1: User stories (restaurant / grocery store)

**Food listing**

1. As a restaurant or grocery store, I want to post my extra food with its expiry date, quantity and pickup location, so that people can see what is available and when they need to collect it.

2. As a restaurant or grocery store, I want to edit or delete a food listing, so that food that is already taken or expired is not shown on the site.

**Request and pickup**

3. As a restaurant or grocery store, I want to see the food requests and accept or decline them, so that I can choose who collects the food and avoid giving it to two people.

4. As a restaurant or grocery store, I want to agree a pickup time with the person who requested the food, so that the food is ready when they arrive and does not get wasted.

---

## Question 2: Wireframe

My hand-drawn wireframe is in `screenshots/lab5-wireframe.jpg`.

The page has:
- a header with the FoodShare name and Home / Login links
- a filter bar with "Near me", distance, category and max price
- a list of food cards, each with a picture, name, category, price, distance, expiry date and a Request button

The list and the price on each card help users find food they can afford. The "Near me" and distance filter help them find food they can walk to.

---

## Question 3: Stakeholders

**Stakeholders:** restaurants and grocery stores (donors), people and charities who collect food (receivers), administrators, the development team, the project sponsor, and food safety authorities / the local council.

**How I would involve them:** First, I would talk to donors and receivers with interviews and short surveys to find out what they need. I would show wireframes and early versions to a few real users and ask for feedback. Administrators and the sponsor would join sprint review meetings to see demos and say what they want changed. I would check with food safety authorities early so our expiry date rules follow the law. The development team would have short daily stand-up meetings to share progress.

---

## Question 4: Agile vs Waterfall

Agile and Waterfall both include requirements, design, coding and testing, and both try to deliver working software. The main difference is how they do it. Waterfall finishes each stage before starting the next one, and the requirements are fixed at the start, so changes later are expensive. Agile works in short sprints, delivers small working parts, and changes based on feedback. I think Agile is better for FoodShare. Donors, receivers and admins will only know what they really need after using the site, so requirements will change. A team of four can release food listing first, test it with users, then improve search and pickup. Nightwatch tests and GitHub Actions also fit Agile because they allow small, frequent and safe releases.

---

## Question 5: Team roles and responsibilities

| Role | What they do | Technology |
|---|---|---|
| Backend developer | Builds routes, user sign-up and login, and the food listing and request logic | Node.js, Express.js |
| Database developer | Designs the tables (users, food, requests, pickups) and writes the queries | MySQL |
| Frontend developer | Builds the pages for listing, search, filters and request forms, and styles them | Pug, HTML, CSS |
| Tester / DevOps | Writes automated tests and sets up the pipeline that tests and deploys the code | Nightwatch, GitHub Actions |

Everyone uses GitHub, reviews each other's code with pull requests, and joins the daily stand-ups. Roles can overlap, for example the backend and database developers can work together on queries.

---

## Question 6: Five tools that help team working

| Tool | Why it helps |
|---|---|
| GitHub | Stores the code, tracks changes, and supports code review and CI/CD with Actions |
| Jira (or Trello) | Tracks tasks and plans sprints |
| Slack (or Microsoft Teams) | Quick chat and messages between team members |
| Figma | Lets the team design and share wireframes together |
| Docker | Gives everyone the same development environment |