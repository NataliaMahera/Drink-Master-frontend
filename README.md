# Drink Master

A team-built cocktail recipe app: browse popular drinks, filter by name, category and ingredient, save favourites and publish your own recipes with a photo.

**[Live demo](https://r3enox.github.io/Drink-Master/)** · [Backend repo](https://github.com/NataliaMahera/Drink-Master-backend)

![Drink Master demo](public/readme/app-animation.gif)

## My part

I owned the entry flow of the app:

- **Welcome, Sign Up and Sign In pages** with routing (`/welcome`, `/signup`, `/signin`) and responsive layout
- **Auth forms** (`SignInForm`, `SignUpForm`) built with React Hook Form
- **Shared UI and motion:** the loader, the typing-text animation and the reusable buttons used across the app (Add drink, See more, Add to favourites, Delete, header nav links, Follow us)
- The project README

## Features

- Popular drinks by category on the home page
- Search with combined filters by name, category and ingredient, with pagination
- Add-drink form with a photo upload and ingredient list
- Favourites and "My drinks" collections per user
- Email and Google sign-in, with access and refresh tokens
- Dark and light theme, remembered between visits
- English and Ukrainian interface

## Stack

**Frontend:** React 18 · Vite · Redux Toolkit · redux-persist · React Router · React Hook Form · i18next · styled-components · Tailwind CSS · Axios

**Backend:** Node.js · Express · MongoDB · Cloudinary · Swagger

## Run locally

```bash
git clone https://github.com/NataliaMahera/Drink-Master-frontend.git
cd Drink-Master-frontend
npm install
npm run dev
```

The app talks to the deployed API on Render, so the first request after a pause can take up to a minute while the server wakes up.
