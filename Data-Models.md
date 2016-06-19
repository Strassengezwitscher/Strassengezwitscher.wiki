**Bold means required**

## MapObject
- **name**: String (default = unbenannt)
- **active**: Bool (default = false)
- **location**: String
- **locationLong**: Double
- **locationLat**: Double

## FacebookPage (inherits from MapObject)
- **facebook_id**: String
- notes: String
- likeStatistics: _FacebookLikeStatistic_ (one FacebookPage has many FacebookLikeStatistics)
- events: _Event_ (many FacebookPages have many Events)
 
## FacebookLikeStatistic
- **date**: Date
- **likeCount**: Unsigned Integer

## Event (inherits from MapObject)
- **date**: Date
- repetitionCycle: String (default = unbekannter Rhythmus)
- organizer: String
- type: String
- url: Link
- counterEvent: Bool (default = false)
- coverage: Bool
- participants: String