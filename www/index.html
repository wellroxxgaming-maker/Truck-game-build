import * as THREE from 'https://unpkg.com/three@0.160.0/build/three.module.js';

const canvas = document.getElementById('game-canvas');
const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.05;

const scene = new THREE.Scene();
const fogColor = new THREE.Color(0xdba878);
scene.background = new THREE.Color(0xe6b98e);
scene.fog = new THREE.FogExp2(fogColor, 0.0045);

const camera = new THREE.PerspectiveCamera(65, window.innerWidth / window.innerHeight, 0.5, 900);
camera.position.set(0, 3.2, 8);

const sunLight = new THREE.DirectionalLight(0xffcf88, 2.8);
sunLight.position.set(-80, 32, -120);
sunLight.castShadow = true;
sunLight.shadow.mapSize.set(1024, 1024);
sunLight.shadow.camera.near = 10;
sunLight.shadow.camera.far = 350;
const d = 80;
sunLight.shadow.camera.left = -d; sunLight.shadow.camera.right = d;
sunLight.shadow.camera.top = d; sunLight.shadow.camera.bottom = -d;
scene.add(sunLight);

const hemiLight = new THREE.HemisphereLight(0xffe0b5, 0x3b4d2b, 0.85);
scene.add(hemiLight);

const sunDisc = new THREE.Mesh(
  new THREE.SphereGeometry(12, 24, 24),
  new THREE.MeshBasicMaterial({ color: 0xfff5d6, fog: false })
);
sunDisc.position.set(-160, 58, -320);
scene.add(sunDisc);

function createRoadTexture() {
  const c = document.createElement('canvas');
  c.width = 512; c.height = 512;
  const ctx = c.getContext('2d');
  ctx.fillStyle = '#333538';
  ctx.fillRect(0, 0, 512, 512);
  for (let i = 0; i < 18000; i++) {
    const x = Math.random() * 512;
    const y = Math.random() * 512;
    const g = 35 + Math.floor(Math.random() * 45);
    ctx.fillStyle = `rgb(${g},${g},${g})`;
    ctx.fillRect(x, y, 2, 2);
  }
  ctx.fillStyle = '#e8e8e8';
  ctx.fillRect(18, 0, 12, 512);
  ctx.fillRect(482, 0, 12, 512);
  for (let y = 0; y < 512; y += 64) {
    ctx.fillRect(250, y + 8, 12, 34);
  }
  const tex = new THREE.CanvasTexture(c);
  tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
  tex.repeat.set(1, 14);
  tex.anisotropy = 8;
  return tex;
}
const roadTex = createRoadTexture();
const roadMat = new THREE.MeshStandardMaterial({
  map: roadTex, roughness: 0.42, metalness: 0.08
});
const grassMat = new THREE.MeshStandardMaterial({ color: 0x3f5428, roughness: 0.95 });
const railMat = new THREE.MeshStandardMaterial({ color: 0x8a8f94, roughness: 0.5, metalness: 0.6 });

function createCurvedVista() {
  const c = document.createElement('canvas');
  c.width = 1024; c.height = 256;
  const ctx = c.getContext('2d');
  const grad = ctx.createLinearGradient(0, 0, 0, 256);
  grad.addColorStop(0, 'rgba(230,185,142,0)');
  grad.addColorStop(1, 'rgba(85,78,65,0.92)');
  ctx.fillStyle = grad;
  ctx.beginPath();
  ctx.moveTo(0, 256);
  for (let x = 0; x <= 1024; x += 32) {
    const h = 90 + Math.sin(x * 0.012) * 35 + Math.cos(x * 0.03) * 20;
    ctx.lineTo(x, h);
  }
  ctx.lineTo(1024, 256);
  ctx.closePath();
  ctx.fill();
  const tex = new THREE.CanvasTexture(c);
  const geo = new THREE.CylinderGeometry(380, 380, 140, 32, 1, true);
  const mat = new THREE.MeshBasicMaterial({ map: tex, side: THREE.BackSide, transparent: true, fog: true });
  const vista = new THREE.Mesh(geo, mat);
  vista.position.y = 40;
  return vista;
}
const vistaBackdrop = createCurvedVista();
scene.add(vistaBackdrop);

