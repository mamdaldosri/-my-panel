
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>CART3R CITY</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#05080d;font-family:Arial;color:white;touch-action:none}
canvas{display:block}
#ui{position:fixed;inset:0;pointer-events:none}
.top{position:absolute;top:18px;left:18px;right:18px;display:flex;justify-content:space-between;align-items:center}
.logo{font-size:20px;font-weight:900;letter-spacing:2px;text-shadow:0 0 15px #00d9ff}
.status{background:#07131ddd;border:1px solid #13c9e8;padding:9px 13px;border-radius:10px;font-size:11px}
#mission{position:absolute;top:78px;left:18px;background:#07131ddd;border-left:3px solid #00d9ff;padding:12px 16px;border-radius:8px;font-size:12px}
#speed{position:absolute;right:20px;bottom:125px;font-size:35px;font-weight:900;text-shadow:0 0 18px #00cfff}
#speed small{font-size:11px;color:#9db7c3}
.controls{position:absolute;bottom:24px;left:18px;right:18px;display:flex;justify-content:space-between;align-items:end}
.pad{display:flex;gap:10px;pointer-events:auto}
.btn{width:62px;height:62px;border-radius:18px;border:1px solid #75dfff88;background:#071b2acc;color:white;font-size:23px;display:grid;place-items:center;user-select:none}
.btn:active{background:#087eaa}
.rightpad{display:flex;gap:10px;align-items:end}
#gas{height:90px;background:#063c4cdd}
#brake{height:70px;background:#32151bdd}
#cameraBtn{position:absolute;right:20px;top:78px;pointer-events:auto}
#loading{position:fixed;inset:0;display:grid;place-items:center;background:#05080d;z-index:5;font-weight:bold;letter-spacing:3px}
#loading span{color:#00d9ff}
#hint{position:absolute;bottom:105px;left:50%;transform:translateX(-50%);font-size:10px;color:#a8c2ce;white-space:nowrap}
</style>
</head>
<body>
<div id="loading">CART3R <span>CITY</span> — LOADING</div>
<div id="ui">
 <div class="top">
  <div class="logo">CART3R CITY</div>
  <div class="status">● LIVE CITY <span id="clock">18:30</span></div>
 </div>
 <div id="mission">المهمة الحالية<br><b>استكشف المدينة</b></div>
 <button class="btn" id="cameraBtn">◉</button>
 <div id="speed">000 <small>KM/H</small></div>
 <div id="hint">اسحب أزرار الاتجاه للتحكم بالسيارة</div>
 <div class="controls">
  <div class="pad">
   <button class="btn" id="left">◀</button>
   <button class="btn" id="right">▶</button>
  </div>
  <div class="rightpad">
   <button class="btn" id="brake">فرامل</button>
   <button class="btn" id="gas">▲</button>
  </div>
 </div>
</div>
<script type="module">
import * as THREE from
'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';

const loading=document.getElementById('loading');
const scene=new THREE.Scene();
scene.background=new THREE.Color(0x879baa);
scene.fog=new THREE.FogExp2(0x879baa,0.0025);

const camera=new THREE.PerspectiveCamera(65,innerWidth/innerHeight,.1,1200);
const renderer=new THREE.WebGLRenderer({antialias:true,powerPreference:'high-performance'});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,1.6));
renderer.shadowMap.enabled=true;
renderer.shadowMap.type=THREE.PCFSoftShadowMap;
renderer.toneMapping=THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure=1.15;
document.body.prepend(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xc7e8ff,0x26303b,2));
const sun=new THREE.DirectionalLight(0xffe2bd,3);
sun.position.set(-100,160,80);
sun.castShadow=true;
sun.shadow.mapSize.set(1024,1024);
sun.shadow.camera.left=-130;sun.shadow.camera.right=130;
sun.shadow.camera.top=130;sun.shadow.camera.bottom=-130;
scene.add(sun);

const mat=(color,rough=.8,metal=0)=>new THREE.MeshStandardMaterial({color,roughness:rough,metalness:metal});
const roadMat=mat(0x202a33);
const sidewalkMat=mat(0x68727b);
const white=mat(0xe8eef2);
const glass= new THREE.MeshStandardMaterial({color:0x19394b,metalness:.6,roughness:.2});
const buildingMats=[0x687c8a,0x8a8d91,0x475967,0x9b9b94,0x45515e].map(c=>mat(c));
const ground=new THREE.Mesh(new THREE.PlaneGeometry(1000,1000),mat(0x303c3d));
ground.rotation.x=-Math.PI/2;ground.position.y=-.3;ground.receiveShadow=true;scene.add(ground);

// City road grid
const roadGroup=new THREE.Group();scene.add(roadGroup);
for(let i=-5;i<=5;i++){
 let x=i*42;
 let r=new THREE.Mesh(new THREE.BoxGeometry(13,.12,470),roadMat);
 r.position.set(x,.02,0);roadGroup.add(r);
 let r2=new THREE.Mesh(new THREE.BoxGeometry(470,.12,13),roadMat);
 r2.position.set(0,.025,x);roadGroup.add(r2);
 // road lane markers
 for(let z=-220;z<220;z+=12){
  let line=new THREE.Mesh(new THREE.BoxGeometry(.18,.03,4),white);
  line.position.set(x,.1,z);roadGroup.add(line);
  let line2=new THREE.Mesh(new THREE.BoxGeometry(4,.03,.18),white);
  line2.position.set(z,.1,x);roadGroup.add(line2);
 }
}

// Procedural city blocks
const buildings=new THREE.Group();scene.add(buildings);
let seed=42;
function rand(){seed=(seed*1664525+1013904223)>>>0;return seed/4294967296}
for(let x=-5;x<=5;x++)for(let z=-5;z<=5;z++){
 if(Math.abs(x)<1&&Math.abs(z)<1)continue;
 for(let n=0;n<3;n++){
  let bx=x*42+(rand()-.5)*22;
  let bz=z*42+(rand()-.5)*22;
  let w=8+rand()*10,d=8+rand()*10,h=12+rand()*65;
  let b=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),buildingMats[Math.floor(rand()*buildingMats.length)]);
  b.position.set(bx,h/2,bz);b.castShadow=true;b.receiveShadow=true;buildings.add(b);
  let roof=new THREE.Mesh(new THREE.BoxGeometry(w+.3,.5,d+.3),mat(0x303d47));
  roof.position.set(bx,h+.25,bz);buildings.add(roof);
  // windows
  const winmat=new THREE.MeshStandardMaterial({color:0x9dd9ed,emissive:0x24536a,emissiveIntensity:.4,roughness:.3});
  for(let yy=4;yy<h-2;yy+=5){
   for(let xx=-w/2+1;xx<w/2-1;xx+=2.5){
    let win=new THREE.Mesh(new THREE.BoxGeometry(.9,1.5,.08),winmat);
    win.position.set(bx+xx,yy,bz+d/2+.05);buildings.add(win);
   }
  }
 }
}

