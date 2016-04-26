## MapObject
- name: String
- active: Bool
- locationLong: Double
- locationLat: Double

## FacebookPage (inherits from MapObject)
- linkToFacebook: Link
- likeStatistics: FacebookLikeStatistic (one FacebookPage has many FacebookLikeStatistics)
- events: Event (many FacebookPages have many Events)
 
## FacebookLikeStatistic
- date: Date
- likeCount: Unsigned Integer

## Event (inherits from MapObject)
- date: Date
- repetitionCycle: String
- organizer: String
- type: String
- link: Link
- counterEvent: Bool
- coverage: Bool
- detailPage: Link