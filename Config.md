Config files are to be stored in the `./configs` directory. The format for a config file is as follows:

### Required fields:
- `username`: the username for your account
- `password`: the password for your account
- `provider`: google or ptc

### Optional fields:
- `allow_scrap`: allows the bot to transfer Pokemon for candy
- `start_point`: the GPS coordinates from which to start. In the format: `[latitude, longitude, optional label]`
- `trash_items`: items you would like to be discarded to prevent your bag from being filled with things you don't want/need

### Example config:
```javascript
{
	"username": "username/email address",
	"password": "password",
	"provider": "google",
	"allow_scrap": true,
	"start_point": [40.783893, -73.966074, "Central Park"],
	"trash_items": [
		"Potion",
		"Super Potion",
		"Hyper Potion",
		"Max Potion",
		"Revive",
		"Razz Berry"
	]
}
```