// Player car
const car=new THREE.Group();scene.add(car);
const body=new THREE.Mesh(new THREE.BoxGeometry(2.2,.7,4.4),mat(0x073e70,.28,.65));
body.position.y=.85;body.castShadow=true;car.add(body);
const cabin=new THREE.Mesh(new THREE.BoxGeometry(1.65,.75,2),glass);
cabin.position.set(0,1.52,-.25);cabin.castShadow=true;car.add(cabin);
const hood=new THREE.Mesh(new THREE.BoxGeometry(2.05,.18,1.2),mat(0x087fc1,.25,.6));
hood.position.set(0,1.16,1.35);car.add(hood);
const wheelMat=mat(0x101318,.7);
const wheels=[];
for(let x of [-1.08,1.08])for(let z of [-1.35,1.35]){
 let wheel=new THREE.Mesh(new THREE.CylinderGeometry(.43,.43,.25,20),wheelMat);
 wheel.rotation.z=Math.PI/2;wheel.position.set(x,.48,z);car.add(wheel);wheels.push(wheel);
}
const lampmat=new THREE.MeshStandardMaterial({color:0xffffff,emissive:0xffffff,emissiveIntensity:2});
for(let x of [-.7,.7]){
 let lamp=new THREE.Mesh(new THREE.BoxGeometry(.4,.18,.08),lampmat);
 lamp.position.set(x,.95,2.22);car.add(lamp);
}
car.position.set(0,0,0);

