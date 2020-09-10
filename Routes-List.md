API Routes
| Route | Method | Description |
| :-----| :------| :---------- |
|`/api/users/signin` | Post | Finds user in Database by email, begins session with JWT| 
| `/api/users/signup` | Post | Creates User in database, begins session with JWT | 
| `/api/users/:<int:id>` | Get | Fetches Users information; JWT-Protected Route | 
| `/api/users/:<int:id>` | Patch | Updates User information on Settings Page | 
| `/api/users/delete_account` | Delete | Fetches User information according to JWT Identity, Removes User from Database |

Frontend Routes