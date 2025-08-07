# My Portfolio

A responsive portfolio website showcasing frontend development skills.

## Features

- Responsive design
- Contact form with Web3Forms integration
- Smooth animations and transitions
- Modern UI/UX

## Web3Forms Setup

The contact form uses Web3Forms for form submission. If the form is not working:

### 1. Get a New Access Key
1. Go to [Web3Forms](https://web3forms.com/)
2. Click "Get Access Key"
3. Enter your email address
4. Check your email for the access key
5. Replace the access key in `index.html` line 387

### 2. Current Access Key Issues
The current access key `a12a1ac9-0575-4ef4-8461-6d494ba1ac5a` may be:
- Expired
- Invalid
- Rate limited

### 3. Testing the Form
1. Open `test-web3forms.html` in your browser
2. Fill out the test form
3. Check browser console for error messages
4. If successful, you'll see a success message

### 4. Common Issues
- **CORS errors**: The form now uses proper `application/x-www-form-urlencoded` content type
- **Invalid access key**: Get a new key from Web3Forms
- **Network issues**: Check your internet connection
- **Spam protection**: The form includes a honeypot field

## File Structure

```
My Portfolio/
├── index.html              # Main portfolio page
├── assets/
│   ├── CSS/
│   │   └── style.css      # Main stylesheet
│   ├── JS/
│   │   └── script.js      # JavaScript functionality
│   ├── Images/
│   │   └── Portfolio.png  # Portfolio image
│   └── Libraries/
│       ├── css/
│       │   └── bootstrap.min.css
│       └── js/
│           └── bootstrap.bundle.min.js
└── test-web3forms.html    # Test file for Web3Forms
```

## Recent Updates

- Added message sending animation
- Fixed Web3Forms integration issues
- Improved error handling and debugging
- Added honeypot field for spam protection 