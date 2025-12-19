# mahbodgame.github.io
// --- Lighting ---
const ambientlight = new THREE.Ambientlight(0xfffffff, 0.7);
scene.add(ambientlight);
const directionalLight = new THREE.DirectionalLight(0xfffffff, 0.5
);
directionalLight.postion.set(5, 5, 5);
scene.add(directionalLight);