function createTree(x, z, scale = 1) {
  const g = new THREE.Group();
  const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.35, 2.5, 6), new THREE.MeshStandardMaterial({ color: 0x3b2a1e }));
  trunk.position.y = 1.25;
  g.add(trunk);
  const folMat = new THREE.MeshStandardMaterial({ color: 0x263b1e, roughness: 0.9 });
  for (let i = 0; i < 3; i++) {
    const cone = new THREE.Mesh(new THREE.ConeGeometry(2.2 - i * 0.5, 3.8 - i * 0.6, 7), folMat);
    cone.position.y = 3.2 + i * 2.1;
    cone.castShadow = true;
    g.add(cone);
  }
  g.position.set(x, 0, z);
  g.scale.setScalar(scale);
  return g;
}

function createHomeAndGarage(parent) {
  const house = new THREE.Mesh(new THREE.BoxGeometry(10, 4.5, 8), new THREE.MeshStandardMaterial({ color: 0xd9cbb8, roughness: 0.85 }));
  house.position.set(16, 2.25, -18);
  house.castShadow = true; house.receiveShadow = true;
  parent.add(house);

  const roof = new THREE.Mesh(new THREE.ConeGeometry(8, 3, 4), new THREE.MeshStandardMaterial({ color: 0x6e3528 }));
  roof.position.set(16, 6, -18); roof.rotation.y = Math.PI / 4;
  parent.add(roof);

  const bedFrame = new THREE.Mesh(new THREE.BoxGeometry(2.2, 0.5, 3.0), new THREE.MeshStandardMaterial({ color: 0x5c3a21 }));
  bedFrame.position.set(13, 0.25, -12);
  parent.add(bedFrame);
  const mattress = new THREE.Mesh(new THREE.BoxGeometry(2.0, 0.35, 2.8), new THREE.MeshStandardMaterial({ color: 0xe6e6e6 }));
  mattress.position.set(13, 0.6, -12);
  parent.add(mattress);

  const tv = new THREE.Mesh(new THREE.BoxGeometry(2.4, 1.4, 0.15), new THREE.MeshStandardMaterial({ color: 0x111111, emissive: 0x220000 }));
  tv.position.set(16, 1.8, -13.5);
  parent.add(tv);

  const garage = new THREE.Mesh(new THREE.BoxGeometry(9, 5.2, 12), new THREE.MeshStandardMaterial({ color: 0x5b646e, roughness: 0.7 }));
  garage.position.set(27, 2.6, -18);
  garage.castShadow = true;
  parent.add(garage);
}

const CHUNK_LEN = 120;
const chunks = new Map();

function buildChunk(index) {
  const group = new THREE.Group();
  const zStart = -index * CHUNK_LEN;

  const road = new THREE.Mesh(new THREE.PlaneGeometry(14, CHUNK_LEN), roadMat);
  road.rotation.x = -Math.PI / 2;
  road.position.set(0, 0.02, zStart - CHUNK_LEN / 2);
  road.receiveShadow = true;
  group.add(road);

  const ground = new THREE.Mesh(new THREE.PlaneGeometry(240, CHUNK_LEN), grassMat);
  ground.rotation.x = -Math.PI / 2;
  ground.position.set(0, 0, zStart - CHUNK_LEN / 2);
  ground.receiveShadow = true;
  group.add(ground);

  const leftRail = new THREE.Mesh(new THREE.BoxGeometry(0.25, 0.7, CHUNK_LEN), railMat);
  leftRail.position.set(-7.6, 0.55, zStart - CHUNK_LEN / 2);
  const rightRail = leftRail.clone();
  rightRail.position.x = 7.6;
  group.add(leftRail, rightRail);

  for (let i = 0; i < 16; i++) {
    const side = Math.random() > 0.5 ? 1 : -1;
    const x = side * (12 + Math.random() * 45);
    const z = zStart - Math.random() * CHUNK_LEN;
    if (index === 0 && side === 1 && x < 34 && z > -28) continue;
    group.add(createTree(x, z, 0.8 + Math.random() * 0.9));
  }

  if (index === 0) createHomeAndGarage(group);

  if (index > 0 && index % 3 === 0) {
    const shop = new THREE.Mesh(new THREE.BoxGeometry(8, 3.8, 10), new THREE.MeshStandardMaterial({ color: 0x3b4958 }));
    shop.position.set(14, 1.9, zStart - 50);
    group.add(shop);
  }

  scene.add(group);
  chunks.set(index, group);
}

