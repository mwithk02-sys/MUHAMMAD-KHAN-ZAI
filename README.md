code
Html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Saara Bushrikhel | Premium Photostate & Stamp Makers</title>
    
    <!-- External Resources -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;800&display=swap');
        
        body { 
            font-family: 'Plus Jakarta Sans', sans-serif; 
            background-color: #020617; 
            color: #e2e8f0; 
            overflow-x: hidden; 
        }

        /* Modern UI Elements */
        .glass-card { 
            background: rgba(30, 41, 59, 0.4); 
            backdrop-filter: blur(12px); 
            border: 1px solid rgba(255, 255, 255, 0.1); 
            transition: all 0.3s ease;
        }
        .glass-card:hover { border: 1px solid #3b82f6; transform: translateY(-5px); }

        .gradient-bg { background: linear-gradient(135deg, #3b82f6 0%, #9333ea 100%); }
        .gradient-text { background: linear-gradient(135deg, #3b82f6, #9333ea); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }

        /* Navigation Styles */
        .nav-sticky { transition: all 0.4s ease; }
        .nav-scrolled { 
            background: rgba(2, 6, 23, 0.9); 
            backdrop-filter: blur(10px); 
            padding: 0.8rem 0 !important; 
            border-bottom: 1px solid rgba(59, 130, 246, 0.3); 
        }
        .nav-link.active { color: #3b82f6; font-weight: 800; }

        /* Images */
        .img-container { overflow: hidden; border-radius: 1.5rem; border: 1px solid rgba(255,255,255,0.1); }
        .img-container img { transition: transform 0.6s ease; width: 100%; height: 100%; object-fit: cover; }
        .img-container:hover img { transform: scale(1.1); }

        /* Helper Tip */
        #key-tip {
            position: fixed; bottom: 20px; left: 20px;
            background: rgba(15, 23, 42, 0.9); padding: 10px 15px;
            border-radius: 12px; font-size: 11px; border: 1px solid #3b82f6;
            color: #60a5fa; z-index: 1000;
        }
    </style>
</head>
<body class="pt-20">

    <!-- Keyboard Shortcuts Helper -->
    <div id="key-tip" class="hidden md:block shadow-2xl">
        <i class="fas fa-keyboard mr-2 text-blue-500"></i> Use <b>H, S, P, C</b> keys to navigate
    </div>

    <!-- STICKY NAVIGATION -->
    <nav id="navbar" class="fixed top-0 left-0 w-full z-[100] py-6 px-6 nav-sticky">
        <div class="max-w-7xl mx-auto flex justify-between items-center">
            <div class="text-2xl font-extrabold tracking-tighter italic">
                SAARA<span class="text-blue-500">BUSHRIKHEL</span>
            </div>
            
            <div class="hidden md:flex space-x-8 font-medium text-sm uppercase tracking-widest">
                <a href="#home" class="nav-link hover:text-blue-400 transition">Home</a>
                <a href="#services" class="nav-link hover:text-blue-400 transition">Services</a>
                <a href="#pricing" class="nav-link hover:text-blue-400 transition">Pricing</a>
                <a href="#portfolio" class="nav-link hover:text-blue-400 transition">Work</a>
                <a href="#contact" class="nav-link hover:text-blue-400 transition">Contact</a>
            </div>

            <a href="https://wa.me/YOUR_NUMBER" class="gradient-bg text-white px-6 py-2 rounded-full font-bold text-sm shadow-lg shadow-blue-500/20">ORDER NOW</a>
        </div>
    </nav>

    <!-- HERO SECTION -->
    <section id="home" class="min-h-[90vh] flex items-center justify-center px-6 text-center">
        <div data-aos="zoom-out" data-aos-duration="1200">
            <h2 class="text-blue-500 font-bold tracking-[0.4em] uppercase mb-4 text-xs">Official Document Center</h2>
            <h1 class="text-5xl md:text-8xl font-extrabold mb-6 tracking-tighter">
                Premium <br><span id="typewriter" class="gradient-text"></span><span class="text-blue-500 animate-pulse">|</span>
            </h1>
            <p class="text-gray-400 text-lg md:text-xl mb-10 max-w-2xl mx-auto leading-relaxed">
                Your trusted partner for precision stamp making and high-quality photostate services. Experience professional excellence.
            </p>
            <div class="flex gap-4 justify-center">
                <a href="#services" class="gradient-bg px-10 py-4 rounded-xl font-bold hover:scale-105 transition shadow-xl shadow-blue-500/30">Our Services</a>
            </div>
        </div>
    </section>

    <!-- SERVICES SECTION -->
    <section id="services" class="py-32 px-6 bg-slate-950/50">
        <div class="max-w-7xl mx-auto">
            <h3 class="text-3xl font-bold mb-16 text-center italic">Professional Expertise <span class="text-blue-500">[S]</span></h3>
            <div class="grid md:grid-cols-3 gap-8">
                <div class="glass-card p-6 rounded-[2rem]" data-aos="fade-up">
                    <div class="img-container h-48 mb-6">
                        <img src="https://images.unsplash.com/photo-1590502160462-0997103dfa10?q=80&w=600" alt="Stamp Making">
                    </div>
                    <h4 class="text-xl font-bold mb-2 px-2">Stamp Making</h4>
                    <p class="text-gray-500 text-sm px-2">Self-inking, pocket & rubber stamps with laser precision.</p>
                </div>
                <div class="glass-card p-6 rounded-[2rem]" data-aos="fade-up" data-aos-delay="100">
                    <div class="img-container h-48 mb-6">
                        <img src="https://images.unsplash.com/photo-1603796846097-bee99e4a601f?q=80&w=600" alt="Photostat">
                    </div>
                    <h4 class="text-xl font-bold mb-2 px-2">Digital Photostat</h4>
                    <p class="text-gray-500 text-sm px-2">Bulk high-speed copying and legal size documentation.</p>
                </div>
                <div class="glass-card p-6 rounded-[2rem]" data-aos="fade-up" data-aos-delay="200">
                    <div class="img-container h-48 mb-6">
                        <img src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=600" alt="Binding">
                    </div>
                    <h4 class="text-xl font-bold mb-2 px-2">Thesis Binding</h4>
                    <p class="text-gray-500 text-sm px-2">Hardcover, spiral, and professional document binding.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- PRICE LIST SECTION -->
    <section id="pricing" class="py-32 px-6">
        <div class="max-w-4xl mx-auto glass-card rounded-[3rem] p-10 md:p-16" data-aos="fade-up">
            <h3 class="text-4xl font-bold mb-10 text-center">Price List <span class="text-blue-500 text-xl font-normal ml-2">[P]</span></h3>
            <div class="space-y-6">
                <div class="flex justify-between border-b border-slate-800 pb-3 hover:bg-slate-800/30 px-4 rounded-lg transition">
                    <span class="font-medium">Photostat (A4)</span>
                    <span class="text-blue-400 font-bold">Rs. 5</span>
                </div>
                <div class="flex justify-between border-b border-slate-800 pb-3 hover:bg-slate-800/30 px-4 rounded-lg transition">
                    <span class="font-medium">Standard Rubber Stamp</span>
                    <span class="text-blue-400 font-bold">Rs. 150</span>
                </div>
                <div class="flex justify-between border-b border-slate-800 pb-3 hover:bg-slate-800/30 px-4 rounded-lg transition">
                    <span class="font-medium">Self-Inking Stamp</span>
                    <span class="text-blue-400 font-bold">Rs. 450</span>
                </div>
                <div class="flex justify-between border-b border-slate-800 pb-3 hover:bg-slate-800/30 px-4 rounded-lg transition">
                    <span class="font-medium">Color Print (Digital)</span>
                    <span class="text-blue-400 font-bold">Rs. 20</span>
                </div>
                <div class="flex justify-between border-b border-slate-800 pb-3 hover:bg-slate-800/30 px-4 rounded-lg transition">
                    <span class="font-medium">ID Card Lamination</span>
                    <span class="text-blue-400 font-bold">Rs. 50</span>
                </div>
            </div>
        </div>
    </section>

    <!-- PORTFOLIO GALLERY -->
    <section id="portfolio" class="py-32 px-6 bg-slate-950/50">
        <div class="max-w-7xl mx-auto">
            <h3 class="text-3xl font-bold mb-16 text-center">Our Portfolio</h3>
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                <div class="img-container h-64" data-aos="zoom-in"><img src="https://images.unsplash.com/photo-1544216717-3bbf52512659?q=80&w=400" alt="Work 1"></div>
                <div class="img-container h-64" data-aos="zoom-in" data-aos-delay="100"><img src="https://images.unsplash.com/photo-1626778103126-bf7bed01211b?q=80&w=400" alt="Work 2"></div>
                <div class="img-container h-64" data-aos="zoom-in" data-aos-delay="200"><img src="https://images.unsplash.com/photo-1517842645767-c639042777db?q=80&w=400" alt="Work 3"></div>
                <div class="img-container h-64" data-aos="zoom-in" data-aos-delay="300"><img src="https://images.unsplash.com/photo-1586075010633-24426541f2f4?q=80&w=400" alt="Work 4"></div>
            </div>
        </div>
    </section>

    <!-- CONTACT FORM -->
    <section id="contact" class="py-32 px-6">
        <div class="max-w-xl mx-auto glass-card rounded-[3rem] p-10 md:p-16 text-center" data-aos="zoom-in">
            <h3 class="text-3xl font-bold mb-4 italic">Send Your Order <span class="text-blue-500 font-normal">[C]</span></h3>
            <p class="text-gray-500 mb-8">We will process your documents instantly.</p>
            <form id="shopForm" class="space-y-4">
                <input type="text" id="name" placeholder="Full Name" required class="w-full bg-slate-900 border border-slate-700 rounded-xl p-4 outline-none focus:border-blue-500">
                <input type="tel" id="phone" placeholder="Phone Number" required class="w-full bg-slate-900 border border-slate-700 rounded-xl p-4 outline-none focus:border-blue-500">
                <textarea rows="4" placeholder="Order details..." class="w-full bg-slate-900 border border-slate-700 rounded-xl p-4 outline-none focus:border-blue-500"></textarea>
                <button type="submit" id="submitBtn" class="w-full gradient-bg py-5 rounded-xl font-bold text-white shadow-xl shadow-blue-500/40 transition active:scale-95">SEND MESSAGE</button>
            </form>
            <div id="successMsg" class="hidden mt-6 text-emerald-400 font-bold animate-bounce text-lg">✅ ORDER SENT SUCCESSFULLY!</div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer class="py-12 text-center text-gray-600 text-xs tracking-widest uppercase border-t border-slate-900">
        &copy; 2024 SAARA BUSHRIKHEL PHOTOSTATE & STAMP MAKERS
    </footer>

    <!-- SCRIPTS -->
    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    <script>
        // 1. Init Animations
        AOS.init({ duration: 1000, once: true });

        // 2. Typewriter Effect
        const words = ["Stamp Makers", "Photostat Pros", "Binding Experts"];
        let count = 0, index = 0, currentText = "", letter = "";
        (function type() {
            if (count === words.length) count = 0;
            currentText = words[count];
            letter = currentText.slice(0, ++index);
            document.querySelector("#typewriter").textContent = letter;
            if (letter.length === currentText.length) { count++; index = 0; setTimeout(type, 2000); }
            else setTimeout(type, 100);
        }());

        // 3. Sticky Nav & Scroll Spy
        window.onscroll = () => {
            const navbar = document.querySelector("#navbar");
            if (window.scrollY > 50) navbar.classList.add("nav-scrolled");
            else navbar.classList.remove("nav-scrolled");

            document.querySelectorAll("section").forEach(sec => {
                let top = window.scrollY, offset = sec.offsetTop - 150, height = sec.offsetHeight, id = sec.getAttribute('id');
                if (top >= offset && top < offset + height) {
                    document.querySelectorAll(".nav-link").forEach(link => {
                        link.classList.remove('active');
                        if(link.getAttribute('href') === '#' + id) link.classList.add('active');
                    });
                }
            });
        };

        // 4. Keyboard Shortcuts & Smooth Scroll
        window.addEventListener('keydown', (e) => {
            const key = e.key.toLowerCase();
            const scrollTo = (id) => document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
            
            if (key === 'h') scrollTo('home');
            if (key === 's') scrollTo('services');
            if (key === 'p') scrollTo('pricing');
            if (key === 'c') scrollTo('contact');

            if (key === ' ' || key === 'arrowdown') { e.preventDefault(); scrollBySection(1); }
            if (key === 'arrowup') { e.preventDefault(); scrollBySection(-1); }
        });

        function scrollBySection(direction) {
            const sections = Array.from(document.querySelectorAll("section"));
            let curIdx = sections.findIndex(sec => sec.getBoundingClientRect().top >= -100 && sec.getBoundingClientRect().top <= 100);
            let next = curIdx + direction;
            if (next >= 0 && next < sections.length) sections[next].scrollIntoView({ behavior: 'smooth' });
        }

        // 5. Form Submission Simulation
        document.querySelector("#shopForm").onsubmit = (e) => {
            e.preventDefault();
            const btn = document.querySelector("#submitBtn");
            btn.innerHTML = "SENDING...";
            btn.disabled = true;
            setTimeout(() => {
                document.querySelector("#shopForm").classList.add("hidden");
                document.querySelector("#successMsg").classList.remove("hidden");
            }, 1500);
        };
    </script>
</body>
</html>
