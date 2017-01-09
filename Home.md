# Messages

## Sample
`{`
  `"event": "EVENT_NAME",`
  `"data": { /* event arguments */ }`
`}`

## Match start
{
  "event": "match_start",
  "data": {
    "name": "A",
    "config": {
      "roundLimit": 5,
      "turnLimit": 150,
      "players": {
        "A": 128,
        "B": 128
      },
      "map": {
        "width": 7,
        "height": 7,
        "treasureCount": 5
      },
      "treasureValue": 8
    }
  }
}

## Round start
{
  "event": "round_start",
  "data": {
    "bluePlayer": "B",
    "bluePlayerBudget": 128,
    "bluePlayerDirection": "Horizontal",
    "redPlayer": "A",
    "redPlayerBudget": 128,
    "redPlayerDirection": "Vertical",
    "map": [{
      "islands": [[1, 2], [1, 3], [6, 1], [6, 4], [5, 3], [3, 2], [5, 4]],
      "treasures": [[1, 3]]
    }, {
      "islands": [[2, 3], [4, 5], [3, 1], [4, 4], [0, 4], [3, 4], [6, 0]],
      "treasures": [[0, 4]]
    }, {
      "islands": [[0, 5], [4, 3], [5, 1], [3, 5], [6, 2], [5, 6], [2, 1]],
      "treasures": [[6, 2]]
    }, {
      "islands": [[3, 6], [4, 1], [4, 0], [4, 6], [2, 2], [6, 6], [1, 4]],
      "treasures": [[4, 6], [6, 6]]
    }, {
      "islands": [[2, 4], [1, 0], [5, 0], [2, 5], [3, 0], [0, 2], [3, 3]],
      "treasures": []
    }, {
      "islands": [[6, 3], [5, 5], [2, 0], [1, 5], [1, 6], [4, 2], [5, 2]],
      "treasures": []
    }, {
      "islands": [[0, 3], [6, 5], [0, 1], [0, 6], [1, 1], [2, 6], [0, 0]],
      "treasures": []
    }],
    "round": 1
  }
}

## Bidding starts
{
  "event": "bid",
  "data": {
    "budgets": {
      "A": 128,
      "B": 128
    },
    "countryIndex": 0,
    "turn": 1,
    "round": 1
  }
}

## Bid responses
{
  "amount": 10,
  "island": [3, 2]
}

{
  "pass": true
}

## Turn ends
{
  "event": "turn_end",
  "data": {
    "state": {
      "highBidder": "A",
      "bids": {
        "A": {
          "pass": false,
          "amount": 10,
          "island": [3, 2]
        },
        "B": {
          "pass": true,
          "amount": 0,
          "island": [0, 0]
        }
      },
      "ownedBy": {
        "A": [[3, 2]]
      },
      "budgets": {
        "A": 118,
        "B": 128
      }
    },
    "turn": 1,
    "round": 1
  }
}

## Round ends
{
  "event": "round_end",
  "data": {
    "rankings": {
      "B": 1,
      "A": 2
    },
    "round": 1
  }
}

## Match ends
{
  "event": "match_end",
  "data": {
    "rankings": {
      "B": 1,
      "A": 2
    }
  }
}