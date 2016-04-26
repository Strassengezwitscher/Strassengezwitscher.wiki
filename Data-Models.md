**Bold means required**

## MapObject
- **name**: String
- **active**: Bool (default = false)
- **locationLong**: Double
- **locationLat**: Double

## FacebookPage (inherits from MapObject)
- **linkToFacebook**: Link
- likeStatistics: _FacebookLikeStatistic_ (one FacebookPage has many FacebookLikeStatistics)
- events: _Event_ (many FacebookPages have many Events)
 
## FacebookLikeStatistic
- **date**: Date
- **likeCount**: Unsigned Integer

## Event (inherits from MapObject)
- **date**: Date
- repetitionCycle: String (default = unbekannter Rhythmus)
- **organizer**: String
- **type**: String
- linkToEvent: Link (default = null)
- counterEvent: Bool (default = false)
- **coverage**: Bool
- (detailPage: Link)