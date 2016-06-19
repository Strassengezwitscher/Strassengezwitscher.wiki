**Bold means required**

## MapObject
- name: String (default = unbenannt)
- active: Bool (default = false)
- **location**: String
- **location_lat**: Double
- **location_long**: Double

## FacebookPage (inherits from MapObject)
- **facebook_id**: String
- notes: String
- facebooklikestatistic_set: _FacebookLikeStatistic_ (one FacebookPage has many FacebookLikeStatistics)
- events: _Event_ (many FacebookPages have many Events)
 
## FacebookLikeStatistic
- **date**: Date
- **like_count**: Unsigned Integer

## Event (inherits from MapObject)
- **date**: Date
- repetition_cycle: String (default = unbekannter Rhythmus)
- organizer: String
- type: String
- url: Link
- counter_event: Bool (default = false)
- coverage: Bool
- participants: String