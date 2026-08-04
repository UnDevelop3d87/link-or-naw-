# link-or-naw-
Dating application in the 93722 zip code
from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel
from typing import List
import asyncpg

app = FastAPI()

# Database connection pool setup (In production, manage via lifespans)
DB_DSN = "postgresql://user:password@localhost:5432/dating_app"

async def get_db_pool():
    if not hasattr(app, "db_pool"):
        app.db_pool = await asyncpg.create_pool(DB_DSN)
    return app.db_pool

# Data structure representing the clean profile payload sent to the app
class ProfileResponse(BaseModel):
    id: str
    display_name: str
    bio: str
    age: int
    matching_reason: str
    identities: List[str]
    photo_url: str = "https://cdn.yourapp.com/default.jpg" # Placeholder path

@app.get("/api/v1/discovery/{user_id}", response_model=List[ProfileResponse])
async def get_discovery_feed(user_id: str, pool = Depends(get_db_pool)):
    query = """
        SELECT 
            u.id::text, 
            u.display_name, 
            u.bio, 
            EXTRACT(YEAR FROM AGE(u.date_of_birth))::int AS age,
            ARRAY_AGG(t.tag_name) AS identities,
            -- Find the first shared tag to populate the "Why you are matching" top banner
            (
                SELECT inner_t.tag_name 
                FROM user_identities inner_ui
                JOIN tags inner_t ON inner_ui.tag_id = inner_t.id
                WHERE inner_ui.user_id = u.id 
                  AND inner_ui.tag_id = ANY(p.target_identities)
                LIMIT 1
            ) AS primary_shared_tag
        FROM users u
        JOIN user_identities ui ON u.id = ui.user_id
        JOIN tags t ON ui.tag_id = t.id
        JOIN user_preferences p ON p.user_id = $1
        WHERE 
            u.is_verified = TRUE 
            AND u.id != $1
            AND EXTRACT(YEAR FROM AGE(u.date_of_birth)) BETWEEN p.min_age AND p.max_age
            AND ui.tag_id = ANY(p.target_identities)
            -- Exclude profiles already swiped/interacted with
            AND u.id NOT IN (
                SELECT user_to FROM connections WHERE user_from = $1
            )
        GROUP BY u.id, p.user_id, p.target_identities
        -- Non-bias shuffling engine: recent active users mixed with random seed distribution
        ORDER BY u.last_active DESC, RANDOM()
        LIMIT 10;
    """
    
    async with pool.acquire() as connection:
        rows = await connection.fetch(query, user_id)
        
    feed = []
    for row in rows:
        # Generate the copy for the top "Substance-First" Banner dynamically
        shared_attribute = row['primary_shared_tag'] or "Aligned Values"
        banner_text = f"Matched because you both value: {shared_attribute}"
        
        feed.append(
            ProfileResponse(
                id=row['id'],
                display_name=row['display_name'],
                bio=row['bio'],
                age=row['age'],
                matching_reason=banner_text,
                identities=row['identities']
            )
        )
        
    return feed

