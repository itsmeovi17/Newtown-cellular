# Newtown-cellular<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#102b46"><title>Newtown Cellular</title>
<style>
:root{font-family:system-ui,-apple-system,"Noto Sans Bengali",sans-serif;color:#172536;background:#f3f6fa}
*{box-sizing:border-box}body{margin:0}.wrap{max-width:920px;margin:auto;padding:14px}
header{background:#102b46;color:white;padding:21px 18px;border-radius:17px;margin:10px 0 14px}
header h1{font-size:23px;margin:0 0 4px}header p{margin:0;color:#cbd9e7;font-size:13px}
nav{display:flex;gap:7px;overflow:auto;margin:12px 0}
nav button,.btn{border:0;border-radius:10px;padding:11px 13px;background:#e2eaf2;color:#17324c;font-weight:700;white-space:nowrap}
nav button.active,.primary{background:#1769aa;color:white}
.panel,.stat{background:white;border:1px solid #e3eaf1;border-radius:15px;padding:15px;margin:11px 0}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:9px}
.stat small{display:block;color:#607286}.stat strong{font-size:20px;display:block;margin-top:5px}
label{display:block;font-size:13px;font-weight:700;margin:10px 0 5px}
input,select{width:100%;padding:11px;border:1px solid #cbd6e1;border-radius:9px;font:inherit;background:white}
.row{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.full{width:100%;margin-top:12px}.muted{color:#68798b;font-size:13px}
.item{border:1px solid #e1e8ef;border-radius:12px;padding:12px;margin:9px 0}
.itemtop{display:flex;justify-content:space-between;gap:8px;align-items:start}
.due{color:#b42318;font-weight:800}.paid{color:#137547;font-weight:800}
.hidden{display:none}.tag{font-size:11px;background:#fff0d9;color:#885000;border-radius:20px;padding:4px 8px}
.actions{display:flex;gap:7px;flex-wrap:wrap;margin-top:9px}.actions button{padding:8px 10px;border:0;border-radius:8px;background:#e8eef5;font-weight:650}
.empty{text-align:center;color:#718096;padding:22px 5px}
.notice{font-size:12px;color:#64748b;line-height:1.5}
.profile{display:flex;justify-content:space-between;align-items:center;gap:10px}
.profile h3{margin:0 0 4px}.pill{background:#edf3f8;border-radius:20px;padding:5px 9px;font-size:12px}
hr{border:0;border-top:1px solid #e5ebf1;margin:13px 0}
@media(max-width:560px){.wrap{padding:10px}.stat strong{font-size:17px}}
</style></head>
<body><main class="wrap">
<header><h1>📱 NEWTOWN CELLULAR</h1><p>Customer-wise LCD Sales • Daily Collection • বাকি হিসাব</p></header>
<section class="grid">
 <div class="stat"><small>মোট কাস্টমার</small><strong id="customerCount">০</strong></div>
 <div class="stat"><small>আজকের বিক্রি</small><strong id="todaySales">৳০</strong></div>
 <div class="stat"><small>আজকের কালেকশন</small><strong id="todayCollection">৳০</strong></div>
 <div class="stat"><small>সবার মোট বকেয়া</small><strong id="totalDue" style="color:#b42318">৳০</strong></div>
</section>
<nav>
<button class="active" data-tab="customers">কাস্টমার</button>
<button data-tab="sale">নতুন বিক্রি</button>
<button data-tab="ledger">সব লেনদেন</button>
<button data-tab="report">দৈনিক রিপোর্ট</button>
<button data-tab="backup">ব্যাকআপ</button>
</nav>
<section id="customers" class="panel">
<h3>কাস্টমার অ্যাকাউন্ট</h3>
<p class="muted">প্রত্যেক কাস্টমারের জন্য একবার অ্যাকাউন্ট খুলবি। এরপর তার সব LCD বিক্রি ও টাকা জমা একই অ্যাকাউন্টে থাকবে।</p>
<form id="customerForm">
<label>কাস্টমারের নাম</label><input id="newName" placeholder="কাস্টমারের নাম" required>
<label>মোবাইল নম্বর</label><input id="newPhone" inputmode="tel" placeholder="মোবাইল নম্বর">
<button class="btn primary full" type="submit">+ নতুন কাস্টমার যোগ করুন</button>
</form>
<hr><input id="customerSearch" placeholder="কাস্টমারের নাম বা নম্বর খুঁজুন">
<div id="customerList"></div>
</section>
<section id="sale" class="panel hidden">
<h3>কাস্টমারের নামে LCD বিক্রি</h3>
<form id="saleForm">
<label>কাস্টমার নির্বাচন করুন</label><select id="saleCustomer" required><option value="">কাস্টমার বেছে নিন</option></select>
<label>বিক্রির তারিখ</label><input type="date" id="saleDate" required>
<label>LCD মডেল</label><input id="model" placeholder="যেমন: iPhone 11 / Samsung A12" required>
<div class="row">
<div><label>পরিমাণ (টি)</label><input id="qty" type="number" min="1" step="1" value="1" required></div>
<div><label>প্রতি LCD দাম (৳)</label><input id="price" type="number" min="0.01" step="0.01" placeholder="দাম" required></div>
</div>
<label>এখন জমা (৳)</label><input id="initialPaid" type="number" min="0" step="0.01" value="0">
<p class="muted" id="calc">মোট: ৳০ • বাকি: ৳০</p>
<button class="btn primary full" type="submit">বিক্রি সংরক্ষণ করুন</button>
</form></section>
<section id="ledger" class="panel hidden">
<h3>সব কাস্টমারের লেনদেন</h3><input id="ledgerSearch" placeholder="নাম / নম্বর / LCD মডেল দিয়ে খুঁজুন"><div id="ledgerList"></div>
</section>
<section id="profile" class="panel hidden">
<div class="profile"><div><h3 id="profileName">কাস্টমার</h3><div class="muted" id="profilePhone"></div></div><span class="pill">আলাদা অ্যাকাউন্ট</span></div>
<div class="grid">
 <div class="stat"><small>মোট LCD কেনা</small><strong id="profileSales">৳০</strong></div>
 <div class="stat"><small>বর্তমান বকেয়া</small><strong id="profileDue" class="due">৳০</strong></div>
</div>
<div class="actions"><button id="profileAddSale" class="primary">এই কাস্টমারের নতুন বিক্রি</button><button id="profileBack">কাস্টমার তালিকায় ফিরুন</button></div>
<hr><h4>এই কাস্টমারের সব হিসাব</h4><div id="profileHistory"></div>
</section>
<section id="report" class="panel hidden">
<h3>দৈনিক ক্লোজিং রিপোর্ট</h3><label>তারিখ নির্বাচন করুন</label><input type="date" id="reportDate"><div id="reportBody"></div>
<hr><h3>মাসিক সারাংশ</h3><label>মাস নির্বাচন করুন</label><input type="month" id="reportMonth"><div id="monthBody"></div>
</section>
<section id="backup" class="panel hidden">
<h3>ডেটা ব্যাকআপ</h3><p class="notice">হিসাব এই ডিভাইসের এই ব্রাউজারে থাকবে। ব্রাউজারের ডেটা মুছে গেলে হিসাব হারাতে পারে। নিয়মিত ব্যাকআপ ডাউনলোড করে রাখবি।</p>
<button class="btn primary full" id="export">সম্পূর্ণ ব্যাকআপ ডাউনলোড (JSON)</button>
<label>আগের ব্যাকআপ ফিরিয়ে আনুন</label><input type="file" id="importFile" accept=".json,application/json">
<button class="btn full" id="csv">সব লেনদেন CSV ডাউনলোড</button>
</section>
<p class="notice">কাস্টমার অ্যাকাউন্ট একবার তৈরি করলেই হবে। প্রতিবার LCD বিক্রির সময় শুধু তার নাম নির্বাচন করবি।</p>
</main>
<script>
const KEY='newtown_cellular_customer_v2';
let data=JSON.parse(localStorage.getItem(KEY)||'{"customers":[],"sales":[],"collections":[]}');
let activeCustomer=null;
const $=id=>document.getElementById(id), today=()=>new Date().toLocaleDateString('en-CA');
const money=n=>'৳'+Number(n||0).toLocaleString('en-IN',{maximumFractionDigits:2});
const save=()=>{localStorage.setItem(KEY,JSON.stringify(data));render()};
const total=s=>s.qty*s.price;
const later=s=>data.collections.filter(c=>c.saleId===s.id).reduce((a,c)=>a+c.amount,0);
const due=s=>Math.max(0,total(s)-s.paid-later(s));
const customerDue=id=>data.sales.filter(s=>s.customerId===id).reduce((a,s)=>a+due(s),0);
const customerSales=id=>data.sales.filter(s=>s.customerId===id).reduce((a,s)=>a+total(s),0);
function esc(v){return String(v??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function setTab(id){document.querySelectorAll('nav button').forEach(b=>b.classList.toggle('active',b.dataset.tab===id));['customers','sale','ledger','report','backup','profile'].forEach(x=>$(x).classList.toggle('hidden',x!==id))}
function render(){
 $('customerCount').textContent=data.customers.length;
 let d=today(),ss=data.sales.filter(s=>s.date===d),cc=data.collections.filter(c=>c.date===d);
 $('todaySales').textContent=money(ss.reduce((a,s)=>a+total(s),0));
 $('todayCollection').textContent=money(ss.reduce((a,s)=>a+s.paid,0)+cc.reduce((a,c)=>a+c.amount,0));
 $('totalDue').textContent=money(data.sales.reduce((a,s)=>a+due(s),0));
 $('saleCustomer').innerHTML='<option value="">কাস্টমার বেছে নিন</option>'+data.customers.map(c=>`<option value="${c.id}">${esc(c.name)}${c.phone?' — '+esc(c.phone):''}</option>`).join('');
 renderCustomers();renderLedger();renderReport();if(activeCustomer)renderProfile();
}
function renderCustomers(){
 let q=$('customerSearch').value.toLowerCase(),arr=data.customers.filter(c=>(c.name+' '+c.phone).toLowerCase().includes(q));
 $('customerList').innerHTML=arr.length?arr.map(c=>`<article class="item"><div class="itemtop"><div><b>${esc(c.name)}</b><div class="muted">${esc(c.phone||'ফোন নম্বর নেই')} • ${data.sales.filter(s=>s.customerId===c.id).length}টি বিক্রির এন্ট্রি</div></div><span class="${customerDue(c.id)>0?'tag':'paid'}">${customerDue(c.id)>0?'বাকি '+money(customerDue(c.id)):'কোনো বাকি নেই'}</span></div><div class="muted">মোট কেনাকাটা: ${money(customerSales(c.id))}</div><div class="actions"><button class="primary" onclick="openProfile('${c.id}')">অ্যাকাউন্ট খুলুন</button><button onclick="quickSale('${c.id}')">LCD বিক্রি যোগ করুন</button></div></article>`).join(''):'<div class="empty">এখনো কাস্টমার যোগ করা হয়নি।</div>';
}
function renderLedger(){
 let q=$('ledgerSearch').value.toLowerCase(),arr=[...data.sales].sort((a,b)=>b.date.localeCompare(a.date)).filter(s=>{let c=data.customers.find(x=>x.id===s.customerId);return ((c?.name||'')+' '+(c?.phone||'')+' '+s.model).toLowerCase().includes(q)});
 $('ledgerList').innerHTML=arr.length?arr.map(s=>{let c=data.customers.find(x=>x.id===s.customerId);return `<article class="item"><div class="itemtop"><div><b>${esc(c?.name||'কাস্টমার মুছে গেছে')}</b><div class="muted">${esc(s.model)} • ${s.qty} টি • ${s.date}</div></div><span class="${due(s)>0?'tag':'paid'}">${due(s)>0?'বাকি '+money(due(s)):'পরিশোধিত'}</span></div><div class="muted">মোট ${money(total(s))} • প্রথম জমা ${money(s.paid)} • পরের জমা ${money(later(s))}</div>${due(s)>0?`<div class="row"><input type="number" min="0.01" max="${due(s)}" step="0.01" placeholder="কালেকশন (৳)" id="pay-${s.id}"><button class="btn primary" onclick="collect('${s.id}')">টাকা জমা</button></div>`:''}<div class="actions"><button onclick="showHistory('${s.id}')">লেনদেন দেখুন</button></div></article>`}).join(''):'<div class="empty">কোনো লেনদেন পাওয়া যায়নি।</div>';
}
window.openProfile=id=>{activeCustomer=id;renderProfile();setTab('profile')};
window.quickSale=id=>{$('saleCustomer').value=id;setTab('sale')};
window.collect=id=>{let s=data.sales.find(x=>x.id===id),v=Number($('pay-'+id).value);if(!s||!v||v>due(s)){alert('সঠিক কালেকশনের পরিমাণ লিখুন।');return}data.collections.push({id:crypto.randomUUID(),saleId:id,date:today(),amount:v});save()};
window.showHistory=id=>{let s=data.sales.find(x=>x.id===id),c=data.customers.find(x=>x.id===s.customerId),cs=data.collections.filter(x=>x.saleId===id);alert(`${c?.name||''} — ${s.model}\nতারিখ: ${s.date}\nমোট: ${money(total(s))}\nপ্রথম জমা: ${money(s.paid)}\n${cs.map(x=>x.date+' — '+money(x.amount)).join('\n')||'পরের জমা নেই'}\nবর্তমান বাকি: ${money(due(s))}`)};
function renderProfile(){
 let c=data.customers.find(x=>x.id===activeCustomer);if(!c)return;
 $('profileName').textContent=c.name;$('profilePhone').textContent=c.phone||'ফোন নম্বর নেই';
 $('profileSales').textContent=money(customerSales(c.id));$('profileDue').textContent=money(customerDue(c.id));
 let arr=data.sales.filter(s=>s.customerId===c.id).sort((a,b)=>b.date.localeCompare(a.date));
 $('profileHistory').innerHTML=arr.length?arr.map(s=>`<article class="item"><div class="itemtop"><b>${esc(s.model)} × ${s.qty}</b><span class="${due(s)>0?'due':'paid'}">${due(s)>0?money(due(s))+' বাকি':'Paid'}</span></div><div class="muted">${s.date} • মোট ${money(total(s))} • জমা ${money(s.paid+later(s))}</div>${due(s)>0?`<div class="row"><input type="number" min="0.01" max="${due(s)}" step="0.01" placeholder="কালেকশন (৳)" id="ppay-${s.id}"><button class="btn primary" onclick="profileCollect('${s.id}')">জমা নিন</button></div>`:''}<div class="actions"><button onclick="showHistory('${s.id}')">পেমেন্ট ইতিহাস</button></div></article>`).join(''):'<div class="empty">এই কাস্টমারের কোনো LCD বিক্রি নেই।</div>';
}
window.profileCollect=id=>{let s=data.sales.find(x=>x.id===id),v=Number($('ppay-'+id).value);if(!s||!v||v>due(s)){alert('সঠিক পরিমাণ লিখুন।');return}data.collections.push({id:crypto.randomUUID(),saleId:id,date:today(),amount:v});save()};
function renderReport(){
 let d=$('reportDate').value,m=$('reportMonth').value,ss=data.sales.filter(s=>s.date===d),cc=data.collections.filter(c=>c.date===d);
 let sold=ss.reduce((a,s)=>a+total(s),0),first=ss.reduce((a,s)=>a+s.paid,0),col=cc.reduce((a,c)=>a+c.amount,0);
 $('reportBody').innerHTML=`<div class="item"><p>মোট বিক্রি: <b>${money(sold)}</b></p><p>বিক্রির সময় নগদ: <b>${money(first)}</b></p><p>পুরোনো বাকি থেকে কালেকশন: <b>${money(col)}</b></p><p>আজ মোট নগদ কালেকশন: <b>${money(first+col)}</b></p><p>আজকের বিক্রির বর্তমান বাকি: <b class="due">${money(ss.reduce((a,s)=>a+due(s),0))}</b></p><p>সব কাস্টমারের মোট পাওনা: <b class="due">${money(data.sales.reduce((a,s)=>a+due(s),0))}</b></p></div><h4>আজকের বিক্রি</h4>${ss.map(s=>{let c=data.customers.find(x=>x.id===s.customerId);return `<div class="muted">${esc(c?.name)} — ${esc(s.model)} — ${money(total(s))}</div>`}).join('')||'<div class="muted">আজ বিক্রি নেই</div>'}<h4>আজকের কালেকশন</h4>${cc.map(x=>{let s=data.sales.find(y=>y.id===x.saleId),c=data.customers.find(y=>y.id===s?.customerId);return `<div class="muted">${esc(c?.name||'')} — ${money(x.amount)}</div>`}).join('')||'<div class="muted">আজ পুরোনো বাকি কালেকশন নেই</div>'}`;
 let ms=data.sales.filter(s=>s.date.startsWith(m)),mc=data.collections.filter(c=>c.date.startsWith(m));
 $('monthBody').innerHTML=`<div class="item">মাসের বিক্রি: <b>${money(ms.reduce((a,s)=>a+total(s),0))}</b><br>মাসের মোট কালেকশন: <b>${money(ms.reduce((a,s)=>a+s.paid,0)+mc.reduce((a,c)=>a+c.amount,0))}</b><br>বর্তমান মোট বাকি: <b class="due">${money(data.sales.reduce((a,s)=>a+due(s),0))}</b></div>`;
}
$('customerForm').onsubmit=e=>{e.preventDefault();let name=$('newName').value.trim(),phone=$('newPhone').value.trim();if(!name)return;data.customers.push({id:crypto.randomUUID(),name,phone,created:today()});$('customerForm').reset();save();alert('কাস্টমার অ্যাকাউন্ট তৈরি হয়েছে।')};
$('saleForm').addEventListener('input',()=>{let t=Number($('qty').value)*Number($('price').value),p=Number($('initialPaid').value);$('calc').textContent=`মোট: ${money(t)} • বাকি: ${money(Math.max(0,t-p))}`});
$('saleForm').onsubmit=e=>{e.preventDefault();let s={id:crypto.randomUUID(),customerId:$('saleCustomer').value,date:$('saleDate').value,model:$('model').value.trim(),qty:Number($('qty').value),price:Number($('price').value),paid:Number($('initialPaid').value)};if(!data.customers.some(c=>c.id===s.customerId)||!s.date||!s.model||s.qty<=0||s.price<=0||s.paid<0||s.paid>s.qty*s.price){alert('সব তথ্য সঠিকভাবে পূরণ করুন।');return}data.sales.push(s);let cid=s.customerId;$('saleForm').reset();$('saleDate').value=today();$('qty').value=1;$('initialPaid').value=0;save();alert('এই কাস্টমারের অ্যাকাউন্টে বিক্রি সংরক্ষণ হয়েছে।');openProfile(cid)};
$('customerSearch').oninput=renderCustomers;$('ledgerSearch').oninput=renderLedger;$('reportDate').onchange=renderReport;$('reportMonth').onchange=renderReport;
document.querySelectorAll('nav button').forEach(b=>b.onclick=()=>setTab(b.dataset.tab));
$('profileBack').onclick=()=>setTab('customers');$('profileAddSale').onclick=()=>quickSale(activeCustomer);
$('saleDate').value=today();$('reportDate').value=today();$('reportMonth').value=today().slice(0,7);
$('export').onclick=()=>download('newtown-cellular-backup-'+today()+'.json',JSON.stringify(data,null,2),'application/json');
$('csv').onclick=()=>{let rows=[['Date','Customer','Phone','Model','Qty','Unit Price','Total','Initial Paid','Collected Later','Due']];data.sales.forEach(s=>{let c=data.customers.find(x=>x.id===s.customerId);rows.push([s.date,c?.name||'',c?.phone||'',s.model,s.qty,s.price,total(s),s.paid,later(s),due(s)])});download('newtown-cellular-ledger.csv','\ufeff'+rows.map(r=>r.map(v=>'"'+String(v).replace(/"/g,'""')+'"').join(',')).join('\n'),'text/csv')};
function download(n,c,t){let a=document.createElement('a'),u=URL.createObjectURL(new Blob([c],{type:t}));a.href=u;a.download=n;a.click();URL.revokeObjectURL(u)}
$('importFile').onchange=async e=>{let f=e.target.files[0];if(!f)return;try{let x=JSON.parse(await f.text());if(!Array.isArray(x.customers)||!Array.isArray(x.sales)||!Array.isArray(x.collections))throw 0;if(confirm('বর্তমান হিসাবের বদলে ব্যাকআপের হিসাব বসাবেন?')){data=x;activeCustomer=null;save();setTab('customers');alert('ব্যাকআপ ফিরিয়ে আনা হয়েছে।')}}catch{alert('এই ভার্সনের সঠিক ব্যাকআপ ফাইল নির্বাচন করুন।')}e.target.value=''};
render();
</script></body></html>
