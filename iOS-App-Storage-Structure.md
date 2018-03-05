This is the data structure interface stored in the iOS app

## user 
```js
{
 user: {
 	auth: {
 		isOnBoarded: boolean,
 		isRegistered: boolean,
 		useTouchId: boolean,
 		password: string,
 		userToken: string 
 	},
 	items: [item]
 } 
}
```

# item
```js
{
	id: number,
	trackerID: string,
	name: string,
	image: string, //base64
	locations: [location],
}
```
# location
```js
{
	coordinate: {
		latituede: number,
		longitude: number,
	},
	savedTime: timeStamp 
}
```