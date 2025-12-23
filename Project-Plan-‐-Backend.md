# 1. Models & Schemas

## 1.1 Users
|name|type|description|
|----|----|-----------|
|user_id|Primary Key|primary identifier for the user table|
|username|String|User's login name|
|email|email|Unique email to create a user's account|
|password_hash|String|Hashed password. Stored encrypted|
|role|enum|User's permission / access level to the webapp|

## 1.2 Films
|name|type|description|
|----|----|-----------|
|film_id|Primary Key|primary identifier for the films table|
|title|String|Name of the film|
|release_year|Date|Year-Month-Day format release of the movie.|
|director|String|Name of the person who directed the film|
|description|String|What is the movie about?|

## 1.3 Genres

## 1.4 Film Genres

## 1.5 Watchlist

## 1.6 Reviews

# 2. Backend Architecture
## 2.1 Routes and layout
Host front end web server on Render.
Use Node.js, React to develop the front-end web application.
Compatible with Mobile and PC devices

## 2.2 Data Models (Frontend View)
User
Movies
Crew
Watchlist

## 2.3 Permissions and Rules
- User
- Admin

## 2.4 API Contract (Request and Response body format)
Auth Routes
User Routes
Movie Routes
Watchlist Routes

## 2.5 Code Style Guide

This project follows the Google JavaScript Style Guide: https://google.github.io/styleguide/jsguide.html

Style is enforced with ESLint (eslint-config-google) and formatting is handled by Prettier. ESLint is configured to defer formatting rules to Prettier to avoid conflicts.

For our API documentation we will use Swagger: https://swagger.io/docs/

### 2.5.1 Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.