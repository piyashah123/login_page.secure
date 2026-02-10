# SecureAuth — Multi-Page Website

A modern, secure authentication system with a multi-page static website built with HTML, CSS, and JavaScript.

## Project Structure

```
login_page/
├── index.html              # Landing/Home page
├── home.html               # Home page (duplicate for navigation)
├── about.html              # About page
├── contact.html            # Contact page
├── login.html              # Login page (static/SPA mock)
├── register.html           # Registration page (static/SPA mock)
├── spa.html                # Single-page app with mock auth (localStorage)
├── css/
│   └── style.css           # Global responsive styles
├── js/
│   ├── auth.js             # Shared auth logic (login/register)
│   ├── spa.js              # SPA mock auth
│   └── validate.js         # Client-side validation
├── php/                    # Optional PHP backend
│   ├── db.php              # Database connection
│   ├── csrf.php            # CSRF protection
│   ├── validation.php      # Server-side validation
│   ├── login.php           # Login handler
│   ├── register.php        # Registration handler
│   └── logout.php          # Logout handler
└── README.md               # This file
```

## Quick Start

### Option 1: Static Website (No Server Required)
1. Open `index.html` in your browser
2. Navigate through Home, About, Contact pages
3. Click "Login" or "Register" to use the mock auth system
4. Data is stored in browser's `localStorage` (persists across sessions)

### Option 2: SPA Mock Auth
1. Open `spa.html` in your browser
2. Register a new account (stored in browser)
3. Log in with your registered credentials
4. Try logging out and logging back in

### Option 3: PHP Backend (Advanced)
If you want to use the PHP backend with a real database:

1. Create a MySQL database named `secure_login`
2. Create the `users` table:
```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  fullname VARCHAR(191) NOT NULL,
  username VARCHAR(100) NOT NULL UNIQUE,
  email VARCHAR(191) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  created_at DATETIME NOT NULL
);
```

3. (Optional) Create `failed_logins` table for rate-limiting:
```sql
CREATE TABLE failed_logins (
  id INT AUTO_INCREMENT PRIMARY KEY,
  identity VARCHAR(191),
  ip VARCHAR(45),
  attempted_at DATETIME NOT NULL
);
```

4. Update DB credentials in `php/db.php`
5. Place files in your webserver root (e.g., XAMPP `htdocs/`)
6. Open `index.php` in your browser

## Features

- **Responsive Design**: Works on desktop, tablet, and mobile
- **Client-Side Mock Auth**: Register and login using localStorage
- **Server-Side PHP Backend**: Optional secure backend with MySQL
- **CSRF Protection**: Tokens on all POST forms
- **Password Hashing**: Using `password_hash()` (PHP) or Web Crypto (JS)
- **Rate Limiting**: Simple brute-force protection (PHP backend)
- **Input Validation**: Server-side and client-side
- **Professional UI**: Modern styling with gradient hero and feature cards

## Pages

| Page | Purpose | Auth |
|------|---------|------|
| `index.html` / `home.html` | Landing page with hero & features | N/A |
| `about.html` | About the project & tech stack | N/A |
| `contact.html` | Contact form | N/A |
| `login.html` | Login (mock or PHP backend) | Mock/PHP |
| `register.html` | Registration (mock or PHP backend) | Mock/PHP |
| `spa.html` | Single-page app with full mock auth | Mock |

## Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Storage**: localStorage (mock) or MySQL (PHP backend)
- **Hashing**: Web Crypto API (JS) or `password_hash()` (PHP)
- **Security**: CSRF tokens, input validation, password hashing

## Security Notes

- Mock auth uses SHA-256 hashing via Web Crypto API
- PHP backend uses `password_hash()` with bcrypt
- All data for mock auth is stored locally in your browser
- For production: Use HTTPS, secure database credentials, enable rate-limiting
- Consider adding email verification, password reset, 2FA

## Usage Examples

### Register & Login (Mock)
1. Visit `login.html` or `register.html`
2. Fill in the form and submit
3. Data is stored in `localStorage['auth_users']`
4. No server needed — works offline

### Use PHP Backend
1. Set up MySQL database (see above)
2. Access `index.php`, `register.php`, etc.
3. Sessions are managed securely on the server

## Browser Compatibility

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Modern mobile browsers

## Development

To modify styles, edit `css/style.css`.
To modify auth logic, edit `js/auth.js` or `php/*.php`.

## License

Open source. Feel free to use and modify.

