import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "path2career-nethra.firebaseapp.com",
  projectId: "path2career-nethra",
  storageBucket: "path2career-nethra.firebasestorage.app",
  messagingSenderId: "883281632752",
  appId: "1:883281632752:web:d2cf1f564dd23e3a7e1135"
};

const app = initializeApp(firebaseConfig);

console.log("Firebase Connected!");
import {
  getFirestore,
  collection,
  addDoc
} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

const db = getFirestore(app);

const form = document.getElementById("applicationForm");

if(form){

form.addEventListener("submit", async (e) => {

e.preventDefault();

const fullName =
document.getElementById("fullName").value;

const email =
document.getElementById("email").value;

const college =
document.getElementById("college").value;

const skills =
document.getElementById("skills").value;

try{

await addDoc(
collection(db, "applications"),
{
fullName,
email,
college,
skills,
createdAt: new Date()
}
);

alert(
"Application Submitted Successfully!"
);

form.reset();

}
catch(error){

console.error(error);

alert(
"Error submitting application"
);

}

});

}