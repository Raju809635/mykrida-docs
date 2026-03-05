# API Spec (v1)

Base URL: `/api/v1`

## Auth
- POST `/auth/register`
- POST `/auth/login`

## Users & Profiles
- GET `/users/me`
- GET `/profiles/:userId`
- PUT `/profiles/:userId`

## Sports & News
- GET `/sports`
- GET `/sports/:sportId`
- GET `/news`

## Competitions
- GET `/events`
- POST `/events`
- POST `/events/:id/register`

## Store
- GET `/products`
- GET `/products/:id`
- POST `/orders`
- GET `/orders/my`
