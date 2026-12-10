# Personacle

Personacle is an early-stage personality-profile project. It asks a person a set of questions and builds a profile from their answers. The idea is to explore how a profile could be presented differently for different settings, such as education and the workplace, instead of one fixed report for every situation.

> **Status:** research and development prototype (2023). Personacle has **not** been scientifically validated as a psychometric instrument. Using it for real decisions about people would first require proper validation, including reliability and validity testing with a larger and more varied group.

## What it measures

The question bank (71 items in the seed data) covers two groups of categories:

- **Temperament:** melancholic, phlegmatic, choleric and sanguine.
- **Personality traits (Big Five):** openness to experience, conscientiousness, extraversion, agreeableness and neuroticism.

Each question is answered on a scale (for example 1 to 5). Some items are reverse-scored.

## How the result is calculated

1. Each answer is turned into a percentage of its scale: `|score − min| / |max − min|`, flipped for reverse-scored items.
2. Percentages are averaged within each category.
3. The result reports a score for each trait and the strongest temperament.

A result is only produced once every question has been answered. Answers can be changed before that.

## How it was built

| Part | Technology |
|---|---|
| API (this repository) | Laravel 10, PHP 8.1+, Laravel Sanctum, Laravel Breeze (API), MySQL |
| Front end (submodule `personacle-breeze-next`) | Next.js and React |

Main API routes (all require a signed-in user):

| Route | Purpose |
|---|---|
| `GET /api/user/unanswered_questions` | Questions the user has not answered yet |
| `/api/user/answers` | Save and update answers |
| `GET /api/user/results` | The profile, once all questions are answered |
| `/api/questions`, `/api/categories` | Question bank and categories |
| `GET /api/categories/{category}/questions` | Questions in one category |

## How the project came about

- **Research first.** The project began with reading and surveys, to understand where a profile like this might be useful and what people expected from it.
- **Paper prototype.** The profile was written and tested on paper before any code. What we learned from that testing shaped the questions and categories.
- **Web application.** The concept was then built as a web application.

**Who did what:** Chigozie Richards Ikuru led the research, surveys, paper prototype and documentation, and worked on the application. The application code was written mainly by his younger brother.

## Running it locally

Requirements: PHP 8.1+, Composer, MySQL, Node.js.

```bash
git clone --recurse-submodules https://github.com/Richmelody/personacle.git
cd personacle
composer install
cp .env.example .env          # set DB_DATABASE, DB_USERNAME, DB_PASSWORD
php artisan key:generate
php artisan migrate --seed    # creates tables and loads the categories and questions
php artisan serve             # API on http://localhost:8000
```

Front end (in another terminal):

```bash
cd personacle-breeze-next
npm install
npm run dev                   # http://localhost:3000 (matches FRONTEND_URL in .env)
```

## Case study

A short write-up of the project is on the author's portfolio: https://chigozieikuru.online/projects/personacle.html
