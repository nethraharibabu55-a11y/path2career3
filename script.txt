console.log(
"Path2Career Loaded"
);

const searchBox =
document.getElementById(
"searchBox"
);

if(searchBox){

searchBox.addEventListener(
"keyup",

function(){

let value =
this.value.toLowerCase();

let cards =
document.querySelectorAll(
".internship-card"
);

cards.forEach(card=>{

card.style.display =

card.innerText
.toLowerCase()
.includes(value)

? "block"

: "none";

});

});

}
const courseSearch =
document.getElementById("courseSearch");

if(courseSearch){

courseSearch.addEventListener(
"keyup",

function(){

let value =
this.value.toLowerCase();

let cards =
document.querySelectorAll(".course-card");

cards.forEach(card=>{

card.style.display =
card.innerText
.toLowerCase()
.includes(value)

? "block"
: "none";

});

});

}
function generateResume(){

document.getElementById(
"rname"
).innerText =

document.getElementById(
"name"
).value;

document.getElementById(
"rcollege"
).innerText =

"College: " +

document.getElementById(
"college"
).value;

document.getElementById(
"rskills"
).innerText =

"Skills: " +

document.getElementById(
"skills"
).value;

}
document.addEventListener(
"submit",

function(e){

e.preventDefault();

alert(
"Message Sent Successfully!"
);

});
const darkBtn =
document.getElementById(
"darkModeBtn"
);

if(darkBtn){

darkBtn.addEventListener(
"click",

function(){

document.body.classList.toggle(
"dark-mode"
);

});

}
function registerUser(){

const user = {

name:
document.getElementById(
"regName"
).value,

college:
document.getElementById(
"regCollege"
).value,

email:
document.getElementById(
"regEmail"
).value,

password:
document.getElementById(
"regPassword"
).value

};

localStorage.setItem(
"user",
JSON.stringify(user)
);

alert(
"Registration Successful!"
);

window.location.href =
"login.html";

}

function loginUser(){

const savedUser =
JSON.parse(
localStorage.getItem(
"user"
)
);

const email =
document.getElementById(
"loginEmail"
).value;

const password =
document.getElementById(
"loginPassword"
).value;

if(
savedUser &&
savedUser.email === email &&
savedUser.password === password
){

alert(
"Login Successful!"
);

window.location.href =
"dashboard.html";

}
else{

alert(
"Invalid Email or Password"
);

}

}