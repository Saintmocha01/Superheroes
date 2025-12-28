# Flask Superhero API

API for managing heroes, powers, and their relationships.

## Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Setup database
flask db init
flask db migrate -m "Initial migration"
flask db upgrade

# 3. Add sample data
python seed.py

# 4. Run the app
python app.py
```

Server runs at `http://localhost:5555`

## API Endpoints

- `GET /heroes` - Get all heroes
- `GET /heroes/:id` - Get hero with powers
- `GET /powers` - Get all powers
- `GET /powers/:id` - Get single power
- `PATCH /powers/:id` - Update power description (min 20 chars)
- `POST /hero_powers` - Create hero-power link (strength: Strong/Weak/Average)