function updateChunks(playerZ) {
  const currentChunk = Math.floor(-playerZ / CHUNK_LEN);
  for (let i = currentChunk - 1; i <= currentChunk + 3; i++) {
    if (i >= 0 && !chunks.has(i)) buildChunk(i);
  }
  for (const [idx, grp] of chunks.entries()) {
    if (idx < currentChunk - 1 || idx > currentChunk + 3) {
      scene.remove(grp);
      chunks.delete(idx);
    }
  }
  document.getElementById('hud-info').innerText =
    `Chunk: ${currentChunk} | Pos: ${Math.floor(-playerZ)}m | Speed: ${Math.abs(Math.round(speed * 18))} km/h`;
}

function applyGraphics() {
  const b = document.getElementById('s-bright').value;
  const c = document.getElementById('s-contrast').value;
  const s = document.getElementById('s-sat').value;
  const sh = document.getElementById('s-sharp').value;
  const cl = document.getElementById('s-clarity').value;
  document.getElementById('val-bright').innerText = b;
  document.getElementById('val-contrast').innerText = c;
  document.getElementById('val-sat').innerText = s;
  document.getElementById('val-sharp').innerText = sh;
  document.getElementById('val-clarity').innerText = cl;
  const totalContrast = parseFloat(c) + parseFloat(cl) * 0.15 + parseFloat(sh) * 0.1;
  canvas.style.filter = `brightness(${b}) contrast(${totalContrast.toFixed(2)}) saturate(${s})`;
}
['s-bright', 's-contrast', 's-sat', 's-sharp', 's-clarity'].forEach(id => {
  document.getElementById(id).addEventListener('input', applyGraphics);
});
applyGraphics();

document.getElementById('settings-btn').onclick = () => {
  const p = document.getElementById('graphics-panel');
  p.style.display = p.style.display === 'none' ? 'block' : 'none';
};

window.toggleTV = () => {
  const m = document.getElementById('tv-modal');
  m.style.display = m.style.display === 'flex' ? 'none' : 'flex';
};
document.getElementById('tv-btn').onclick = window.toggleTV;

let move = { fwd: false, bck: false, lft: false, rgt: false };
let speed = 0;
const bind = (id, key) => {
  const el = document.getElementById(id);
  el.onpointerdown = () => move[key] = true;
  el.onpointerup = el.onpointerleave = () => move[key] = false;
};
bind('btn-gas', 'fwd'); bind('btn-brake', 'bck');
bind('btn-left', 'lft'); bind('btn-right', 'rgt');

function animate() {
  requestAnimationFrame(animate);
  if (move.fwd) speed = Math.min(speed + 0.08, 3.5);
  else if (move.bck) speed = Math.max(speed - 0.1, -1.5);
  else speed *= 0.94;

  camera.position.z -= speed;
  if (move.lft) camera.position.x = Math.max(camera.position.x - 0.25, -6.5);
  if (move.rgt) camera.position.x = Math.min(camera.position.x + 0.25, 6.5);

  vistaBackdrop.position.z = camera.position.z;
  sunDisc.position.z = camera.position.z - 320;
  sunLight.position.z = camera.position.z - 120;

  updateChunks(camera.position.z);
  renderer.render(scene, camera);
}
updateChunks(camera.position.z);
animate();

window.onresize = () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
};
