# Subwey

A small management app for a custom sandwich shop, built step by step during my Python course (2025-26): it starts as a console program with a layered architecture and ends as a **Flask** web app with a **SQLite** database, unit tests and a JSON API.

The name is a play on "Subway"; it is not related to the real chain. The app's interface and its internal documentation are in Spanish.

<p>
  <img src="docs/screenshots/sandwiches.jpg" alt="Sandwich list" width="420">
  <img src="docs/screenshots/new-sandwich.jpg" alt="New sandwich form" width="420">
</p>

## What it does

- **Ingredients:** create, view, restock, consume and delete ingredients with a price and a stock. Prices must be positive and the stock can't go below zero.
- **Sandwiches:** create a sandwich by picking ingredients and an author; its price is the sum of its ingredients. A **promotional** sandwich (a subclass, `BocadilloPromocion`) has a percentage discount. Sandwiches can be edited (name, ingredients, author, discount) and deleted.
- **Users:** create, edit and delete the users who author sandwiches. A user or ingredient that is still used by a sandwich can't be deleted.
- **Web interface** with Flask blueprints and Jinja2 templates: forms with validation, a confirmation page before deleting, flash messages, custom 404 and 500 pages, and a `/ayuda` page listing every route.
- **JSON API:** `GET /ingredientes/api`, `/bocadillos/api` and `/usuarios/api`, plus `/<name>` for a single item (404 with a JSON error if it doesn't exist).
- **Console menu** that uses the same services and database as the web.
- **Request logging** to `subwey.log`.

<p>
  <img src="docs/screenshots/ingredients.jpg" alt="Ingredient list" width="420">
  <img src="docs/screenshots/mobile.jpg" alt="Phone view" width="190">
</p>

## Architecture

The final version ([`proyecto/05-flask-05/`](proyecto/05-flask-05)) is split in four layers:

| Layer | Content |
|---|---|
| `domain/` | Entities with validation in their properties: `Ingrediente`, `Bocadillo`, `BocadilloPromocion` (inherits from `Bocadillo` and overrides the price), `Usuario` |
| `application/` | Services with the use cases, independent of how data is stored |
| `infrastructure/` | SQLite repositories and domain exceptions (`IngredienteDuplicadoError`, `IngredienteEnUsoError`…): database `IntegrityError`s are translated into domain errors |
| `presentation/` | Flask app (routes, templates) and the console menus |

**Database:** four tables (`ingredientes`, `usuarios`, `bocadillos` and the join table `bocadillo_ingredientes`) with foreign keys enabled, `CHECK` constraints on price and stock, and a column that tells normal and promotional sandwiches apart. All queries are parameterised.

**Tests:** 48 `unittest` tests for the entities and the repositories (each repository test runs against its own temporary database), with coverage reports.

## How it evolved

Each stage of the course is kept in its own folder, so the whole progression can be followed:

| Folder | Stage |
|---|---|
| [`01-capas`](proyecto/01-capas) | Console app split into layers, data in memory |
| [`02-documentando`](proyecto/02-documentando) | Docstrings, domain model, use cases and business rules |
| [`03-testing`](proyecto/03-testing) | Unit tests and coverage |
| [`04-sqlite`](proyecto/04-sqlite) | SQLite persistence and repository tests |
| [`05-flask-01`](proyecto/05-flask-01) … [`05-flask-05`](proyecto/05-flask-05) | Flask: routes, error handlers and logging, Jinja2 templates, forms, flash messages and JSON API |

The teacher's reviews of every stage (all graded 10/10 in the end) are in [`docs/course-reviews/`](docs/course-reviews), in Spanish.

## Running it

With Python (tested with 3.13), from the final version's folder:

```powershell
cd proyecto/05-flask-05
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r Subwey/requirements.txt
python crear_bd.py                  # creates subwey.db with sample data
python -m Subwey.presentation.app   # web app on http://127.0.0.1:5000
python -m unittest                  # tests
```

The app runs with Flask's debug mode on, which is meant for local development only.
