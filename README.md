
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VOICE BOX</title>

<style>
* {
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}
body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #142b65, #0d9488);
  padding: 20px;
}
.container {
  background: white;
  padding: 30px;
  border-radius: 20px;
  width: 100%;
  max-width: 440px;
  text-align: center;
  box-shadow: 0 10px 30px #0003;
}
h1 { color: #193b80; margin-bottom: 8px; }
h2 { color: #193b80; }
p { color: #555; line-height: 1.5; }
input, select {
  width: 100%;
  padding: 12px;
  margin: 6px 0;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 16px;
}
button {
  width: 100%;
  padding: 14px;
  margin-top: 10px;
  border: none;
  border-radius: 10px;
  background: #244b9b;
  color: white;
  font-size: 16px;
  cursor: pointer;
}
button:hover { background: #0d9488; }
button:disabled { opacity: 0.6; }
.secondary { background: #0d9488; }
[hidden] { display: none !important; }
#message { color: #b91c1c; }
</style>
</head>

<body>
<div class="container">
  <h1>VOICE BOX</h1>
  <p>Smart Student Complaint and
     Grievance Management System</p>
  <p><b>Your Voice, Our Priority.</b></p>

  <section id="home">
    <button id="studentBtn">Student Login</button>
    <button id="hodBtn">HOD Login</button>
    <button id="adminBtn">Admin Login</button>
  </section>

  <section id="login" hidden>
    <h2>Student Login</h2>
    <form id="loginForm">
      <input id="loginReg" placeholder="Register Number" required>
      <input id="loginPass" type="password"
             placeholder="Password" required>
      <button type="submit">Login</button>
    </form>
    <button class="secondary" id="registerBtn">
      Create Account
    </button>
    <button class="back">Back</button>
  </section>

  <section id="register" hidden>
    <h2>Student Registration</h2>
    <form id="registerForm">
      <input id="studentName" placeholder="Student Name" required>
      <input id="regNo" placeholder="Register Number" required>
      <input id="department" placeholder="Department" required>
      <select id="year" required>
        <option value="">Select Year</option>
        <option>First Year</option>
        <option>Second Year</option>
        <option>Third Year</option>
      </select>
      <input id="email" type="email" placeholder="Email" required>
      <input id="password" type="password"
             placeholder="Create Password" minlength="8" required>
      <input id="confirmPass" type="password"
             placeholder="Confirm Password" minlength="8" required>
      <button type="submit">Create Account</button>
    </form>
    <button class="back">Back</button>
  </section>

  <section id="dashboard" hidden>
    <h2>Student Dashboard</h2>
    <h3 id="welcome"></h3>
    <p id="profile"></p>
    <button id="logoutBtn">Logout</button>
  </section>

  <p id="message" role="status"></p>
</div>

<script type="module">
import { initializeApp } from
"https://www.gstatic.com/firebasejs/13.5.1/firebase-app.js";

import {
  getAuth,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  onAuthStateChanged,
  signOut
} from
"https://www.gstatic.com/firebasejs/13.5.1/firebase-auth.js";

import {
  getFirestore, doc, setDoc, getDoc
} from
"https://www.gstatic.com/firebasejs/13.5.1/firebase-firestore.js";

const firebaseConfig = {
  apiKey: "AIzaSyDy6P2Kb4tdzU1i-6jFfuwauXrK8KdZuNQ",
  authDomain: "voice-box-e2745.firebaseapp.com",
  projectId: "voice-box-e2745",
  storageBucket: "voice-box-e2745.firebasestorage.app",
  messagingSenderId: "60741712885",
  appId: "1:60741712885:web:c52c173b480f3c2a3abebc"
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const $ = id => document.getElementById(id);

function show(section) {
  for (const id of ["home", "login", "register", "dashboard"]) {
    $(id).hidden = id !== section;
  }
  $("message").textContent = "";
}

// Use a consistent internal email for register-number login.
function loginEmail(reg) {
  const value = reg.trim().toLowerCase();
  if (!/^[a-z0-9_-]{1,60}$/.test(value)) {
    throw new Error("Enter a valid register number.");
  }
  return value + "@students.voicebox.invalid";
}

$("studentBtn").onclick = () => show("login");
$("registerBtn").onclick = () => show("register");

document.querySelectorAll(".back").forEach(btn => {
  btn.onclick = () => show("home");
});

$("hodBtn").onclick = $("adminBtn").onclick = () => {
  $("message").textContent = "Authorized staff login: coming next.";
};

let registering = false;

async function openDashboard(user) {
  const snap = await getDoc(doc(db, "students", user.uid));
  if (!snap.exists()) throw new Error("Student profile not found.");
  const data = snap.data();
  $("welcome").textContent = "Welcome, " + data.name;
  $("profile").textContent =
    data.registerNumber + " | " + data.department + " | " + data.year;
  show("dashboard");
}

$("registerForm").onsubmit = async e => {
  e.preventDefault();
  const btn = e.submitter;
  btn.disabled = true;
  registering = true;
  try {
    if ($("password").value !== $("confirmPass").value)
      throw new Error("Passwords do not match.");

    const reg = $("regNo").value.trim().toUpperCase();
    const credential = await createUserWithEmailAndPassword(
      auth, loginEmail(reg), $("password").value
    );

    await setDoc(doc(db, "students", credential.user.uid), {
      name: $("studentName").value.trim(),
      registerNumber: reg,
      department: $("department").value.trim(),
      year: $("year").value,
      email: $("email").value.trim(),
      role: "student"
    });

    await openDashboard(credential.user);
    $("registerForm").reset();
  } catch (err) {
    $("message").textContent = err.message;
    if (auth.currentUser) await signOut(auth);
  } finally {
    registering = false;
    btn.disabled = false;
  }
};

$("loginForm").onsubmit = async e => {
  e.preventDefault();
  const btn = e.submitter;
  btn.disabled = true;
  try {
    const credential = await signInWithEmailAndPassword(
      auth, loginEmail($("loginReg").value), $("loginPass").value
    );
    await openDashboard(credential.user);
    $("loginForm").reset();
  } catch (err) {
    $("message").textContent = "Login failed. Check your details.";
    if (auth.currentUser) await signOut(auth);
  } finally {
    btn.disabled = false;
  }
};

$("logoutBtn").onclick = async () => {
  await signOut(auth);
  show("home");
};

onAuthStateChanged(auth, async user => {
  if (registering) return;
  if (user) {
    try {
      await openDashboard(user);
    } catch {
      show("login");
      $("message").textContent = "Unable to load student profile.";
    }
  } else {
    show("home");
  }
});
</script>
</body>
</html>
