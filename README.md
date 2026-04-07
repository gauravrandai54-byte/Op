<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>3D Portfolio | Neon Pulse</title>
    <style>
        /* ----- RESET & GLOBAL STYLES ----- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', 'Segoe UI', sans-serif;
            overflow-x: hidden;
            color: #ffffff;
            background-color: #050510; /* fallback deep dark */
        }

        /* Import Google Font for cleaner look */
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;800&display=swap');

        /* Canvas 3D background */
        canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            display: block;
        }

        /* Overlay content */
        .content {
            position: relative;
            z-index: 10;
            background: transparent;
        }

        /* Each section takes full viewport */
        section {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 2rem;
            backdrop-filter: blur(4px);
        }

        /* Hero section */
        .hero {
            text-align: center;
        }
        .hero h1 {
            font-size: 5rem;
            margin-bottom: 0.5rem;
            background: linear-gradient(135deg, #a855f7, #06b6d4, #ec4899);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            animation: titlePulse 3s ease-in-out infinite;
        }
        @keyframes titlePulse {
            0% { opacity: 0.9; text-shadow: 0 0 5px #a855f7; }
            50% { opacity: 1; text-shadow: 0 0 20px #ec4899; }
            100% { opacity: 0.9; text-shadow: 0 0 5px #06b6d4; }
        }
        .hero p {
            font-size: 1.5rem;
            margin-bottom: 2rem;
            color: #e2e8f0;
            letter-spacing: 1px;
        }
        .cta {
            padding: 0.9rem 2rem;
            font-size: 1.1rem;
            background: linear-gradient(95deg, #a855f7, #06b6d4);
            border: none;
            border-radius: 50px;
            color: white;
            cursor: pointer;
            font-weight: 600;
            transition: transform 0.3s, box-shadow 0.3s;
            box-shadow: 0 0 15px rgba(168,85,247,0.5);
        }
        .cta:hover {
            transform: scale(1.05);
            box-shadow: 0 0 25px #06b6d4;
        }

        /* Cards & Sections with neon glassmorphism */
        .about, .projects, .contact {
            background: rgba(10, 10, 30, 0.65);
            backdrop-filter: blur(12px);
            border-radius: 28px;
            border: 1px solid rgba(168, 85, 247, 0.4);
            max-width: 1200px;
            width: 90%;
            margin: 2rem auto;
            padding: 2.5rem;
            transition: all 0.3s;
            box-shadow: 0 8px 32px rgba(0,0,0,0.2);
        }
        .about:hover, .projects:hover, .contact:hover {
            border-color: #06b6d4;
            box-shadow: 0 0 25px rgba(6,182,212,0.3);
        }

        h2 {
            font-size: 2.5rem;
            margin-bottom: 1.5rem;
            background: linear-gradient(120deg, #f0f0ff, #c084fc);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            display: inline-block;
        }

        .skills {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
            justify-content: center;
            margin-top: 1rem;
        }
        .skill {
            padding: 0.5rem 1.2rem;
            background: rgba(6, 182, 212, 0.15);
            border-radius: 40px;
            border: 1px solid #06b6d4;
            font-weight: 500;
            transition: 0.2s;
        }
        .skill:hover {
            background: #a855f7;
            border-color: #a855f7;
            transform: translateY(-3px);
        }

        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 2rem;
            margin-top: 1rem;
        }
        .project-card {
            background: rgba(0, 0, 0, 0.5);
            border-radius: 24px;
            padding: 1.8rem;
            transition: all 0.3s ease;
            cursor: pointer;
            border: 1px solid rgba(168, 85, 247, 0.5);
            backdrop-filter: blur(4px);
        }
        .project-card:hover {
            transform: translateY(-10px);
            background: rgba(168, 85, 247, 0.2);
            border-color: #ec4899;
            box-shadow: 0 10px 25px -5px rgba(236,72,153,0.4);
        }
        .project-card h3 {
            font-size: 1.6rem;
            margin-bottom: 0.5rem;
            color: #f0f0ff;
        }
        .project-card p {
            color: #cbd5e1;
        }

        .social-links {
            display: flex;
            gap: 2rem;
            margin-top: 1.5rem;
            flex-wrap: wrap;
            justify-content: center;
        }
        .social-links a {
            color: white;
            text-decoration: none;
            font-size: 1.2rem;
            padding: 0.5rem 1rem;
            border-radius: 40px;
            background: rgba(6,182,212,0.2);
            transition: all 0.2s;
        }
        .social-links a:hover {
            background: #a855f7;
            color: white;
            box-shadow: 0 0 12px #a855f7;
        }

        /* Smooth scroll navigation */
        nav {
            position: fixed;
            top: 20px;
            right: 25px;
            z-index: 20;
            display: flex;
            gap: 1.2rem;
            background: rgba(0,0,0,0.5);
            backdrop-filter: blur(12px);
            padding: 0.7rem 1.8rem;
            border-radius: 60px;
            border: 1px solid rgba(168,85,247,0.5);
        }
        nav a {
            color: #e2e8f0;
            text-decoration: none;
            font-weight: 600;
            transition: 0.2s;
        }
        nav a:hover {
            color: #06b6d4;
            text-shadow: 0 0 6px #06b6d4;
        }

        /* responsive */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2.5rem; }
            .hero p { font-size: 1rem; }
            section { padding: 1.2rem; }
            nav { top: 10px; right: 15px; padding: 0.4rem 1rem; gap: 0.8rem; }
            .about, .projects, .contact { padding: 1.5rem; }
            h2 { font-size: 1.8rem; }
        }
    </style>
</head>
<body>

    <!-- Navigation for smooth scroll -->
    <nav>
        <a href="#home">HOME</a>
        <a href="#about">ABOUT</a>
        <a href="#projects">WORK</a>
        <a href="#contact">CONTACT</a>
    </nav>

    <div class="content">
        <!-- Hero Section -->
        <section id="home" class="hero">
            <h1>Alex Rivera</h1>
            <p>3D Visual Artist & Creative Technologist</p>
            <button class="cta" onclick="document.getElementById('projects').scrollIntoView({behavior: 'smooth'})">EXPLORE WORK</button>
        </section>

        <!-- About Section -->
        <section id="about" class="about">
            <h2>✦ Immersive Narratives ✦</h2>
            <p style="margin-bottom: 1.5rem; max-width: 800px; line-height: 1.6;">Blending code, light, and motion to craft interactive 3D experiences. Specializing in WebGL and real-time visuals.</p>
            <div class="skills">
                <span class="skill">Three.js</span>
                <span class="skill">React Three Fiber</span>
                <span class="skill">WebGL</span>
                <span class="skill">Blender</span>
                <span class="skill">GSAP</span>
                <span class="skill">Shader Magic</span>
            </div>
        </section>

        <!-- Projects Section (3 cards) -->
        <section id="projects" class="projects">
            <h2>✦ Featured Creations ✦</h2>
            <div class="projects-grid">
                <div class="project-card">
                    <h3>NEBULA DRIFT</h3>
                    <p>Interactive particle universe with real-time shaders.</p>
                </div>
                <div class="project-card">
                    <h3>CYBER SPHERE</h3>
                    <p>Immersive 3D product configurator & storytelling.</p>
                </div>
                <div class="project-card">
                    <h3>NEON GEOMETRY</h3>
                    <p>Generative art piece using Three.js post-processing.</p>
                </div>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="contact">
            <h2>✦ Let's Connect ✦</h2>
            <p style="margin-bottom: 0.8rem;">alex.rivera@neonforge.studio</p>
            <div class="social-links">
                <a href="#">Instagram</a>
                <a href="#">GitHub</a>
                <a href="#">LinkedIn</a>
                <a href="#">Behance</a>
            </div>
        </section>
    </div>

    <!-- Import Three.js via CDN -->
    <script type="importmap">
        {
            "imports": {
                "three": "https://unpkg.com/three@0.128.0/build/three.module.js"
            }
        }
    </script>

    <script type="module">
        import * as THREE from 'three';

        // ----- 1. Setup Scene, Camera, Renderer -----
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x050510); // deep neon dark
        scene.fog = new THREE.FogExp2(0x050510, 0.0015); // subtle fog for depth

        // Camera: perspective, positioned to see center object
        const camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 1000);
        camera.position.set(0, 1.5, 9);
        
        const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: false });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(window.devicePixelRatio);
        document.body.appendChild(renderer.domElement);

        // ----- 2. Lighting with neon feel and mouse-following light -----
        // Ambient for base illumination
        const ambientLight = new THREE.AmbientLight(0x22223b);
        scene.add(ambientLight);
        
        // Main directional light to enhance shape
        const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
        dirLight.position.set(2, 3, 4);
        scene.add(dirLight);
        
        // Colorful point lights for neon effect
        const purpleLight = new THREE.PointLight(0xa855f7, 1.2);
        purpleLight.position.set(2, 2, 3);
        scene.add(purpleLight);
        
        const cyanLight = new THREE.PointLight(0x06b6d4, 0.9);
        cyanLight.position.set(-2, 1, 4);
        scene.add(cyanLight);
        
        // Mouse-following light: creates interactive color shift
        const mouseLight = new THREE.PointLight(0xff66cc, 0.8);
        mouseLight.distance = 12;
        mouseLight.decay = 1.5;
        scene.add(mouseLight);
        
        // Back rim light for glow effect on the torus knot
        const backLight = new THREE.PointLight(0xec4899, 0.7);
        backLight.position.set(0, 1, -4);
        scene.add(backLight);
        
        // ----- 3. Central Object: Torus Knot (glowing effect via emissive material + extra glow halo)
        const geometry = new THREE.TorusKnotGeometry(1.1, 0.32, 280, 48, 3, 4);
        const material = new THREE.MeshStandardMaterial({
            color: 0xdd88ff,
            emissive: 0x441166,
            emissiveIntensity: 0.65,
            metalness: 0.75,
            roughness: 0.25,
            flatShading: false
        });
        const torusKnot = new THREE.Mesh(geometry, material);
        scene.add(torusKnot);
        
        // Additional glowing aura: Add a slightly larger wireframe torus knot with transparency
        const glowGeometry = new THREE.TorusKnotGeometry(1.18, 0.36, 280, 48, 3, 4);
        const glowMaterial = new THREE.MeshBasicMaterial({
            color: 0xbb66ff,
            transparent: true,
            opacity: 0.2,
            wireframe: true
        });
        const glowMesh = new THREE.Mesh(glowGeometry, glowMaterial);
        scene.add(glowMesh);
        
        // ----- 4. Particle System (Floating stars) + Mouse Follow behavior -----
        const PARTICLE_COUNT = 2200;
        const particlesGeometry = new THREE.BufferGeometry();
        const particlePositions = new Float32Array(PARTICLE_COUNT * 3);
        // Store initial positions for dynamic mouse influence
        const initialPositions = new Float32Array(PARTICLE_COUNT * 3);
        
        for (let i = 0; i < PARTICLE_COUNT; i++) {
            // Spread particles in a sphere-like region
            const radius = 12 + Math.random() * 6;
            const theta = Math.random() * Math.PI * 2;
            const phi = Math.acos(2 * Math.random() - 1);
            const x = Math.sin(phi) * Math.cos(theta) * radius;
            const y = Math.sin(phi) * Math.sin(theta) * radius * 0.8;
            const z = Math.cos(phi) * radius;
            particlePositions[i*3] = x;
            particlePositions[i*3+1] = y;
            particlePositions[i*3+2] = z;
            
            initialPositions[i*3] = x;
            initialPositions[i*3+1] = y;
            initialPositions[i*3+2] = z;
        }
        particlesGeometry.setAttribute('position', new THREE.BufferAttribute(particlePositions, 3));
        
        // Colorful particles based on position (purple/cyan mix)
        const particleColors = new Float32Array(PARTICLE_COUNT * 3);
        for (let i = 0; i < PARTICLE_COUNT; i++) {
            const colorChoice = Math.random();
            if (colorChoice > 0.6) {
                particleColors[i*3] = 0.7;   // R
                particleColors[i*3+1] = 0.3; // G
                particleColors[i*3+2] = 0.9; // B purple-ish
            } else if (colorChoice > 0.3) {
                particleColors[i*3] = 0.1;
                particleColors[i*3+1] = 0.8;
                particleColors[i*3+2] = 0.9; // cyan
            } else {
                particleColors[i*3] = 0.9;
                particleColors[i*3+1] = 0.4;
                particleColors[i*3+2] = 0.7; // pink
            }
        }
        particlesGeometry.setAttribute('color', new THREE.BufferAttribute(particleColors, 3));
        
        const particlesMaterial = new THREE.PointsMaterial({
            size: 0.08,
            vertexColors: true,
            transparent: true,
            opacity: 0.7,
            blending: THREE.AdditiveBlending
        });
        const particleSystem = new THREE.Points(particlesGeometry, particlesMaterial);
        scene.add(particleSystem);
        
        // Also add some extra floating small stars (tiny dots)
        const starCount = 800;
        const starGeo = new THREE.BufferGeometry();
        const starPos = [];
        for (let i = 0; i < starCount; i++) {
            starPos.push((Math.random() - 0.5) * 200);
            starPos.push((Math.random() - 0.5) * 100);
            starPos.push((Math.random() - 0.5) * 80 - 40);
        }
        starGeo.setAttribute('position', new THREE.BufferAttribute(new Float32Array(starPos), 3));
        const starMat = new THREE.PointsMaterial({ color: 0x88aaff, size: 0.05, transparent: true, blending: THREE.AdditiveBlending });
        const starField = new THREE.Points(starGeo, starMat);
        scene.add(starField);
        
        // ----- 5. Mouse Tracking for Light & Particle attraction -----
        const mouse = new THREE.Vector2(0, 0);
        let mouseTargetX = 0, mouseTargetY = 0;
        
        window.addEventListener('mousemove', (event) => {
            // Normalize coordinates for light movement
            mouseTargetX = (event.clientX / window.innerWidth) * 2 - 1;
            mouseTargetY = (event.clientY / window.innerHeight) * 2 - 1;
            
            // Mouse light position in world space: follow cursor on X/Y, keep Z moderate
            mouseLight.position.x = mouseTargetX * 5;
            mouseLight.position.y = -mouseTargetY * 3 + 1;
            mouseLight.position.z = 3;
            
            // also shift purple/cyan lights based on mouse for dynamic color change
            purpleLight.intensity = 0.9 + Math.abs(mouseTargetX) * 0.6;
            cyanLight.intensity = 0.7 + Math.abs(mouseTargetY) * 0.7;
        });
        
        // ---- 6. Scroll-based animation: camera zoom and rotation speed increase ----
        let scrollProgress = 0;
        window.addEventListener('scroll', () => {
            const maxScroll = document.body.scrollHeight - window.innerHeight;
            if (maxScroll > 0) {
                scrollProgress = window.scrollY / maxScroll;
            } else {
                scrollProgress = 0;
            }
        });
        
        // ---- 7. Mouse-follow particles: subtle movement relative to mouse ----
        // We'll update particle positions in animate loop based on mouse influence
        
        // Store current positions attribute for dynamic update
        const positionAttribute = particlesGeometry.attributes.position;
        const positionsArray = positionAttribute.array;
        
        // ---- 8. Additional Glow Effect: add lens flare-like bloom via simple sphere around? but we'll use emissive pulsation ----
        let time = 0;
        
        // ---- Animation Loop ----
        function animate() {
            requestAnimationFrame(animate);
            time += 0.012;
            
            // 1. Rotate central torus knot and its glow mesh
            const baseRotSpeed = 0.008;
            // scroll makes rotation faster (up to 2.5x faster)
            const scrollFactor = 1 + scrollProgress * 1.8;
            torusKnot.rotation.x += baseRotSpeed * scrollFactor;
            torusKnot.rotation.y += 0.012 * scrollFactor;
            torusKnot.rotation.z += 0.005 * scrollFactor;
            
            glowMesh.rotation.copy(torusKnot.rotation);
            
            // 2. Scroll-based camera zoom out (camera moves back slightly and up)
            const targetZ = 8.5 - scrollProgress * 2.2;  // zoom out as scroll down
            const targetY = 1.2 + scrollProgress * 1.2;
            camera.position.z += (targetZ - camera.position.z) * 0.05;
            camera.position.y += (targetY - camera.position.y) * 0.05;
            camera.lookAt(0, 0.5, 0);
            
            // 3. Dynamic material emissive pulsation and intensity based on mouse movement + scroll
            const mouseMag = Math.sqrt(mouseTargetX*mouseTargetX + mouseTargetY*mouseTargetY);
            const glowIntensity = 0.55 + mouseMag * 0.5 + scrollProgress * 0.3;
            material.emissiveIntensity = glowIntensity;
            // Also change knot color slightly based on scroll
            const hueShift = (scrollProgress * 0.6);
            material.color.setHSL(0.75 + hueShift * 0.1, 0.9, 0.65);
            
            // 4. Particles mouse follow effect: particles slightly drift toward mouse direction
            // We'll update positions relative to initial with sine wave + mouse offset
            const influence = 0.08;
            for (let i = 0; i < PARTICLE_COUNT; i++) {
                const ix = i * 3;
                const origX = initialPositions[ix];
                const origY = initialPositions[ix+1];
                const origZ = initialPositions[ix+2];
                
                // dynamic offset based on mouse and gentle wave
                const offsetX = mouseTargetX * 0.6 * Math.sin(time * 0.5 + origZ) * influence;
              


