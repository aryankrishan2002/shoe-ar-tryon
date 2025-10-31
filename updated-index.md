# Updated HTML Code with 3D Shoe Model Loading

Replace your current HTML with this updated version that properly loads a 3D shoe model:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WebAR Shoe Try-On (Prototype)</title>
    <!-- Load Tailwind CSS for styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load three.js (3D library) -->
    <script type="importmap">
        {
            "imports": {
                "three": "https://cdn.jsdelivr.net/npm/three@0.164.1/build/three.module.js",
                "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.164.1/examples/jsm/"
            }
        }
    </script>
    <style>
        body {
            font-family: "Inter", sans-serif;
            margin: 0;
            padding: 0;
            overflow: hidden;
        }
        #camera-feed {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            z-index: 1;
            transform: scaleX(-1);
        }
        #ar-canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 10;
            background: transparent;
        }
        #ui-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 20;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            pointer-events: none;
        }
        #ui-overlay > * {
            pointer-events: auto;
        }
        #controls {
            pointer-events: auto;
        }
    </style>
</head>
<body class="bg-black">

    <video id="camera-feed" autoplay playsinline muted></video>
    <canvas id="ar-canvas"></canvas>

    <div id="ui-overlay" class="p-4 md:p-6 text-white">
        <header class="w-full flex justify-between items-center">
            <h1 class="text-xl font-bold text-shadow">Virtual Try-On</h1>
            <button class="w-10 h-10 rounded-full bg-black/30 backdrop-blur-sm flex items-center justify-center text-lg">👟</button>
        </header>

        <div id="message-box" class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 p-4 bg-black/50 backdrop-blur-md rounded-lg shadow-lg text-center">
            <p id="message-text">Requesting camera access...</p>
        </div>

        <footer id="controls" class="w-full bg-black/30 backdrop-blur-sm rounded-t-2xl p-4 shadow-lg opacity-0 transition-opacity duration-500">
            <div class="max-w-md mx-auto">
                <label for="size-slider" class="block text-sm font-medium text-center mb-2">Simulated Foot Size</label>
                <input id="size-slider" type="range" min="20" max="32" value="28" step="0.5" class="w-full h-2 bg-gray-600 rounded-lg appearance-none cursor-pointer">
                <div class="flex justify-between text-xs text-gray-300 mt-1">
                    <span>20cm</span>
                    <span id="size-display" class="font-bold text-base text-white">Size: US 10 / 28cm</span>
                    <span>32cm</span>
                </div>
            </div>
        </footer>
    </div>

    <script type="module">
        import * as THREE from 'three';
        import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
        import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

        // DOM Elements
        const video = document.getElementById('camera-feed');
        const canvas = document.getElementById('ar-canvas');
        const controlsUI = document.getElementById('controls');
        const sizeSlider = document.getElementById('size-slider');
        const sizeDisplay = document.getElementById('size-display');
        const messageBox = document.getElementById('message-box');
        const messageText = document.getElementById('message-text');

        let scene, camera, renderer;
        let shoeMesh; // This will be our 3D shoe model
        let controls;

        // Utility Functions
        function showMessage(text, isError = false) {
            messageText.textContent = text;
            messageBox.classList.remove('hidden');
            if (isError) {
                messageBox.classList.add('bg-red-500/50');
            } else {
                messageBox.classList.remove('bg-red-500/50');
            }
        }

        function hideMessage() {
            messageBox.classList.add('hidden');
        }

        // Camera Access
        async function setupCamera() {
            try {
                const stream = await navigator.mediaDevices.getUserMedia({ 
                    video: { facingMode: 'environment' }
                });
                video.srcObject = stream;
                video.addEventListener('loadedmetadata', () => {
                    video.play();
                    initThreeJS();
                    animate();
                    hideMessage();
                    controlsUI.classList.remove('opacity-0');
                });
            } catch (err) {
                console.error("Error accessing camera:", err);
                showMessage("Camera access denied. Showing 3D model only.", true);
                document.body.classList.add('bg-gray-800');
                initThreeJS();
                animate();
                controlsUI.classList.remove('opacity-0');
            }
        }

        // Three.js Setup
        function initThreeJS() {
            // Scene
            scene = new THREE.Scene();

            // Camera
            camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
            camera.position.z = 2.5;
            camera.position.y = 1;

            // Renderer
            renderer = new THREE.WebGLRenderer({ 
                canvas: canvas, 
                alpha: true
            });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(window.devicePixelRatio);

            // Lighting
            const ambientLight = new THREE.AmbientLight(0xffffff, 0.7);
            scene.add(ambientLight);
            const directionalLight = new THREE.DirectionalLight(0xffffff, 1);
            directionalLight.position.set(2, 5, 3);
            scene.add(directionalLight);

            // UPDATED: Load GLTF/GLB Shoe Model
            const loader = new GLTFLoader();
            showMessage("Loading 3D shoe model...");
            
            // IMPORTANT: Change 'models/shoe.glb' to your actual file path
            loader.load(
                'models/shoe.glb', // <-- PUT YOUR SHOE MODEL PATH HERE
                function(gltf) {
                    // Success callback
                    shoeMesh = gltf.scene;
                    
                    // Center and scale the model
                    const box = new THREE.Box3().setFromObject(shoeMesh);
                    const center = box.getCenter(new THREE.Vector3());
                    shoeMesh.position.sub(center);
                    
                    // Scale to reasonable size
                    const size = box.getSize(new THREE.Vector3());
                    const maxDim = Math.max(size.x, size.y, size.z);
                    const scale = 2 / maxDim;
                    shoeMesh.scale.multiplyScalar(scale);
                    
                    scene.add(shoeMesh);
                    hideMessage();
                    updateShoeSize(parseFloat(sizeSlider.value));
                },
                function(xhr) {
                    // Progress callback
                    const percentComplete = (xhr.loaded / xhr.total) * 100;
                    showMessage(`Loading: ${Math.round(percentComplete)}%`);
                },
                function(error) {
                    // Error callback
                    console.error('Error loading model:', error);
                    showMessage("Error loading shoe model. Using placeholder.", true);
                    
                    // Fallback: Create placeholder box if model fails
                    const shoeGeometry = new THREE.BoxGeometry(2, 0.8, 0.8);
                    const shoeMaterial = new THREE.MeshStandardMaterial({ 
                        color: 0x007bff,
                        roughness: 0.3,
                        metalness: 0.1
                    });
                    shoeMesh = new THREE.Mesh(shoeGeometry, shoeMaterial);
                    scene.add(shoeMesh);
                    updateShoeSize(parseFloat(sizeSlider.value));
                }
            );

            // Controls (to rotate the shoe)
            controls = new OrbitControls(camera, renderer.domElement);
            controls.enableDamping = true;
            controls.enablePan = false;
            controls.enableZoom = false;
            controls.target.set(0, 0, 0);

            // Handle window resizing
            window.addEventListener('resize', onWindowResize);
        }

        // Sizing Simulation
        function updateShoeSize(cm) {
            const baseCm = 28;
            const scale = cm / baseCm;
            
            if (shoeMesh) {
                shoeMesh.scale.set(scale, scale, scale);
            }

            const usSize = (cm - 18).toFixed(1);
            sizeDisplay.textContent = `Size: US ${usSize} / ${cm.toFixed(1)}cm`;
        }

        sizeSlider.addEventListener('input', (e) => {
            updateShoeSize(parseFloat(e.target.value));
        });

        // Render Loop
        function animate() {
            requestAnimationFrame(animate);
            
            if (controls) {
                controls.update();
            }

            if (renderer) {
                renderer.render(scene, camera);
            }
        }

        // Resize Handler
        function onWindowResize() {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        }

        // Start the App
        setupCamera();

    </script>