// Distant decorative traffic
const traffic=[];
for(let i=0;i<12;i++){
 let v=new THREE.Group();
 let m=new THREE.Mesh(new THREE.BoxGeometry(1.8,.8,3.5),mat([0xb33b35,0xd6d6d6,0x232e40][i%3]));
 m.position.y=.65;v.add(m);
 v.position.set((i%2?42:-42),0,-180+i*30);
 scene.add(v);traffic.push(v);
}

// Controls
let gas=0,brake=0,left=0,right=0;
function hold(id,on,off){
 const el=document.getElementById(id);
 el.addEventListener('pointerdown',e=>{e.preventDefault();el.setPointerCapture(e.pointerId);on()});
 el.addEventListener('pointerup',off);
 el.addEventListener('pointercancel',off);
 el.addEventListener('lostpointercapture',off);
}
hold('gas',()=>gas=1,()=>gas=0);
hold('brake',()=>brake=1,()=>brake=0);
hold('left',()=>left=1,()=>left=0);
hold('right',()=>right=1,()=>right=0);

let speed=0,angle=0,camMode=0;
document.getElementById('cameraBtn').onclick=()=>camMode=(camMode+1)%2;
addEventListener('keydown',e=>{
 if(e.key==='ArrowUp'||e.key==='w')gas=1;
 if(e.key==='ArrowDown'||e.key==='s')brake=1;
 if(e.key==='ArrowLeft'||e.key==='a')left=1;
 if(e.key==='ArrowRight'||e.key==='d')right=1;
});
addEventListener('keyup',e=>{
 if(['ArrowUp','w'].includes(e.key))gas=0;
 if(['ArrowDown','s'].includes(e.key))brake=0;
 if(['ArrowLeft','a'].includes(e.key))left=0;
 if(['ArrowRight','d'].includes(e.key))right=0;
});

const clockEl=document.getElementById('clock');
let elapsed=0;
const clock=new THREE.Clock();
function animate(){
 requestAnimationFrame(animate);
 let dt=Math.min(clock.getDelta(),.035);
 elapsed+=dt;
 // Driving physics
 if(gas)speed+=25*dt;
 else speed*=Math.pow(.985,dt*60);
 if(brake)speed-=40*dt;
 speed=THREE.MathUtils.clamp(speed,-12,65);
 let steer=(right-left);
 angle-=steer*dt*(.9+Math.abs(speed)*.018);
 car.rotation.y=angle;
 car.position.x+=Math.sin(angle)*speed*dt;
 car.position.z+=Math.cos(angle)*speed*dt;
 // road world bounds
 car.position.x=THREE.MathUtils.clamp(car.position.x,-225,225);
 car.position.z=THREE.MathUtils.clamp(car.position.z,-225,225);
 wheels.forEach(w=>w.rotation.x+=speed*dt*1.8);
 // Camera chase
 let back=new THREE.Vector3(Math.sin(angle),0,Math.cos(angle));
 let desired=car.position.clone().add(back.multiplyScalar(camMode?2:-9));
 desired.y+=camMode?2.2:5;
 if(camMode===0)desired.y+=1;
 camera.position.lerp(desired,.09);
 let look=car.position.clone();
 look.y+=camMode?1.5:1;
 look.add(new THREE.Vector3(-Math.sin(angle)*2,0,-Math.cos(angle)*2));
 camera.lookAt(look);
 // Moving traffic
 traffic.forEach((v,i)=>{
  v.position.z+=dt*(8+i%4);
  if(v.position.z>240)v.position.z=-240;
 });
 document.getElementById('speed').innerHTML=
 String(Math.round(Math.abs(speed)*3.6)).padStart(3,'0')+' <small>KM/H</small>';
 let total=Math.floor(elapsed);
 clockEl.textContent=String(18+Math.floor(total/60)%6).padStart(2,'0')+':'+String(total%60).padStart(2,'0');
 // Smooth atmosphere variation
 let night=(Math.sin(elapsed*.025)+1)/2;
 sun.intensity=1.2+night*2;
 renderer.render(scene,camera);
}
camera.position.set(0,7,-10);
animate();
loading.style.display='none';

addEventListener('resize',()=>{
 camera.aspect=innerWidth/innerHeight;
 camera.updateProjectionMatrix();
 renderer.setSize(innerWidth,innerHeight);
});
</script>
</body>
</html>
