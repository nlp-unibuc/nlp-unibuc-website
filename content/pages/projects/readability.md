Title: Readability 
Slug: projects/readability


<style>
*{box-sizing:border-box}
:root{--ink:#163c37;--accent:#106a59;--muted:#576b64;--line:#d5ddd5;--paper:#f6f5ee;--leaf:#dafaac}
body{margin:0;background:var(--paper);color:var(--ink);font:16px/1.5 system-ui,sans-serif}
main,header,footer{width:min(1120px,91%);margin:auto}
header,footer,.row,.logo,button,.tools{display:flex;align-items:center;justify-content:space-between;gap:12px}
header{height:81px;border-bottom:1px solid var(--line)}
.logo{font: bold 29px Georgia;letter-spacing:-1px;gap:9px}
svg{flex-shrink:0}
button,input,textarea{font:inherit;color:inherit}
button{border:none;background:none;cursor:pointer;padding:7px 0;font-weight:600;font-size:14px;gap:7px}
button:hover{color:var(--accent);text-decoration:underline}
:focus-visible{outline:3px solid #d88b3b;outline-offset:3px}
h1,h2,p{margin:0}
h1{font:normal clamp(40px,5.3vw,69px)/1.07 Georgia;letter-spacing:-.046em;margin:42px 0 14px}
h1 em{color:var(--accent)}
.intro{color:var(--muted);font-size:18px;margin-bottom:32px}
.grid{display:grid;grid-template-columns:1.55fr 1fr;gap:20px}
.card{background:white;border:1px solid var(--line);border-radius:22px;padding:27px 29px;min-width:0}
.editor{display:flex;flex-direction:column}
label{font-weight:650}
#sample{color:var(--accent)}
textarea{display:block;width:100%;margin-top:13px;border:1px solid var(--line);padding:16px 18px;font:19px/1.55 Georgia;min-height:180px;height:228px;resize:vertical;border-radius:12px;background:#fcfcf9;flex:auto}
textarea::placeholder{color:#76857f}
.small,footer{font-size:13px;color:var(--muted)}
.counter{margin:5px 0 20px}
#clear{font-size:13px;color:var(--muted)}
#year{display:block;width:126px;margin-top:6px;border:1px solid #bccbc3;background:#fff;border-radius:9px;padding:9px 12px}
.yearbox label{font-size:14px}
.tools{align-items:flex-end}
.primary{padding:14px 21px;color:white;background:var(--accent);border-radius:11px;font-size:16px;justify-content:center;gap:17px}
.primary:hover{background:#12483e;color:white;text-decoration:none}
#issue{color:#963d20;font-size:14px;margin-top:10px}
.result{display:flex;flex-direction:column;position:relative;overflow:hidden;background:#103e36;color:#fff;border:0;padding:31px}
.art{position:absolute;top:-28px;right:-30px;opacity:.29;pointer-events:none}
.kicker{font-size:12px;text-transform:uppercase;letter-spacing:1.7px;font-weight:650;color:var(--leaf);z-index:1}
.big{font:normal 92px/1.1 Georgia;color:var(--leaf);letter-spacing:-5px;margin:17px 0 16px;position:relative}
.big span{font:normal 21px system-ui;letter-spacing:0;color:#cee0d5}
.track{height:9px;background:#42665d;border-radius:9px}
#fill{height:100%;width:0;background:var(--leaf);border-radius:9px;transition:width .35s ease}
.ends{color:#cee0d5;font-size:13px;margin:8px 0 21px}
#explain{font-size:16px;line-height:1.55;min-height:80px;margin-bottom:18px}
#note{color:#ffdc9c;font-size:14px;margin-bottom:12px}
#note:empty,#issue:empty{display:none}
.stats{border-top:1px solid #42665d;padding-top:17px;margin-top:auto;display:grid;grid-template-columns:1fr 1fr;gap:13px;color:#c8ddd3;font-size:13px}
.stats b{display:block;font:normal 26px/1.4 Georgia;color:#fff}
footer{padding:22px 0 36px;align-items:flex-start}
.privacy{display:flex;gap:7px;align-items:center;flex-shrink:0}
dialog{background:white;color:var(--ink);border:0;border-radius:19px;max-width:min(550px,92vw);padding:28px}
dialog::backdrop{background:#0b302b85}
dialog p{margin:15px 0}
h2{font:normal 29px Georgia}
@media(max-width:850px){.grid{grid-template-columns:1fr}footer{flex-direction:column}h1{margin-top:30px}.card{padding:22px}#explain{min-height:0}.big{font-size:74px}.intro{font-size:16px;margin-bottom:22px}header{height:68px}}
@media(max-width:520px){.tools{align-items:stretch;flex-direction:column}.yearbox{display:flex;align-items:center;justify-content:space-between;gap:8px}#year{width:93px;margin:0}.card{padding:18px}.logo{font-size:24px}button{font-size:13px}.counter{margin-bottom:10px}.result{scroll-margin:12px}textarea{height:192px;font-size:17px}}
</style>


<!--
<header><div class="logo"><svg width="36" height="32" viewBox="0 0 36 32" fill="#106a59" aria-hidden="true"><path d="M1 6q9 0 15 5v19Q10 25 1 25zM35 6q-9 0-15 5v19q6-5 15-5z"/><path fill="#94ba55" d="M17 9Q9 8 8 0q8 0 9 9"/></svg>Lectură</div>
<button id="about">Cum funcționează? <svg width="17" height="17" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><circle cx="10" cy="10" r="8"/><path d="M10 9v5M10 5v2"/></svg></button></header>
-->


<main>

<p class="intro">Estimează cât de simplu i s-ar părea unui licean un fragment în limba română.</p>
<div class="grid">
<form class="card editor" id="editor" novalidate>
<div class="row"><label for="passage">Textul tău</label><button type="button" id="sample">Încearcă un exemplu <svg width="14" height="14" viewBox="0 0 16 16" stroke="currentColor" stroke-width="1.6" fill="none" aria-hidden="true"><path d="M3 13L13 3M4 3H13V12"/></svg></button></div>
<textarea id="passage" required placeholder="Scrie sau lipește aici un fragment de 30–150 de cuvinte…" aria-describedby="hint issue"></textarea>
<div class="row small counter"><span id="hint">0 cuvinte · recomandat 30–150</span><button type="button" id="clear">Șterge</button></div>
<div class="tools"><div class="yearbox"><label for="year">Anul publicării <span class="small">(opțional)</span></label><input id="year" type="text" inputmode="numeric" placeholder="ex. 1980" aria-describedby="issue"></div>
<button class="primary" type="submit">Analizează textul <span aria-hidden="true">→</span></button></div>
<p role="alert" id="issue"></p>
</form>
<section class="card result" aria-live="polite" aria-atomic="true" id="result">
<svg class="art" width="172" height="155" viewBox="0 0 172 155" fill="none" stroke="#dafaac" aria-hidden="true" id="art"></svg>
<div class="kicker">Scor de lizibilitate</div>
<div class="big"><output id="value" for="passage year">—</output> <span>/ 100</span></div>
<div class="track"><div id="fill"></div></div>
<div class="row ends"><span>Mai dificil</span><span>Mai ușor</span></div>
<p id="explain">Aici vei vedea cum se compară textul tău cu 200 de fragmente literare românești.</p>
<p id="note"></p>
<div class="stats"><div>Cuvinte<b id="count">—</b></div><div>Propoziții estimate<b id="sent">—</b></div></div>
</section>
</div>
</main>



<footer><span class="privacy"><svg width="15" height="17" viewBox="0 0 16 18" stroke="currentColor" stroke-width="1.5" fill="none" aria-hidden="true"><rect x="2" y="7" width="12" height="9" rx="2"/><path d="M5 7V5a3 3 0 016 0v2"/></svg>Textul rămâne în browserul tău.</span>
<span>Model experimental · Lungimea influențează scorul. Compară fragmente de lungimi apropiate.</span></footer>
<dialog id="info"><div class="row"><h2>Ce înseamnă scorul?</h2><button id="close" aria-label="Închide">×</button></div>
<p>Un scor de 70 înseamnă că modelul estimează o probabilitate de 70% ca un cititor să aleagă textul tău drept mai simplu pentru un licean, în comparație cu un fragment ales la întâmplare dintre cele 200 din studiu.</p>
<p>În studiu, 67 de participanți au făcut 3.015 comparații. Modelul Elastic Net folosește caracteristici precum lungimea textului, a cuvintelor și a propozițiilor. Dacă introduci anul publicării, modelul ține cont și de acesta.</p>
<p>Fragmentele de referință au între 30 și 150 de cuvinte și provin din opere publicate între 1844 și 2009. Estimările pentru alte tipuri de texte sunt mai incerte. Scorul nu indică o clasă școlară și nu măsoară înțelegerea efectivă a textului.</p>
<p class="small">Analiza are loc local. Aplicația nu trimite și nu salvează textul introdus.</p></dialog>
<script>
'use strict';
const models={"Text Elastic Net":{"weights":{"log_words":-1.3136881338675461,"mean_chars":-0.35366996404169193,"long_share":0.0,"short_share":1.551228738169214,"log_sentence_length":-0.41973552702416367,"comma_rate":-0.0,"dialogue_rate":2.9180394906119114,"question_exclaim_rate":-5.562073581112867,"vocabulary_ratio":0.0,"other_punctuation":-3.631312006929964},"intercept":8.02752784093191,"ref":[-1.50831998513903,-1.4409584022072046,-1.345989734183192,-1.197926226974051,-1.1941923783798032,-1.1806353827923868,-1.1640016401331277,-1.1160634797666482,-1.071012034804804,-1.0705938023318335,-1.0492287950827635,-1.0318796926931668,-0.9691457166520934,-0.9456283880405874,-0.9090649658558156,-0.906028097985283,-0.8940426119374383,-0.8756823484892955,-0.8405939103248308,-0.7976170390307331,-0.7911445856978947,-0.7838814773154255,-0.7815208127324418,-0.7773166349845564,-0.7615925764781011,-0.7528893604880924,-0.7466936561601969,-0.7456294453101098,-0.7399010306896905,-0.7354752678768541,-0.7205567802981143,-0.7189894775767787,-0.7185417971946855,-0.7166517217013109,-0.7150887278370686,-0.7020617813699488,-0.6984324954734742,-0.6957082084183615,-0.6873398308846177,-0.6751263593393357,-0.6729934728431193,-0.6600111359532086,-0.652722258612723,-0.6462539879310238,-0.6387511416177567,-0.6370573185421406,-0.5902049601889097,-0.5871306408885584,-0.5796768732937352,-0.558444661465618,-0.5544612301173544,-0.5456134141067537,-0.5293931999840851,-0.5212598416963417,-0.5132601043803842,-0.5093216553562776,-0.48818347888886393,-0.48616120259926987,-0.48586112330631437,-0.47045133451181087,-0.45972095615129405,-0.44826351178923396,-0.44220741141233866,-0.43661543825902527,-0.4263238682713695,-0.4197150877501148,-0.41288515423947025,-0.3985657341239115,-0.3816482404179382,-0.3576389008623444,-0.3521371164742195,-0.3488199578581792,-0.3419841913800905,-0.34084667550672876,-0.3243405570805873,-0.30246442855741407,-0.2969982591238445,-0.28164970603443606,-0.2785850808411645,-0.2742699039602261,-0.27339284753004556,-0.27260537801095097,-0.25145440821300546,-0.24522309561463373,-0.23957759214708751,-0.23320227383089787,-0.23221839570936886,-0.21809954360455208,-0.21247238427156212,-0.20590377429084405,-0.19484194692381251,-0.18951472009015013,-0.18772350233990842,-0.18413061320092083,-0.1796405453030374,-0.17940674968135362,-0.17375307478948798,-0.14383967830971223,-0.13604338565166074,-0.1318030423382428,-0.12861102539680225,-0.12071245787108253,-0.10743040388220138,-0.09825710952917888,-0.08408820124036076,-0.08125760063168919,-0.080918623625438,-0.043479122649861424,-0.031324202222362985,-0.024356821735757705,0.024737577955868062,0.02818265170797396,0.037297060816591454,0.06771265968515294,0.07070116796696535,0.07500326740631458,0.07996342961129255,0.08902978700465702,0.1076754279477461,0.11312404759485961,0.13492607368573672,0.13623703344141713,0.15638270712896762,0.17357140315052533,0.17387375747731593,0.17962674806057954,0.19932066506820778,0.20024436900586817,0.20712259394786692,0.22186369807276485,0.24712996825383637,0.254303894002037,0.2561074425710457,0.26351477053876327,0.27224069390092165,0.2827205429777173,0.2902199868148596,0.29653241151883325,0.30770620664414405,0.3527778606858094,0.35464672871881486,0.35841937329285756,0.381385552048652,0.3855646939008457,0.4343951221657756,0.4348940880434933,0.4511419652930515,0.46251023753976206,0.46877218224277684,0.4746829787304492,0.4983025974856705,0.5812703428889545,0.5878306382990157,0.6140971685746965,0.6345919798466255,0.6557674167188239,0.6674856272654894,0.6969319145556172,0.7085109007516248,0.7117450236359195,0.7130211796077459,0.7299670056269036,0.7795675190801354,0.8314828964856611,0.8343881918474159,0.8362140382155587,0.8378628622897404,0.9124369594282964,0.9260094004923438,0.9318341063650024,0.9426779062258115,0.9581577335700038,0.964091382965945,0.9839868362203132,0.9852665070377178,1.0171347901499495,1.0582993298981629,1.059974284741017,1.0896845178346002,1.0905678297036063,1.1039097851196304,1.1187245558455272,1.1225511302920363,1.1805215105835973,1.2342386781893433,1.2367052244531402,1.2717382508422315,1.2783324635048041,1.3127302408603017,1.3298758592216862,1.3782822640062191,1.4060221827858186,1.4376203658557447,1.4737447353326498,1.4881990989013714,1.4927463371136378,1.5165388085576437,1.7770379630721242,1.7954738330526698,2.498660589260851]},"Text + year Elastic Net":{"weights":{"log_words":-1.3859918837977203,"mean_chars":-0.4144393258549267,"long_share":-0.0,"short_share":1.5053576508337674,"log_sentence_length":-0.2829414940473825,"comma_rate":-0.0,"dialogue_rate":0.4649065902437342,"question_exclaim_rate":-4.850872750493544,"vocabulary_ratio":0.0,"other_punctuation":-1.4149993683951052,"year":0.004727893276276829},"intercept":-0.8966967283374637,"ref":[-1.7431716672900741,-1.5845783024326217,-1.5619997487653041,-1.5282723030407244,-1.1311717123470988,-1.0678503583839838,-1.0454968547794579,-1.0345328620487368,-1.0323209636253665,-1.0123630140313313,-1.0074950417539963,-1.006255525124832,-0.9869603131090959,-0.9782105408093448,-0.9724466284719943,-0.9651178801426409,-0.9611056640287466,-0.9473497006296104,-0.9409459974256668,-0.87199781875451,-0.8569031832679209,-0.8554886779006968,-0.8322202858138842,-0.825842132243139,-0.8165313929236185,-0.8137264825548752,-0.8127837028129062,-0.8028254449389395,-0.7822566420838407,-0.7248654377575133,-0.7154057789775906,-0.6995988513780721,-0.6943655433842136,-0.6896796151052379,-0.6764328462567964,-0.66238522062854,-0.6527532300024285,-0.6434917357872135,-0.6348133841688012,-0.6257512801194683,-0.6202219192212831,-0.6194112957716184,-0.6062517587667974,-0.5923985772954198,-0.591623097610457,-0.5853369810908281,-0.5820961754492179,-0.570339968901605,-0.5691382502665175,-0.5662419608329242,-0.5608026086337113,-0.5509388404516146,-0.5484260728671392,-0.5366695879498328,-0.5236269377004154,-0.5155248464218493,-0.5104442488515223,-0.4991265301900186,-0.4639478810553205,-0.45518288116734784,-0.44995740936458806,-0.4433324195292504,-0.4342224391886288,-0.42843840548474976,-0.41846525312281113,-0.41611126005577515,-0.39330331168480026,-0.39317294789291257,-0.38401441155739857,-0.3788929197799097,-0.36460531826107545,-0.3619868797477591,-0.35657047219605087,-0.35412027356061426,-0.3528568087755294,-0.34892465922576055,-0.31935231807611164,-0.3075409449656058,-0.30524059156464045,-0.30441352249521725,-0.3005118602574247,-0.27391189084325174,-0.2725930845393131,-0.26368682876608507,-0.2518453866684728,-0.24471174123677042,-0.2436722941005841,-0.22887222293289622,-0.21541256709475054,-0.20542118708794288,-0.18117305319091248,-0.18000958350838492,-0.1794284576405777,-0.17139143411086455,-0.16911942158589188,-0.16736177055912915,-0.13515497058917714,-0.13381447053743412,-0.12996597774808738,-0.11966060860011407,-0.11242695526074276,-0.09951368072277245,-0.09413314216537227,-0.09385331258866902,-0.07243969082603041,-0.06854170055259534,-0.05676529989856516,-0.05071135714873176,-0.03631047375420959,-0.02376721961795003,-0.010171072376350065,-0.004070598924499902,-0.0006609554451523225,0.007946873949192468,0.020598106182954434,0.029455976042525367,0.05016829577866655,0.08044460992220148,0.0895919151494392,0.09211266964865039,0.09231493115660772,0.09600577654386544,0.097327009089616,0.10224165063977952,0.10841289895387074,0.1169554009493251,0.12017508254381137,0.12338284805337707,0.13720194125563256,0.1423920355410927,0.14897235561691768,0.20061046351176948,0.23463673454143918,0.2398513416952851,0.243860098610991,0.2573537374031555,0.27826907534284906,0.32120495714335273,0.3656689867374182,0.3690634639877216,0.3926531319068073,0.4060388356822501,0.4084687945053779,0.4129464979480274,0.4208157370749638,0.43152742146968837,0.4421149760806039,0.4421580159232822,0.45281046357521315,0.4659199819882057,0.5072942206573828,0.522109390053206,0.5872781461808322,0.6486852248799443,0.6839021625268858,0.704701031175543,0.7281043279652079,0.7370672699936022,0.7520967995890605,0.7825334147242636,0.787060408955499,0.7878149796385666,0.7891505543263849,0.8310209374629877,0.8444068298915822,0.8464732654283375,0.9037820223925069,0.9065465011880337,0.9323513063848318,0.9329936276059189,0.9707035470484858,0.9798439253739301,1.0276354491214033,1.0287113056461905,1.0975168774791086,1.105953646592381,1.1143510845949391,1.1166160896679411,1.1225217233944509,1.1342312527166758,1.137426415905371,1.1715192000556875,1.1758940540039449,1.2266341724528615,1.2269749879528788,1.2289651955728642,1.271678013759594,1.2828625619994263,1.3477372597522157,1.3793977330916105,1.4060361909169785,1.4200778321342638,1.4336106757804776,1.5051478204788902,1.5319226361805098,1.629312935584693,1.7408545348332058,1.7837958869906796,1.9937306300482067,2.4111650643440505]}};
const $=id=>document.getElementById(id);
function words(text){return text.trim().split(/\s+/u).filter(Boolean).length}
function analyze(text,year=null){
 const tokens=text.toLowerCase().match(/[\p{L}\p{Nl}\p{No}]+(?:[-’'][\p{L}\p{Nl}\p{No}]+)*/gu)||[];
 const n=tokens.length;
 if(!n)throw Error('Introdu un text care conține cuvinte.');
 const lengths=tokens.map(w=>[...w].length);
 const hits=r=>(text.match(r)||[]).length;
 const count=words(text),sentences=Math.max(1,hits(/[.!?…]+/g));
 const f={log_words:Math.log(count),mean_chars:lengths.reduce((a,b)=>a+b,0)/n,
 long_share:lengths.filter(v=>v>=8).length/n,short_share:lengths.filter(v=>v<=3).length/n,
 log_sentence_length:Math.log(n/sentences),comma_rate:hits(/,/g)/n,
 dialogue_rate:hits(/[—–„”«»"]/g)/n,question_exclaim_rate:hits(/[!?]/g)/n,
 vocabulary_ratio:new Set(tokens).size/n,other_punctuation:hits(/[:;()]/g)/n,year};
 const model=models[year===null?'Text Elastic Net':'Text + year Elastic Net'];
 const raw=model.intercept+Object.entries(model.weights).reduce((s,[key,w])=>s+f[key]*w,0);
 const score=model.ref.reduce((sum,r)=>sum+1/(1+Math.exp(r-raw)),0)*100/model.ref.length;
 return {raw,score,count,sentences};
}
for(let i=0;i<13;i++){
 const path=document.createElementNS('http://www.w3.org/2000/svg','path');
 path.setAttribute('d','M'+(3+i*8)+' 0 Q 35 '+(114-i*5)+' 175 '+(151-i*6));
 $('art').append(path);
}
const input=$('passage'),date=$('year');
function reset(){
 $('issue').textContent=$('note').textContent='';
 $('hint').textContent=words(input.value)+' cuvinte · recomandat 30–150';
 for(const id of ['count','sent','value'])$(id).textContent='—';
 $('fill').style.width='0%';
 $('explain').textContent='Aici vei vedea cum se compară textul tău cu 200 de fragmente literare românești.';
}
$('editor').oninput=reset;
$('clear').onclick=()=>{input.value=date.value='';reset();input.focus()};
$('sample').onclick=()=>{
 input.value='Dimineața, Ana a ieșit în curte cu o carte sub braț. A ales un loc la umbra mărului și a început să citească. De după gard s-a auzit un mieunat. A lăsat cartea pe bancă și s-a dus să vadă ce se întâmplă. Un pui de pisică se ascunsese printre flori.';
 date.value='';reset();input.focus();
};
$('about').onclick=()=>$('info').showModal();
$('close').onclick=()=>$('info').close();
$('editor').onsubmit=event=>{
 event.preventDefault();
 const text=input.value.trim(),yr=date.value.trim();
 const error=(field,msg)=>{$('issue').textContent=msg;field.focus()};
 if(!text)return error(input,'Introdu un fragment în limba română.');
 if(text.length>20000||words(text)>500)return error(input,'Alege un fragment mai scurt, de preferat între 30 și 150 de cuvinte.');
 if(words(text)<5)return error(input,'Introdu cel puțin 5 cuvinte. Pentru o estimare mai bună, folosește 30–150.');
 if(yr&&(!/^\d{4}$/.test(yr)||Number(yr)<1000||Number(yr)>new Date().getFullYear()))return error(date,'Introdu un an valid de patru cifre sau lasă câmpul gol.');
 let r;
 try{r=analyze(text,yr?Number(yr):null)}catch(e){return error(input,e.message)}
 $('issue').textContent='';
 const score=Math.round(r.score);
 $('value').textContent=score;
 $('count').textContent=r.count;
 $('sent').textContent=r.sentences;
 $('fill').style.width=score+'%';
 $('explain').textContent='Probabilitatea estimată ca un cititor să aleagă textul tău drept mai simplu decât un fragment ales la întâmplare din studiu este de '+score+'%.';
 const warnings=[];
 if(r.count<30||r.count>150)warnings.push('Lungimea diferă de cea a fragmentelor din studiu (30–150 de cuvinte).');
 if(yr&&(yr<1844||yr>2009))warnings.push('Anul este în afara perioadei studiate (1844–2009).');
 $('note').textContent=warnings.join(' ');
 if(matchMedia('(max-width:850px)').matches)$('result').scrollIntoView({block:'nearest'});
};
</script>
