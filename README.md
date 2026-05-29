<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MS Manish AI Assistant</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
body{background:#eef2f7;padding:20px}
.chat-container{max-width:900px;margin:auto;background:white;border-radius:20px;overflow:hidden;box-shadow:0 8px 25px rgba(0,0,0,.15)}
.header{background:linear-gradient(135deg,#0066ff,#003cb3);color:white;padding:25px}
.logo-box{display:flex;align-items:center;gap:20px}
.logo{width:90px;height:90px;background:white;border-radius:50%;padding:8px;object-fit:contain}
.header h1{font-size:34px}.header p{margin-top:6px;font-size:16px}
.quick{padding:15px;background:#fff;display:flex;gap:8px;flex-wrap:wrap}
.quick button{background:#eef2ff;color:#003cb3;border:1px solid #cfd8ff;padding:10px;border-radius:20px;cursor:pointer}
#chat{height:480px;overflow-y:auto;padding:20px;background:#f8f9fb}
.bot,.user{padding:14px;border-radius:12px;margin-bottom:10px;line-height:1.6}
.bot{background:#ececec}.user{background:#0066ff;color:white;text-align:right}
.input-box{display:flex;gap:10px;padding:15px;border-top:1px solid #ddd}
input{flex:1;padding:15px;border:1px solid #ccc;border-radius:10px;font-size:16px}
.send{background:#0066ff;color:white;border:none;padding:15px 25px;border-radius:10px;cursor:pointer}
.action{display:flex;gap:10px;padding:0 15px 15px}
.action a{flex:1;text-align:center;text-decoration:none;color:white;padding:14px;border-radius:10px;font-weight:bold}
.whatsapp{background:#25D366}.call{background:#ff6600}
@media(max-width:600px){.header h1{font-size:24px}.logo{width:70px;height:70px}.input-box{flex-direction:column}.send{width:100%}}
</style>
</head>
<body>

<div class="chat-container">
<div class="header">
  <div class="logo-box">
    <img src="logo.png" class="logo" alt="MS Manish Logo">
    <div>
      <h1>MS Manish AI Assistant</h1>
      <p>Aapka Digital Sahayak | Admission | Documents | Online Services</p>
    </div>
  </div>
</div>

<div class="quick">
  <button onclick="quick('Admission')">🎓 Admission</button>
  <button onclick="quick('LNMU')">🏫 LNMU</button>
  <button onclick="quick('Documents')">📄 Documents</button>
  <button onclick="quick('Certificate')">🏛 Certificate</button>
  <button onclick="quick('PAN Card')">🆔 PAN</button>
  <button onclick="quick('Passport')">🛂 Passport</button>
  <button onclick="quick('CTET SSC Railway')">📚 Exams</button>
  <button onclick="quick('Cyber Services')">🖨 Services</button>
  <button onclick="quick('Location')">📍 Location</button>
</div>

<div id="chat">
  <div class="bot">
    🙏 Namaste! Main <b>MS Manish AI Assistant</b> hoon.<br><br>
    Main aapko Admission, LNMU Form, Scholarship, Student Credit Card, PAN, Voter ID, Passport, Certificates, UDYAM, Ayushman Card, EPFO/PF, Insurance aur Cyber Cafe Services ki jankari de sakta hoon.<br><br>
    📞 Helpline: <b>9229288090</b><br>
    📍 Location: <b>Panchavati Chowk, Hospital Road, Rajnagar, Madhubani - 847235</b>
  </div>
</div>

<div class="input-box">
  <input type="text" id="msg" placeholder="Apna prashn likhiye...">
  <button class="send" onclick="sendMessage()">Send</button>
</div>

<div class="action">
  <a class="whatsapp" href="https://wa.me/919229288090" target="_blank">📱 WhatsApp</a>
  <a class="call" href="tel:9229288090">📞 Call Now</a>
</div>
</div>

<script>
function quick(text){document.getElementById("msg").value=text;sendMessage();}
document.getElementById("msg").addEventListener("keypress",function(e){if(e.key==="Enter"){sendMessage();}});

function sendMessage(){
let msg=document.getElementById("msg").value.trim();
if(msg==="") return;
let chat=document.getElementById("chat");
chat.innerHTML+=`<div class="user">${msg}</div>`;
let m=msg.toLowerCase();
let reply=`Kripya apna prashn spasht roop se likhiye.<br><br>📞 WhatsApp: 9229288090`;

if(m.includes("hi")||m.includes("hello")||m.includes("namaste")||m.includes("hii")){
reply=`🙏 Namaste! MS Manish Digital Cyber Expert me aapka swagat hai.<br>Aap kis service ke baare me jankari chahte hain?`;
}

else if(m.includes("admission")||m.includes("documents")||m.includes("document")||m.includes("doc")||m.includes("kya lagega")){
reply=`🎓 <b>Admission ke liye Documents:</b><br>
✅ Passport Size Photo<br>✅ Signature<br>✅ Aadhaar Card<br>✅ Mobile Number<br>✅ Email ID<br>✅ 10th/12th Marksheet<br>✅ Caste / Income / Residence Certificate (yadi lagu ho)<br><br>
💰 Fee course aur university ke anusar hoti hai.<br>📞 Contact: 9229288090`;
}

else if(m.includes("lnmu")||m.includes("registration")||m.includes("ragitaion")||m.includes("exam form")||m.includes("internship")){
reply=`🏫 <b>LNMU Services Available:</b><br>
✅ Admission Form<br>✅ Registration Form<br>✅ Exam Form<br>✅ Internship File / Project<br>✅ Result / Admit Card<br><br>
📞 Contact: 9229288090`;
}

else if(m.includes("scholarship")){
reply=`🎓 <b>Scholarship Documents:</b><br>
✅ Aadhaar Card<br>✅ Bank Passbook<br>✅ Marksheet<br>✅ Income Certificate<br>✅ Caste Certificate<br>✅ Residence Certificate<br>📞 Contact: 9229288090`;
}

else if(m.includes("student credit card")){
reply=`💳 <b>Bihar Student Credit Card</b> ke liye guidance available hai.<br>📞 Contact: 9229288090`;
}

else if(m.includes("pan")||m.includes("pen card")){
reply=`🆔 <b>PAN Card Service:</b><br>
✅ New PAN Apply<br>✅ Correction / Update<br>✅ Reprint<br><br>
Documents: Aadhaar Card, Photo, Signature, Mobile No.<br>📞 Contact: 9229288090`;
}

else if(m.includes("voter")){
reply=`🗳️ <b>Voter ID Service:</b><br>
✅ New Voter Apply<br>✅ Correction<br>✅ Download / Status Check<br><br>
Documents: Aadhaar, Photo, Address Proof.<br>📞 Contact: 9229288090`;
}

else if(m.includes("apaar")){
reply=`🆔 <b>APAAR Card / APAAR ID</b> banwane ke liye student details aur Aadhaar linked mobile ki zarurat ho sakti hai.<br>📞 Contact: 9229288090`;
}

else if(m.includes("passport")){
reply=`🛂 <b>Passport Service:</b><br>
✅ New Passport Apply<br>✅ Passport Renewal<br>✅ Appointment Assistance<br><br>
📞 Contact: 9229288090`;
}

else if(m.includes("income")||m.includes("residence")||m.includes("cast")||m.includes("caste")||m.includes("ncl")||m.includes("obc")||m.includes("ews")||m.includes("certificate")){
reply=`🏛️ <b>Certificate Services:</b><br>
✅ Income Certificate<br>✅ Residence Certificate<br>✅ Caste Certificate<br>✅ OBC / NCL Certificate<br>✅ EWS Certificate<br><br>
📞 Contact: 9229288090`;
}

else if(m.includes("udyam")){
reply=`💼 <b>UDYAM Registration</b> service available hai.<br>
Documents: Aadhaar, PAN, Mobile Number, Business Details.<br>📞 Contact: 9229288090`;
}

else if(m.includes("ayushman")){
reply=`🏥 <b>Ayushman Card</b> service available hai.<br>Aadhaar Card aur family details ki zarurat ho sakti hai.<br>📞 Contact: 9229288090`;
}

else if(m.includes("epfo")||m.includes("pf")){
reply=`💼 <b>EPFO / PF Services:</b><br>
✅ PF Balance / Passbook Help<br>✅ UAN Related Help<br>✅ KYC / Claim Guidance<br>📞 Contact: 9229288090`;
}

else if(m.includes("bike")||m.includes("motorcycle")||m.includes("insurance")){
reply=`🏍️ <b>Bike / Motorcycle Insurance</b> service available hai.<br>
Documents: RC, Aadhaar/Mobile No, Vehicle Details.<br>📞 Contact: 9229288090`;
}

else if(m.includes("ctet")||m.includes("tet")||m.includes("stet")){
reply=`📚 <b>CTET / TET / STET Form</b> fill-up available hai.<br>
Documents: Photo, Signature, Aadhaar, Qualification Marksheet, B.Ed/D.El.Ed details.<br>📞 Contact: 9229288090`;
}

else if(m.includes("ssc")||m.includes("railway")||m.includes("rrb")||m.includes("police")||m.includes("bpsc")||m.includes("upsc")||m.includes("bank")||m.includes("army")||m.includes("airforce")||m.includes("navy")||m.includes("vacancy")||m.includes("job")||m.includes("bharti")){
reply=`📢 <b>Competition / Vacancy Forms:</b><br>
✅ SSC CGL / CHSL / MTS / GD<br>
✅ Railway RRB / NTPC / Group D<br>
✅ Bihar Police / Daroga<br>
✅ BPSC / UPSC<br>
✅ Banking / SBI / IBPS<br>
✅ Army / Airforce / Navy / Agniveer<br><br>
Latest date aur fee confirm karne ke liye WhatsApp karein.<br>📞 9229288090`;
}

else if(m.includes("admit")){
reply=`📄 Admit Card download karwane ke liye Registration/Application Number aur DOB bhejein.`;
}

else if(m.includes("result")){
reply=`📊 Result check karwane ke liye Roll Number / Registration Number bhejein.`;
}

else if(m.includes("print")||m.includes("xerox")||m.includes("lamination")||m.includes("spiral")||m.includes("scan")||m.includes("pdf")||m.includes("resume")||m.includes("cv")||m.includes("cyber")){
reply=`🖨️ <b>Cyber Cafe Services:</b><br>
✅ Online Form Fill-up<br>✅ Printout<br>✅ Xerox<br>✅ Lamination<br>✅ Spiral Binding<br>✅ Scanning<br>✅ PDF Conversion<br>✅ Resume / CV Making<br><br>
📞 Contact: 9229288090`;
}

else if(m.includes("fee")||m.includes("fees")||m.includes("paisa")||m.includes("charge")){
reply=`💰 Fee service, form aur official charge ke hisab se alag-alag hoti hai.<br>Exact fee ke liye WhatsApp karein: 9229288090`;
}

else if(m.includes("last date")||m.includes("kab tak")||m.includes("date")){
reply=`📅 Last date form/vacancy ke anusar alag hoti hai.<br>Latest confirm karne ke liye WhatsApp karein: 9229288090`;
}

else if(m.includes("contact")||m.includes("mobile")||m.includes("number")||m.includes("whatsapp")||m.includes("address")||m.includes("location")||m.includes("kaha")){
reply=`📞 <b>Mobile / WhatsApp:</b> 9229288090<br><br>
📍 <b>Office Address:</b><br>
MS MANISH DIGITAL CYBER EXPERT<br>
Panchavati Chowk, Hospital Road,<br>
Rajnagar, Madhubani - 847235, Bihar<br><br>
🗺️ <b>Location:</b> Panchavati Chowk ke paas, Hospital Road, Rajnagar.<br><br>
⏰ <b>Working Hours:</b><br>
Monday - Saturday : 08:00 AM - 08:00 PM<br>
Sunday : 09:00 AM - 02:00 PM`;
}

chat.innerHTML+=`<div class="bot">${reply}</div>`;
document.getElementById("msg").value="";
chat.scrollTop=chat.scrollHeight;
}
</script>

</body>
</html>
