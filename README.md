# Afnan 🌱

A web platform for plant lovers: a marketplace for plants and gardening tools, a community forum and blog, plant-care content, and an AI assistant that answers plant-care questions.

Built as a team project for a Software Engineering course at the Lebanese American University. Original repository: [Jad1406/Afnan](https://github.com/Jad1406/Afnan).

## Features

- **Accounts:** sign-up and login with hashed passwords (bcrypt) and JWT authentication.
- **Marketplace:** browse and sell products, add them to a cart, place orders, and leave product reviews.
- **Payments:** checkout through Stripe.
- **Community:** forum posts and a blog where users share their experience.
- **AI care assistant:** a chatbot built on the OpenAI API that answers plant-care questions.
- **Image uploads:** stored in Firebase Storage.

## My contributions

- Signup and login logic, and product reviews
- The marketplace: market page, plant cart, orders, and the sell flow
- The community section: forum posts and blog, and connecting the community APIs to the frontend
- The AI chatbot (OpenAI API)
- Reviewing and merging feature branches into `main`

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 19, React Router, Axios, Stripe Elements |
| Backend | Node.js, Express 5, Mongoose |
| Database | MongoDB |
| Auth | JWT, bcrypt |
| Services | OpenAI API, Stripe, Firebase Storage (via Multer uploads) |

## Project structure

```
Afnan/
├── Backend/    # Express API (entry point: app.js)
└── Frontend/   # React app (Create React App)
```

## Running locally

You need Node.js and a MongoDB database, plus your own OpenAI, Stripe and Firebase credentials in a `.env` file inside `Backend/`.

```bash
# Backend
cd Backend
npm install
npm start          # runs app.js with nodemon

# Frontend (in a second terminal)
cd Frontend
npm install
npm start          # opens the app at http://localhost:3000
```

## Screenshots
<img width="1280" height="690" alt="image" src="https://github.com/user-attachments/assets/6d83ebbb-4221-41ca-a7aa-c604f7cdbbd4" />
<img width="843" height="737" alt="image" src="https://github.com/user-attachments/assets/3aba0662-3666-4c8a-8f78-a66df83e800a" />
<img width="1280" height="619" alt="image" src="https://github.com/user-attachments/assets/a5f25f7f-bed6-4d79-a3f7-6ae35b5f64c6" />
<img width="1280" height="655" alt="image" src="https://github.com/user-attachments/assets/992094be-eab6-46c8-bdf8-f8ee539f72c7" />
<img width="1280" height="556" alt="image" src="https://github.com/user-attachments/assets/4346b9f9-fd08-4650-a99b-fd2cbc8427ed" />
<img width="1280" height="561" alt="image" src="https://github.com/user-attachments/assets/abfbf291-09a8-4170-944f-e3105c67d885" />
<img width="1280" height="772" alt="image" src="https://github.com/user-attachments/assets/95f62f19-078f-4750-8ee1-13026244c788" />


<!-- Add 2–4 screenshots here: the marketplace, the community page, and the AI assistant -->
