Player data is intended to be set up similar to that of _The Sims_ or _Wayward_, with different concerns being represented by a numeric value. Most concerns like 'hunger' etc will have a base value of 100, which will reduce over time or as a result of certain activities to 0, unless the player takes remedial actions.

Educational skills are different, in that their numeric value begins at 0 and can increase upwards over time, depending on actions undertaken by the player. At the start of a new game, the player would initially have an empty educational array, and new skills would be pushed to that array over the course of the game.

````
{
  "player": {
    "health": 100,
    "energy": 100,
    "nourishment": 100,
    "hydration": 100,
    "hygiene": 100,
    "comfort": 100,
    "education": [
      {
        "skill": "reading",
        "title": "Literacy",
        "progress": 10,
        "maxProgress": 200
      },
      {
        "skill": "unarmed",
        "title": "Brawling",
        "progress": 5,
        "maxProgress": 500
      }
    ]
  }
}
````