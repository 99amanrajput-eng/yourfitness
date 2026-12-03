# Your Fitness — REST API Documentation

Interactive Swagger UI is served at `http://localhost:5000/api/docs` when the backend is running.

Base URL: `http://localhost:5000/api`

All protected routes require `Authorization: Bearer <accessToken>`.

---

## Authentication (`/api/auth`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/register` | Public | Register a new user, hash password, issue access token & HTTP-only refresh cookie |
| `POST` | `/auth/login` | Public | Authenticate user and receive JWT access token + refresh cookie |
| `POST` | `/auth/logout` | Public | Revoke refresh token in PostgreSQL and clear cookie |
| `POST` | `/auth/refresh` | Cookie/Body | Rotate refresh token and issue new short-lived access token |
| `POST` | `/auth/verify-email` | Public | Verify email using verification token |
| `POST` | `/auth/forgot-password` | Public | Generate hashed reset token and send reset email |
| `POST` | `/auth/reset-password` | Public | Reset password and invalidate active refresh sessions |

---

## Users (`/api/users`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/users/me` | User | Get current authenticated user & profile |
| `PUT` | `/users/me` | User | Update profile info, avatar image, units, daily targets, notification preferences |
| `DELETE` | `/users/me` | User | Permanently delete user account & cascade records |
| `PUT` | `/users/me/password` | User | Change password after verifying current password |
| `GET` | `/users/me/notifications` | User | Fetch user notifications |
| `PUT` | `/users/me/notifications/:id/read` | User | Mark specific notification or `all` as read |

---

## Workouts (`/api/workouts`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/workouts` | User | List user workouts (filterable by `category`, `startDate`, `endDate`, `search`) |
| `POST` | `/workouts` | User | Create workout with nested exercises & sets; unlocks `FIRST_WORKOUT` badge |
| `GET` | `/workouts/:id` | User | Get workout details (ownership enforced) |
| `PUT` | `/workouts/:id` | User | Update workout, exercises, and sets |
| `DELETE` | `/workouts/:id` | User | Delete workout |
| `GET` | `/workouts/plans` | User | List weekly workout plans |
| `POST` | `/workouts/plans` | User | Create weekly workout plan |
| `DELETE` | `/workouts/plans/:id` | User | Delete weekly workout plan |

---

## Exercises (`/api/exercises`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/exercises` | User | Browse/search exercises filtered by `muscleGroup` & `difficulty` |
| `POST` | `/exercises` | User | Create custom exercise (or system exercise if Admin) |
| `PUT` | `/exercises/:id` | Owner/Admin | Update exercise |
| `DELETE` | `/exercises/:id` | Owner/Admin | Delete exercise |

---

## Nutrition (`/api/nutrition`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/nutrition/foods` | User | Search food database |
| `POST` | `/nutrition/foods` | User | Create food item |
| `DELETE` | `/nutrition/foods/:id` | Owner/Admin | Delete food item |
| `GET` | `/nutrition` | User | List logged meals (filterable by `date` and `mealType`) |
| `POST` | `/nutrition` | User | Log meal (`BREAKFAST`, `LUNCH`, `DINNER`, `SNACKS`) with items |
| `PUT` | `/nutrition/:id` | User | Update meal log |
| `DELETE` | `/nutrition/:id` | User | Delete meal log |

---

## Water Intake (`/api/water`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/water` | User | Get water logs, today total, and daily water goal |
| `POST` | `/water` | User | Log water intake (ml); unlocks `HYDRATION_HERO` badge when target met |
| `DELETE` | `/water/:id` | User | Delete an incorrect water entry |

---

## Body Metrics (`/api/metrics`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/metrics` | User | List historical body metrics & calculated BMI |
| `POST` | `/metrics` | User | Record weight, height, BMI, body fat %, chest/waist/hips/arms/legs |
| `PUT` | `/metrics/:id` | User | Update metric record |
| `DELETE` | `/metrics/:id` | User | Delete metric record |

---

## Daily Activity (`/api/activity`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/activity` | User | List daily step & active minute logs |
| `POST` | `/activity` | User | Upsert daily steps for a date (`YYYY-MM-DD`) |

---

## Goals & Achievements (`/api/goals`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/goals` | User | Get user goals + unlocked/locked achievement badges |
| `POST` | `/goals` | User | Create fitness goal or daily/weekly challenge |
| `PUT` | `/goals/:id` | User | Update goal progress; auto-completes & notifies when target met |
| `DELETE` | `/goals/:id` | User | Delete goal |

---

## Analytics (`/api/analytics`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/analytics/dashboard` | User | Live daily dashboard stats, streak, BMI, macros, and goals |
| `GET` | `/analytics/weekly` | User | Date-range daily series, weight progression, and personal records |
| `GET` | `/analytics/monthly` | User | 30-day weekly summaries and workout category breakdown |

---

## Admin (`/api/admin`) — *Requires `ADMIN` Role*

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/admin/dashboard` | Admin | Platform user counts, workout/food totals, categories, and settings |
| `GET` | `/admin/users` | Admin | List & search all users with activity counts |
| `PUT` | `/admin/users/:id/status` | Admin | Activate/deactivate user account or update role |
| `GET` | `/admin/reports` | Admin | Category workout summaries & most-logged exercises |
| `POST` | `/admin/categories` | Admin | Add workout category |
| `DELETE` | `/admin/categories/:id` | Admin | Remove workout category |
| `PUT` | `/admin/settings` | Admin | Update global application settings |