</body>
</html>
```

## Key Changes Made:

1. **Added GLTFLoader import** - Now properly imports the GLTF loader
2. **Replaced placeholder box** - Code now loads a real 3D model from file
3. **Added model centering** - Automatically centers the loaded model
4. **Added auto-scaling** - Scales model to fit screen properly
5. **Added loading progress** - Shows loading percentage
6. **Added error handling** - Falls back to box if model fails to load
7. **Improved lighting** - Better lighting for realistic shoe rendering

## Where to Place Your 3D Shoe File:

**IMPORTANT:** Replace `'models/shoe.glb'` on line 165 with your actual file path.

### Your Folder Structure Should Be:
```
project-folder/
├── index.html (this updated code)
└── models/
    └── shoe.glb (your 3D shoe model)
```

## Where to Get Free 3D Shoe Models:

1. **Sketchfab** - https://sketchfab.com (search "shoe" with GLB filter)
2. **CGTrader** - https://www.cgtrader.com/free-3d-models/shoe
3. **TurboSquid** - https://www.turbosquid.com (filter for free GLB models)
4. **Poly Pizza** - https://poly.pizza (search "shoe")

## File Format Requirements:

- ✅ Use `.glb` files (recommended - single file)
- ✅ Use `.gltf` files (works but needs textures separate)
- ❌ Don't use `.obj`, `.fbx`, `.blend` (need different loaders)

## Testing Locally Before GitHub:

You CANNOT just double-click the HTML file. You need a local server:

1. **Option 1 - Python (if installed):**
   ```
   python -m http.server 8000
   ```
   Then visit: http://localhost:8000

2. **Option 2 - VS Code:**
   - Install "Live Server" extension
   - Right-click index.html → "Open with Live Server"

3. **Option 3 - Node.js (if installed):**
   ```
   npx http-server
   ```
