# FIXRIG-A1
Online Forms Operations & Maintenance

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FIXRIG-ONE V6 - Send PDF by Email + Extract Data</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif;margin:0}
body{background:#f2f4f7;color:#222;line-height:1.6}
header{background:#0b2c4a;color:#fff;padding:12px 14px;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:20;flex-wrap:wrap;gap:8px}
header img{height:42px;background:#fff;padding:4px;border-radius:8px}
header nav{display:flex;gap:6px;flex-wrap:wrap}
header nav button{color:#fff;background:transparent;border:0;cursor:pointer;font-weight:bold;font-size:13px;padding:9px 11px;border-radius:20px;white-space:nowrap}
header nav button.active{background:#ff7a00}
.btn{background:#ff7a00;color:#fff;border:0;padding:12px 16px;border-radius:8px;font-weight:bold;cursor:pointer;display:inline-block}
.btn-blue{background:#0b2c4a}.btn-green{background:#27ae60}.btn-red{background:#e74c3c}.btn-purple{background:#8e44ad}.btn-teal{background:#00838f}
.wrap{max-width:1100px;margin:auto;padding:16px}
.hero{background:#0b2c4a;color:#fff;padding:28px 20px;text-align:center;border-radius:12px}
.hero img{width:100%;max-width:360px;background:#fff;padding:12px;border-radius:14px}
.hero h1{font-size:26px;margin-top:10px}.hero h1 span{color:#ff7a00}
.section{background:#fff;padding:20px;border-radius:12px;margin:14px 0;box-shadow:0 1px 5px rgba(0,0,0,.08)}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:12px}
input,select,textarea{width:100%;padding:11px;margin:6px 0;border:1px solid #ccc;border-radius:8px}
label{font-weight:bold;font-size:14px}.small{font-size:13px;color:#666}
.hidden{display:none}
.subtabs{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}
.subtabs button{border:0;background:#e9eef3;padding:9px 14px;border-radius:20px;font-weight:bold;cursor:pointer}
.subtabs button.active{background:#0b2c4a;color:#fff}
.sigbox{border:2px dashed #0b2c4a;border-radius:10px;padding:12px;text-align:center;background:#f9fbff;margin:8px 0}
.sigbox canvas{width:100%;height:140px;background:#fff;border:1px solid #ddd;border-radius:8px;touch-action:none;cursor:crosshair}
.thumb{width:100%;max-height:180px;object-fit:cover;border-radius:8px;margin-top:8px}
.form-view{border:2px solid #0b2c4a;border-radius:12px;overflow:hidden;background:#fff}
.form-view-head{background:#0b2c4a;color:#fff;padding:16px;text-align:center}
.form-view-head img{height:52px;background:#fff;padding:4px;border-radius:8px}
.form-view-body{padding:20px}
.field{margin:8px 0}.field b{font-size:14px}.field div{border:1px solid #ddd;border-radius:8px;padding:10px;background:#fafafa;min-height:42px;margin-top:4px;white-space:pre-wrap}
.check-row{border:1px solid #ddd;border-radius:8px;padding:8px 10px;margin:4px 0;background:#fafafa}
footer{background:#0b2c4a;color:#fff;text-align:center;padding:20px;margin-top:20px}
@media print{body *{visibility:hidden}#printArea,#printArea *{visibility:visible}#printArea{position:absolute;left:0;top:0;width:100%;padding:10px}header,footer,.no-print{display:none!important}}
@media(max-width:800px){.grid2{grid-template-columns:1fr}}
</style>
</head>
<body>
<header>
<img src="fixrig-logo.jpg" alt="FIXRIG">
<nav>
<button class="active" onclick="showPage('home',this)">Home</button>
<button onclick="showPage('maint',this)">🔧 Maintenance Forms</button>
<button onclick="showPage('enquiry',this)">📩 Customer Enquiry</button>
<button onclick="showPage('all',this)">📋 All Reports (<span id="subCount">0</span>)</button>
</nav>
</header>
<div class="wrap">
<div id="home"><div class="hero"><img src="fixrig-logo.jpg"><h1>FIXRIG-ONE<br><span>Send PDF by Email • Extract Data • PDF / Word / Excel</span></h1><p>Fill Form → All Reports shows EXACT same form → Send as PDF via Email (PDF attached) → Extract Data to Excel / JSON</p><br><button class="btn" onclick="showPage('maint',document.querySelectorAll('header nav button')[1])">🔧 Maintenance →</button> <button class="btn btn-green" onclick="showPage('all',document.querySelectorAll('header nav button')[3])">📋 All Reports →</button></div></div>

<div id="maint" class="hidden">
<div class="section"><h2>🔧 Maintenance Forms</h2><div class="subtabs"><button id="mt-prev" class="active" onclick="showMaint('prev')">✅ Preventative Inspection Form</button><button id="mt-corr" onclick="showMaint('corr')">🛠️ Corrective Maintenance Report</button></div></div>
<div id="maint-prev"><form onsubmit="saveForm(event,'Preventative Inspection Form')"><div class="section"><h3>✅ Preventative Inspection Form</h3>
<div class="grid2"><input name="Work Request Number" placeholder="Work Request Number * e.g. WR-001" required><input name="Date" type="date" required></div>
<div class="grid2"><input name="Plate / Asset No" placeholder="Plate / Asset No * e.g. BGB 508" required><input name="Vehicle / Equipment" placeholder="Vehicle / Equipment"></div>
<div class="grid2"><input name="Technician Name" placeholder="Technician Name *" required><input name="Location" placeholder="Location e.g. Kokopo"></div>
<label>Preventative Checks</label><br><label style="font-weight:normal"><input type="checkbox" name="Checks" value="Engine Oil" style="width:auto"> Engine Oil</label><br><label style="font-weight:normal"><input type="checkbox" name="Checks" value="Coolant / Hose" style="width:auto"> Coolant / Jacket Water Hose</label><br><label style="font-weight:normal"><input type="checkbox" name="Checks" value="Fuel - No Leak" style="width:auto"> Fuel - No Leak</label><br><label style="font-weight:normal"><input type="checkbox" name="Checks" value="Brakes" style="width:auto"> Brakes</label><br><label style="font-weight:normal"><input type="checkbox" name="Checks" value="Tyres" style="width:auto"> Tyres</label><br><label style="font-weight:normal"><input type="checkbox" name="Checks" value="Lights / Horn" style="width:auto"> Lights / Horn / Wipers</label><br>
<label>📸 Image - Part of Report</label><div style="display:flex;gap:8px"><label style="flex:1;text-align:center;background:#0b2c4a;color:#fff;padding:11px;border-radius:8px;cursor:pointer">📷 Camera<input type="file" accept="image/*" capture="environment" style="display:none" onchange="showImg(this,'prevImg')"></label><label style="flex:1;text-align:center;background:#ff7a00;color:#fff;padding:11px;border-radius:8px;cursor:pointer">🖼️ Gallery<input type="file" accept="image/*" style="display:none" onchange="showImg(this,'prevImg')"></label></div><img id="prevImg" class="thumb" style="display:none">
<label>📝 Summary</label><textarea name="Summary" rows="4" placeholder="Summary..." required></textarea>
<label>👨‍🔧 Technician Name (Confirm)</label><input name="Technician Name Confirm" placeholder="Type Technician Name again *" required>
<div class="sigbox"><label>✍️ Signature - Sign with finger</label><canvas id="sig-prev"></canvas><br><button type="button" class="btn btn-blue" onclick="clearSig('sig-prev')">Clear Signature</button></div>
<button class="btn btn-green" style="width:100%">✅ Submit → Save to All Reports</button></div></form></div>
<div id="maint-corr" class="hidden"><form onsubmit="saveForm(event,'Corrective Maintenance Report')"><div class="section"><h3>🛠️ Corrective Maintenance Report</h3>
<div class="grid2"><input name="Service Report Number" placeholder="Service Report Number * e.g. SR-001" required><input name="Date" type="date" required></div>
<div class="grid2"><input name="Plate / Asset No" placeholder="Plate / Asset No * e.g. BGB 508" required><input name="Technician Name" placeholder="Technician Name *" required></div>
<input name="Fault / Breakdown" placeholder="Fault / Breakdown * e.g. Fuel leak" required>
<label>Priority</label><select name="Priority"><option>High - Breakdown</option><option>Medium</option><option>Low</option></select>
<textarea name="Diagnosis" rows="2" placeholder="Diagnosis..."></textarea><textarea name="Work Done" rows="2" placeholder="Work Done..."></textarea>
<div class="grid2"><input name="Part Used" placeholder="Part Used e.g. Jacket Water Hose 30cm x 25mm"><input name="Total Cost (K)" placeholder="Total Cost (K)"></div>
<label>Status</label><select name="Status"><option>Fixed - Done</option><option>Waiting Parts</option><option>In Progress</option></select>
<label>📸 Image - Part of Report</label><div style="display:flex;gap:8px"><label style="flex:1;text-align:center;background:#0b2c4a;color:#fff;padding:11px;border-radius:8px;cursor:pointer">📷 Camera<input type="file" accept="image/*" capture="environment" style="display:none" onchange="showImg(this,'corrImg')"></label><label style="flex:1;text-align:center;background:#ff7a00;color:#fff;padding:11px;border-radius:8px;cursor:pointer">🖼️ Gallery<input type="file" accept="image/*" style="display:none" onchange="showImg(this,'corrImg')"></label></div><img id="corrImg" class="thumb" style="display:none">
<label>📝 Summary</label><textarea name="Summary" rows="4" placeholder="Summary..." required></textarea>
<label>👨‍🔧 Technician Name (Confirm)</label><input name="Technician Name Confirm" placeholder="Type Technician Name again *" required>
<div class="sigbox"><label>✍️ Signature</label><canvas id="sig-corr"></canvas><br><button type="button" class="btn btn-blue" onclick="clearSig('sig-corr')">Clear Signature</button></div>
<button class="btn" style="width:100%">🛠️ Submit → Save to All Reports</button></div></form></div>
</div>

<div id="enquiry" class="hidden"><div class="section"><h2>📩 Customer Enquiry</h2><p class="small">We reply within 1 business day.</p><br><form onsubmit="sendEnquiry(event)">
<div class="grid2"><input id="eName" placeholder="Your Full Name *" required><input id="eCompany" placeholder="Company / Organisation"></div>
<div class="grid2"><input id="eEmail" type="email" placeholder="Your Email Address *" required><input id="ePhone" placeholder="Phone / WhatsApp *" required></div>
<input id="eLocation" placeholder="Location e.g. Kokopo, ENB">
<label>What Support Do You Need? *</label><br><br>
<label style="font-weight:normal"><input type="checkbox" name="support" value="Vehicle Maintenance / C Service" style="width:auto"> 🚙 Vehicle Maintenance / C Service</label><br>
<label style="font-weight:normal"><input type="checkbox" name="support" value="Breakdown Repair" style="width:auto"> 🚨 Breakdown Repair / Emergency</label><br>
<label style="font-weight:normal"><input type="checkbox" name="support" value="Generator / Equipment Service" style="width:auto"> ⚡ Generator / Equipment Service</label><br>
<label style="font-weight:normal"><input type="checkbox" name="support" value="Fleet Management System" style="width:auto"> 📋 Fleet Management System</label><br>
<label style="font-weight:normal"><input type="checkbox" name="support" value="Facility Maintenance" style="width:auto"> 🏢 Facility Maintenance</label><br>
<label style="font-weight:normal"><input type="checkbox" name="support" value="Parts Supply / Quotation" style="width:auto"> 🔧 Parts Supply / Quotation</label><br>
<label style="font-weight:normal"><input type="checkbox" name="support" value="Inspection / Report" style="width:auto"> 🔍 Inspection / Report</label><br><br>
<select id="eUrgent"><option>Normal (1-3 days)</option><option>Urgent - Today</option><option>Emergency - Now</option><option>Planned - Next Week</option></select>
<textarea id="eMsg" rows="4" placeholder="Tell us more..."></textarea>
<label>📸 Photo (Optional)</label><div style="display:flex;gap:8px"><label style="flex:1;text-align:center;background:#0b2c4a;color:#fff;padding:11px;border-radius:8px;cursor:pointer">📷 Camera<input type="file" accept="image/*" capture="environment" style="display:none" onchange="showImg(this,'enqImg')"></label><label style="flex:1;text-align:center;background:#ff7a00;color:#fff;padding:11px;border-radius:8px;cursor:pointer">🖼️ Gallery<input type="file" accept="image/*" style="display:none" onchange="showImg(this,'enqImg')"></label></div><img id="enqImg" class="thumb" style="display:none"><br>
<button class="btn" style="width:100%">Send Enquiry →</button></form></div></div>

<div id="all" class="hidden"><div class="section">
<h2>📋 All Reports — Same As Form</h2><p class="small">Tick ✅ → <b>Send as PDF via Email</b> = PDF file attached. <b>Extract Data</b> = Download Excel + JSON of form data.</p><br>
<div class="grid2"><div><label>Customer Name</label><input id="custName" placeholder="Customer Name e.g. John - PNG Ports"></div><div><label>Customer Email * - For Send as PDF</label><input id="custEmail" type="email" placeholder="customer@email.com"></div></div>
<div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:12px">
<button class="btn" onclick="selectAll(true)">✅ Select All</button>
<button class="btn btn-blue" onclick="selectAll(false)">Clear Selection</button>
<button class="btn btn-green" onclick="sendSelectedAsPDF()">📧 Send Selected as PDF via Email / WhatsApp</button>
<button class="btn btn-teal" onclick="extractData()">📤 Extract Data Forms - Excel + JSON</button>
<button class="btn btn-blue" onclick="exportPDF()">📄 Export Selected to PDF (Print)</button>
<button class="btn btn-purple" onclick="exportWord()">📝 Export Selected to Word</button>
<button class="btn btn-blue" onclick="exportExcel()">📊 Export Selected to Excel (CSV)</button>
<button class="btn btn-red" onclick="clearSubs()">Clear All</button>
</div>
<p class="small" style="margin-top:8px">Phone: Share Sheet will open → Choose Gmail / Email / WhatsApp → PDF is attached. Laptop: PDF downloads + Email opens — attach the downloaded PDF.</p><br>
<div id="subTable"></div></div></div>
</div>
<div id="printArea" style="display:none"></div>
<div id="pdfTemp" style="position:absolute;left:-9999px;top:0;width:750px;background:#fff;padding:10px"></div>
<footer><img src="fixrig-logo.jpg" style="height:36px;background:#fff;padding:4px;border-radius:8px"><br><b>FIXRIG-ONE</b><br>Fix It Right • Kokopo, PNG • © 2026 FIXRIG</footer>
<script>
function showPage(id,btn){["home","maint","enquiry","all"].forEach(x=>document.getElementById(x).classList.add("hidden"));document.getElementById(id).classList.remove("hidden");document.querySelectorAll("header nav button").forEach(b=>b.classList.remove("active"));if(btn)btn.classList.add("active");if(id==="all")renderSubs();window.scrollTo(0,0);}
function showMaint(w){document.getElementById("maint-prev").classList.toggle("hidden",w!=="prev");document.getElementById("maint-corr").classList.toggle("hidden",w!=="corr");document.getElementById("mt-prev").classList.toggle("active",w==="prev");document.getElementById("mt-corr").classList.toggle("active",w==="corr");}
let sigData={};
function initSig(id){let c=document.getElementById(id);if(!c)return;let ctx=c.getContext("2d");let drawing=false;function pos(e){let r=c.getBoundingClientRect();let t=e.touches?e.touches[0]:e;return{x:(t.clientX-r.left)*(c.width/r.width),y:(t.clientY-r.top)*(c.height/r.height)};}c.addEventListener("mousedown",e=>{drawing=true;let p=pos(e);ctx.beginPath();ctx.moveTo(p.x,p.y);});c.addEventListener("mousemove",e=>{if(!drawing)return;let p=pos(e);ctx.lineTo(p.x,p.y);ctx.stroke();sigData[id]=c.toDataURL();});c.addEventListener("mouseup",()=>{drawing=false;sigData[id]=c.toDataURL();});c.addEventListener("touchstart",e=>{e.preventDefault();drawing=true;let p=pos(e);ctx.beginPath();ctx.moveTo(p.x,p.y);},{passive:false});c.addEventListener("touchmove",e=>{e.preventDefault();if(!drawing)return;let p=pos(e);ctx.lineTo(p.x,p.y);ctx.stroke();sigData[id]=c.toDataURL();},{passive:false});c.addEventListener("touchend",()=>{drawing=false;sigData[id]=c.toDataURL();});}
function clearSig(id){let c=document.getElementById(id);c.getContext("2d").clearRect(0,0,c.width,c.height);sigData[id]="";}
["sig-prev","sig-corr"].forEach(initSig);
function showImg(input,imgId){let f=input.files[0];if(!f)return;let r=new FileReader();r.onload=e=>{let im=document.getElementById(imgId);im.src=e.target.result;im.style.display="block";im.dataset.src=e.target.result;};r.readAsDataURL(f);}
let subs=JSON.parse(localStorage.getItem("fixrig_one_subs_v3"))||[];
function saveForm(e,formName){e.preventDefault();let form=e.target;let fd=new FormData(form);let answers={};for(let [k,v] of fd.entries()){if(v instanceof File)continue;if(answers[k])answers[k]+=", "+v;else answers[k]=v;}let sigId=formName.includes("Preventative")?"sig-prev":"sig-corr";let imgEl=form.querySelector("img.thumb");subs.unshift({form:formName,date:new Date().toLocaleString(),answers,sig:sigData[sigId]||"",img:imgEl&&imgEl.dataset.src?imgEl.dataset.src:""});localStorage.setItem("fixrig_one_subs_v3",JSON.stringify(subs));alert("✅ "+formName+" Saved!");form.reset();if(imgEl){imgEl.style.display="none";imgEl.dataset.src="";}clearSig(sigId);showPage("all",document.querySelectorAll("header nav button")[3]);}
function sendEnquiry(e){e.preventDefault();let checked=[...document.querySelectorAll('input[name="support"]:checked')].map(c=>c.value).join(", ")||"Not selected";let answers={Name:eName.value,Company:eCompany.value,Email:eEmail.value,Phone:ePhone.value,Location:eLocation.value,"Support Needed":checked,Urgency:eUrgent.value,Message:eMsg.value};let imgEl=document.getElementById("enqImg");subs.unshift({form:"Customer Enquiry",date:new Date().toLocaleString(),answers,sig:"",img:imgEl&&imgEl.dataset.src?imgEl.dataset.src:""});localStorage.setItem("fixrig_one_subs_v3",JSON.stringify(subs));alert("✅ Enquiry Saved!");e.target.reset();if(imgEl){imgEl.style.display="none";imgEl.dataset.src="";}showPage("all",document.querySelectorAll("header nav button")[3]);}
function getSelected(){let boxes=[...document.querySelectorAll(".selBox:checked")].map(b=>parseInt(b.value));return boxes.map(i=>subs[i]);}
function selectAll(v){document.querySelectorAll(".selBox").forEach(b=>b.checked=v);}
function esc(s){return String(s||"").replace(/&/g,"&amp;").replace(/</g,"&lt;");}
function f(a,k){return esc(a[k]||"-");}
function checksRow(a){let all=["Engine Oil","Coolant / Hose","Fuel - No Leak","Brakes","Tyres","Lights / Horn"];let sel=(a["Checks"]||"").split(", ");return all.map(c=>`<div class="check-row">${sel.includes(c)?"✅":"☐"} ${c}</div>`).join("");}
function reportHTML(s){let a=s.answers||{};let cust=document.getElementById("custName")?document.getElementById("custName").value:"-";let head=`<div class="form-view"><div class="form-view-head"><img src="fixrig-logo.jpg"><br><b style="font-size:22px">FIXRIG-ONE</b><br><span style="font-size:12px">Fix It Right • Kokopo, PNG • info@fixrig.com.pg</span><br><br><h2 style="color:#ff7a00">${esc(s.form)}</h2><p>Generated: ${esc(s.date)} | Customer: ${esc(cust)}</p></div><div class="form-view-body">`;let foot=`</div></div>`;let imgPart=s.img?`<div class="field"><b>📸 Image - Part of Report</b><div style="padding:0;background:#fff"><img src="${s.img}" style="width:100%;max-height:320px;object-fit:cover;border-radius:8px;display:block"></div></div>`:`<div class="field"><b>📸 Image</b><div>No Image</div></div>`;let sigPart=s.sig?`<div class="field"><b>✍️ Signature</b><div style="background:#fff"><img src="${s.sig}" style="max-width:300px;display:block"></div></div><div class="field"><b>👨‍🔧 Technician Name (Confirm)</b><div>${f(a,"Technician Name Confirm")}</div></div>`:`<div class="field"><b>✍️ Signature</b><div>(Not signed)</div></div>`;if(s.form==="Preventative Inspection Form"){return head+`<div class="grid2"><div class="field"><b>Work Request Number *</b><div>${f(a,"Work Request Number")}</div></div><div class="field"><b>Date</b><div>${f(a,"Date")}</div></div></div><div class="grid2"><div class="field"><b>Plate / Asset No *</b><div>${f(a,"Plate / Asset No")}</div></div><div class="field"><b>Vehicle / Equipment</b><div>${f(a,"Vehicle / Equipment")}</div></div></div><div class="grid2"><div class="field"><b>Technician Name *</b><div>${f(a,"Technician Name")}</div></div><div class="field"><b>Location</b><div>${f(a,"Location")}</div></div></div><div class="field"><b>Preventative Checks</b></div>${checksRow(a)}${imgPart}<div class="field"><b>📝 Summary</b><div>${f(a,"Summary")}</div></div>${sigPart}`+foot;}if(s.form==="Corrective Maintenance Report"){return head+`<div class="grid2"><div class="field"><b>Service Report Number *</b><div>${f(a,"Service Report Number")}</div></div><div class="field"><b>Date</b><div>${f(a,"Date")}</div></div></div><div class="grid2"><div class="field"><b>Plate / Asset No *</b><div>${f(a,"Plate / Asset No")}</div></div><div class="field"><b>Technician Name *</b><div>${f(a,"Technician Name")}</div></div></div><div class="field"><b>Fault / Breakdown *</b><div>${f(a,"Fault / Breakdown")}</div></div><div class="field"><b>Priority</b><div>${f(a,"Priority")}</div></div><div class="field"><b>Diagnosis</b><div>${f(a,"Diagnosis")}</div></div><div class="field"><b>Work Done</b><div>${f(a,"Work Done")}</div></div><div class="grid2"><div class="field"><b>Part Used</b><div>${f(a,"Part Used")}</div></div><div class="field"><b>Total Cost (K)</b><div>${f(a,"Total Cost (K)")}</div></div></div><div class="field"><b>Status</b><div>${f(a,"Status")}</div></div>${imgPart}<div class="field"><b>📝 Summary</b><div>${f(a,"Summary")}</div></div>${sigPart}`+foot;}return head+Object.entries(a).map(([k,v])=>`<div class="field"><b>${esc(k)}</b><div>${esc(v)}</div></div>`).join("")+imgPart+foot;}
function renderSubs(){document.getElementById("subCount").innerText=subs.length;if(!subs.length){document.getElementById("subTable").innerHTML="<p>No reports yet. Fill a form to test.</p>";return;}document.getElementById("subTable").innerHTML=subs.map((s,i)=>`<div style="margin-bottom:20px"><label style="display:flex;gap:10px;align-items:center;background:#fff;padding:12px;border-radius:10px"><input type="checkbox" class="selBox" value="${i}" style="width:22px;height:22px" checked> <b>${i+1}. ${esc(s.form)}</b> <span class="small">- ${esc(s.date)}</span></label><div style="display:flex;gap:6px;flex-wrap:wrap;margin:8px 0"><button class="btn btn-green" onclick="sendOneAsPDF(${i})">📧 Send This as PDF</button><button class="btn btn-blue" onclick="exportOnePDF(${i})">📄 This PDF (Print)</button><button class="btn btn-purple" onclick="exportOneWord(${i})">📝 This Word</button><button class="btn btn-teal" onclick="extractOne(${i})">📤 Extract This Data</button><button class="btn btn-red" onclick="delOne(${i})">Delete</button></div>${reportHTML(s)}</div>`).join("");}
function delOne(i){if(confirm("Delete this report?")){subs.splice(i,1);localStorage.setItem("fixrig_one_subs_v3",JSON.stringify(subs));renderSubs();}}
function clearSubs(){if(confirm("Clear ALL reports?")){subs=[];localStorage.removeItem("fixrig_one_subs_v3");renderSubs();}}
function exportOnePDF(i){document.getElementById("printArea").innerHTML=reportHTML(subs[i]);document.getElementById("printArea").style.display="block";window.print();setTimeout(()=>document.getElementById("printArea").style.display="none",500);}
function exportPDF(){let sel=getSelected();if(!sel.length)return alert("Tick at least 1 report");document.getElementById("printArea").innerHTML=`<h1 style="text-align:center">FIXRIG-ONE - Selected Reports</h1><p style="text-align:center">Customer: ${custName.value||"-"} | Date: ${new Date().toLocaleDateString()}</p>`+sel.map(reportHTML).join("<br>");document.getElementById("printArea").style.display="block";window.print();setTimeout(()=>document.getElementById("printArea").style.display="none",500);alert("In Print window: Choose Destination = Save as PDF");}
function exportOneWord(i){exportWordFor([subs[i]],"FIXRIG-Report-"+subs[i].form);}
function exportWord(){let sel=getSelected();if(!sel.length)return alert("Tick at least 1 report");exportWordFor(sel,"FIXRIG-Selected-Reports");}
function exportWordFor(list,filename){let html=`<html><head><meta charset="utf-8"><title>${filename}</title></head><body><h1>FIXRIG-ONE - Reports</h1><p>Customer: ${custName.value||"-"} | Date: ${new Date().toLocaleString()}</p>`+list.map(reportHTML).join("<br>")+`</body></html>`;let blob=new Blob(['\ufeff',html],{type:'application/msword'});let a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download=filename+".doc";a.click();alert("✅ Word file downloaded - Same layout as form, with Logo + Image + Signature.");}
function exportExcel(){let sel=getSelected();if(!sel.length)return alert("Tick at least 1 report");downloadCSV(sel,"FIXRIG-Selected-Reports.csv");}
function downloadCSV(list,filename){let keys=[...new Set(list.flatMap(s=>Object.keys(s.answers)))];let csv="Date,Form,Customer,"+keys.join(",")+",Has Image,Has Signature\n"+list.map(s=>'"'+s.date+'","'+s.form+'","'+(custName.value||"")+'",'+keys.map(k=>'"'+String(s.answers[k]||"").replace(/"/g,"'")+'"').join(",")+',"'+(s.img?"Yes":"No")+'","'+(s.sig?"Yes":"No")+'"').join("\n");let a=document.createElement("a");a.href=URL.createObjectURL(new Blob([csv],{type:"text/csv"}));a.download=filename;a.click();}
// === EXTRACT DATA FORMS ===
function extractData(){let sel=getSelected();if(!sel.length)return alert("Tick at least 1 report");downloadCSV(sel,"FIXRIG-Extracted-Data.csv");let json=sel.map(s=>({Form:s.form,Date:s.date,Customer:custName.value||"",Data:s.answers,HasImage:!!s.img,HasSignature:!!s.sig}));let a=document.createElement("a");a.href=URL.createObjectURL(new Blob([JSON.stringify(json,null,2)],{type:"application/json"}));a.download="FIXRIG-Extracted-Data.json";a.click();alert("✅ Extracted! 2 files downloaded: 1) Excel CSV with all form fields 2) JSON with full data. Open CSV in Excel to see Work Request No, Service Report No, Plate, Technician, Summary, etc.");}
function extractOne(i){downloadCSV([subs[i]],"FIXRIG-Extracted-"+subs[i].form+".csv");alert("✅ Extracted this form to Excel CSV. Check Downloads.");}
// === SEND AS PDF VIA EMAIL - REAL PDF FILE ===
async function makePDFBlob(list,filename){
  let el=document.getElementById("pdfTemp");
  el.innerHTML=`<h1 style="text-align:center">FIXRIG-ONE - Reports</h1><p style="text-align:center">Customer: ${custName.value||"-"} | Date: ${new Date().toLocaleString()}</p>`+list.map(reportHTML).join("<br><br>");
  let opt={margin:8,filename:filename,html2canvas:{scale:2,useCORS:true},jsPDF:{unit:"mm",format:"a4",orientation:"portrait"},pagebreak:{mode:["css","legacy"]}};
  let blob=await html2pdf().set(opt).from(el).outputPdf("blob");
  return blob;
}
async function sendOneAsPDF(i){await sendAsPDF([subs[i]],"FIXRIG-Report-"+subs[i].form+".pdf");}
async function sendSelectedAsPDF(){let sel=getSelected();if(!sel.length)return alert("Tick at least 1 report");await sendAsPDF(sel,"FIXRIG-Selected-Reports.pdf");}
async function sendAsPDF(list,filename){
  if(!custEmail.value){ if(!confirm("Customer Email is empty. Continue? You can still share PDF via WhatsApp / Gmail and type email there.")) return; }
  alert("⏳ Creating PDF... Please wait 3-5 seconds, Share Sheet will open.");
  try{
    let blob=await makePDFBlob(list,filename);
    let file=new File([blob],filename,{type:"application/pdf"});
    // PHONE: Share Sheet with PDF attached - Choose Gmail / Email / WhatsApp
    if(navigator.share && navigator.canShare && navigator.canShare({files:[file]})){
      await navigator.share({title:"FIXRIG-ONE Reports",text:`Hello ${custName.value||"Customer"}, Please find attached FIXRIG-ONE Report(s) in PDF - Logo, Image, Summary & Signature included. - FIXRIG, Kokopo`,files:[file]});
      alert("✅ PDF Shared! Choose Gmail / Email in Share Sheet to send as PDF.");
      return;
    }
    // LAPTOP / FALLBACK: Download PDF + Open Email
    let a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download=filename;a.click();
    let body="Hello "+(custName.value||"Customer")+",%0A%0APlease find attached FIXRIG-ONE Report(s) in PDF. I have downloaded the PDF - please attach it to this email.%0A%0A"+list.map((s,j)=>(j+1)+". "+s.form+" - "+s.date).join("%0A");
    setTimeout(()=>{window.open("mailto:"+(custEmail.value||"")+"?subject="+encodeURIComponent("FIXRIG-ONE Reports PDF - "+new Date().toLocaleDateString())+"&body="+body,"_blank");},500);
    alert("✅ PDF Downloaded + Email opened. Attach the downloaded PDF file to the email and send.");
  }catch(err){ alert("PDF share failed, using Print PDF instead. "+err.message); exportPDF(); }
}
renderSubs();
</script>
</body>
</html>
