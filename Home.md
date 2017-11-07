Welcome to the craft_demo wiki!

## Basic URL Construction
> GET  http://localhost:8080/twitter_api/

###Authentication
> ldap

###Returns
> { JSON response }

## App Details
| Detail | Value | Description |
|---|---|---|
| App Class| AppResource | Class having all the app end points |
| Service Class | Twitter | Singleton Class having the store and all required services |
| LDAP Auth Config Class | WebSecurityConfig | Class to handle all the auth configs |
| Auth Filter | springSecurityFilterChain | Filter to auth all the requests |
| Bootstrap App Class | UserResource | Class to bootstrap in-memory db |

## API Endpoints

| Endpoint | Description |
|---|---|
| / | login and return the ordered paginated feeds |
| /tweet | Post a tweet for the logged-in user |
| /follow/{followee} | Add a followee to logged-in user |
| /unfollow/{followee} | Remove a followee for logged-in user |

##Demo

### Step 1
Start the server.

### Step 2 
Bootstrap the in-memory db
1. curl -X POST "http://localhost:8080/twitter_api/user/ben/username/Ben"
2. curl -X POST "http://localhost:8080/twitter_api/user/ankit/username/Ankit"
3. curl -X POST "http://localhost:8080/twitter_api/user/ankit/tweet" -d "Hiii"
4. curl -X POST "http://localhost:8080/twitter_api/user/ankit/tweet" -d "Hiii Again"
5. curl -X POST "http://localhost:8080/twitter_api/user/ankit/tweet" -d "bye"
6. curl -X POST "http://localhost:8080/twitter_api/user/ben/follow/ankit"

> Above calls is to add the users ankit and ben. Ankit posted some tweets. Ben started following ankit.

### Step 3 
Open app in any browser. It will redirect to the login page. login with user Ben. username:ben and password:benspassword

> localhost:8080/twitter_api/

### Step 4 
After login response:
					{
		
		    "tweetfeeds": [
		        {
		            "userId": "ankit",
		            "userName": "Ankit",
		            "tweetValue": "bye"
		        },
		        {
		            "userId": "ankit",
		            "userName": "Ankit",
		            "tweetValue": "Hiii Again"
		        },
		        {
		            "userId": "ankit",
		            "userName": "Ankit",
		            "tweetValue": "Hiii"
		        }
		    ]
		
		}

### Step 5 
Paginated Response:

>http://localhost:8080/twitter_api/?start=1&count=1

		{
		
		    "tweetfeeds": [
		        {
		            "userId": "ankit",
		            "userName": "Ankit",
		            "tweetValue": "Hiii Again"
		        }
		    ]
		
		}
