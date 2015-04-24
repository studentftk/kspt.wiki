### Important!
If anywhere you will __not__ use parameter __socialToken__, you will receive __SecurityException__ and ERROR code at result. As well as if this is not the latest social token for the user, you'll also receive this exception and ERROR code.
**ALSO** you can everywhere receive different exceptions - ParseLong, IllegalArgument, ParseInt and others

### 1) /messages.get
> `https://studentftk.tk/messages.get?[from=<timestamp>]&type=[send|receive]&socialToken=<string>`

**Returns**: `OK and answer <array of JSON(Message)>`

Comment: [] - optional parameters

### 2) /user.get
> `https://studentftk.tk/user.get?id=<long>&socialToken=<string>`

**Returns**: `OK and answer <User> (unique)`

### 3) /messages.send
> `https://studentftk.tk/messages.send?destination=<long>&message=<string>&socialToken=<string>`

**Returns**: `OK and "" (clean page)`

### 4) /oauth
> `https://studentftk.tk/oauth?code=<string>`

**Returns**: `OK and "" (clean page)`

### 5) /checkins.get
> `https://studentftk.tk/checkins.get?id=<long>&[&count=<integer>]&socialToken=<string>`

**Returns**: `OK and <array of JSON(Checkin)>`

Comment: default count is 10

### 6)/checkin
> `https://studentftk.tk/checkin?idPlace=<long>&socialToken=<string>`

**Returns**: `OK and "" (clean page)`

### 7) /places.get
> `https://studentftk.tk/places.get?[id=<long>|type=<string>]&socialToken=<string>`

**Returns**: `OK and <array of JSON(Place)>`

//Comment: I don't know which type creator of this api wants, I've found just one = "teachCorp"; don't know what do they mean))

### 8) /users.get
> `https://studentftk.tk/users.get?[SocialTokens=<string>$<string>$...$<string>|ids <integer>$<integer>$...$<integer>]&socialToken=<string>`

**Returns**: `OK and <array of JSON(User)>`

Comment: values (social tokens or identificators) must be separated by $

### 9) /friends.get
> `https://studentftk.tk/friends.get?socialToken=<string>`

**returns**: `OK and <array of JSON(User)>`

Comment: maybe later we should add getting friends by id, not just own friends

### 10) /friends
> `https://studentftk.tk/friends?idVkFriend=<long>&op=[del|add|<nothing>]&socialToken=<string>`

**Returns**: `OK and "" (clean page)`

Comment: you could not to specify the _op_ parameter, then default operation is adding the friend (or for this reason you could specify op=add)

### 11) /comments.get
> `https://studentftk.tk/comments.get?[id=<long>|type=[places|news]&entityId=<integer>|<nothing>]&socialToken=<string>`

**Returns**: `OK and <array of JSON(Comment)>`

Comment: You have three ways to get comments: with comment ID, with entityId and type of entity (news or places) or the third way - specify just socialToken. TODO: specify id of user which comments you want to see

### 12) /comments
> `https://studentftk.tk/comments?op=[add|del]&type=[places|news]&entityId=<long>&head=<string>&text=<string>&socialToken=<string>[&previousComment=<long>]`

**Returns**: `OK and "" (clean page)`