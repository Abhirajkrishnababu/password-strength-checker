# Password Strength Checker  
A simple front-end web tool to evaluate the strength of a password in real time.

## 📋 Features  
- Real-time password strength evaluation using Regular Expressions  
- Lowercase, uppercase, number, special character & minimum 8 characters checks  
- Dynamic strength bar with colour feedback  
- Instant visual cues for each criteria  

## 🛠️ Implementation  
- HTML, CSS & JavaScript only (no backend)  
- Uses `input` event listener on the password field  
- Uses RegEx patterns:
  - `[a-z]` for lowercase  
  - `[A-Z]` for uppercase  
  - `\d` for digits  
  - `[^A-Za-z0-9]` for special characters  
- Strength bar width & colour are adjusted depending on how many conditions are met  
- Criteria list displays ✓ or ✗ live based on checks

## 🚀 Live Demo  
(once GitHub Pages is enabled, will show the URL here)  
> https://abhirajkrishnababu.github.io/password-strength-checker/

## 📁 Getting Started  
1. Clone the repo  
   ```bash
   git clone https://github.com/Abhirajkrishnababu/password-strength-checker.git
