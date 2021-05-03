Welcome to the baseball wiki!


## API

`GET /games or /`

```json
{
    "games" : [
        {
            "gameId": 1,
            "home": "Marvel",
            "away": "Captain"
        },
        {
            "gameId": 2,
            "home": "Tigers",
            "away": "Twins"
        },
        {
            "gameId": 3,
            "home": "Dodgers",
            "away": "Rockets"
        },
        {
            "gameId": 4,
            "home": "Pintos",
            "away": "Heros"
        }
    ]
}
```


`POST /games/:gameId/home/pitch`

`GET /games/:gameId`
```json
{
    "game": {
        "home": {
            "name": "Marvel",
            "score": 5,
            "players": [
                {
                    "name": "김광진",
                    "atBat": 1,
                    "hits": 1,
                    "out": 0,
                    "average": 1.000
                },
                {
                    "name": "이동규",
                    "atBat": 1,
                    "hits": 0,
                    "out": 1,
                    "average": 1.000
                },
                {
                    "name": "김진수",
                    "atBat": 1,
                    "hits": 0,
                    "out": 1,
                    "average": 1.000
                },
                {
                    "name": "류현진",
                    "atBat": 1,
                    "hits": 0,
                    "out": 1,
                    "average": 1.000
                },
            ],
            "pitcher": {
                "number": 3,
                "pitches": 39
            }
        },
        "away": {
            "name": "Captain",
            "score": 1,
            "players": [
                {
                    "name": "김광진",
                    "atBat": 1,
                    "hits": 1,
                    "out": 0,
                    "average": 1.000
                },
                {
                    "name": "이동규",
                    "atBat": 1,
                    "hits": 0,
                    "out": 1,
                    "average": 1.000
                },
                {
                    "name": "김진수",
                    "atBat": 1,
                    "hits": 0,
                    "out": 1,
                    "average": 1.000
                },
                {
                    "name": "류현진",
                    "atBat": 1,
                    "hits": 0,
                    "out": 1,
                    "average": 1.000
                },
                {
                    "name": "최동원",
                    "atBat": 1,
                    "hits": 0,
                    "out": 1,
                    "average": 1.000
                },
            ],
            "pitcher": {
                "number": 4,
                "pitches": 39
            }
        },
        "inning": 2,
        "state": "home",
        "batter": 3,
        "strike": 1,
        "ball": 0,
        "out": 2,
        "history": [
            {
                "pitch": "ball",
                "status": "1-2"
            }, 
            {
                "pitch": "ball",
                "status": "1-3"
            }, 
            {
                "pitch": "strike",
                "status": "2-3"
            }, 
        ],
        "inningScore": {
            "home": [1, 2, 2],
            "away": [1, 0, 0, 0]
        }
    }
 }

```