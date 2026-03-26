# snapchat1212
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Snapchat Plus</title>
<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #000, #1a1a1a);
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
.container {
  width: 360px;
  background: #111;
  border-radius: 25px;
  padding: 25px;
  color: white;
  text-align: center;
  box-shadow: 0 10px 40px rgba(0,0,0,0.6);
}
.logo { font-size: 45px; }
.title { color: #FFFC00; font-size: 22px; margin-bottom: 15px; }
.tabs button {
  width: 48%; padding: 10px; margin: 2px; border: none; border-radius: 10px;
  background: #222; color: white; cursor: pointer;
}
.active { background: #FFFC00; color: black; }
input {
  width: 100%; padding: 12px; margin: 8px 0; border-radius: 10px;
  border: none; background: #222; color: white;
}
.btn {
  width: 100%; padding: 12px; background: #FFFC00; border: none; border-radius: 10px;
  margin-top: 10px; cursor: pointer; font-weight: bold;
}
.google {
  background: white; color: black; margin-top: 10px; padding: 10px; border-radius: 10px; cursor: pointer;
}
</style>
</head>

<body>
<div class="container">
  <div class="logo">👻</div>
  <div class="title">Snapchat Plus</div>

  <div class="tabs">
    <button id="loginBtn" class="active" onclick="showTab('login')">Login</button>
    <button id="signupBtn" onclick="showTab('signup')">Sign Up</button>
  </div>

  <div id="login">
    <input type="email" id="loginEmail" placeholder="Email">
    <input type="password" id="loginPass" placeholder="Password">
    <button class="btn" onclick="login()">Log In</button>
  </div>

  <div id="signup" style="display:none;">
    <input type="email" id="signupEmail" placeholder="Email">
    <input type="password" id="signupPass" placeholder="Password">
    <button class="btn" onclick="signup()">Create Account</button>
  </div>

  <div class="google" onclick="googleLogin()">Continue with Google</div>
</div>

<script type="module">
// Firebase SDK
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
import { getAuth, signInWithEmailAndPassword, createUserWithEmailAndPassword, GoogleAuthProvider, signInWithPopup } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-auth.js";
import { getAnalytics } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-analytics.js";

// Your Firebase config
const firebaseConfig = {
  apiKey: "AIzaSyAFiP4rAVMiSGNUwrW3Tf02uKSgNK5rN_c",
  authDomain: "lawin-c5cff.firebaseapp.com",
  projectId: "lawin-c5cff",
  storageBucket: "lawin-c5cff.firebasestorage.app",
  messagingSenderId: "114837293527",
  appId: "1:114837293527:web:3a76fd067046b66c65a392",
  measurementId: "G-XQ64RVG5Q7"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const analytics = getAnalytics(app);

// Signup
window.signup = function() {
  const email = document.getElementById("signupEmail").value;
  const pass = document.getElementById("signupPass").value;
  createUserWithEmailAndPassword(auth, email, pass)
    .then(() => alert(`Account created for ${email} ✅`))
    .catch(err => alert(err.message));
}

// Login
window.login = function() {
  const email = document.getElementById("loginEmail").value;
  const pass = document.getElementById("loginPass").value;
  signInWithEmailAndPassword(auth, email, pass)
    .then(() => alert(`Logged in as ${email} ✅`))
    .catch(err => alert(err.message));
}

// Google Login
window.googleLogin = function() {
  const provider = new GoogleAuthProvider();
  signInWithPopup(auth, provider)
    .then((result) => alert(`Logged in with Google as ${result.user.email} ✅`))
    .catch(err => alert(err.message));
}
</script>

<script>
function showTab(tab) {
  document.getElementById("login").style.display = tab === 'login' ? 'block' : 'none';
  document.getElementById("signup").style.display = tab === 'signup' ? 'block' : 'none';
  document.getElementById("loginBtn").classList.toggle("active", tab === 'login');
  document.getElementById("signupBtn").classList.toggle("active", tab === 'signup');
}
</script>

</body>
</html>
