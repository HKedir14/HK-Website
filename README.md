# HK-Website
Web Developer &amp; Cloud Practitioner Hi, I'm Husein Kedir Kelil Turning complex problems into digital solutions. Based in Jemo 01, Addis Ababa, I blend technical engineering precision with modern web &amp; AI technologies.
https://gemini.google.com/share/1941b97a8875
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Husein Kedir Kelil - Web Developer & Cloud Enthusiast</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#2563eb',
                        secondary: '#1e40af',
                        dark: '#0f172a',
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons for modern SVG icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body { font-family: 'Inter', sans-serif; }
        .gradient-text {
            background: linear-gradient(to right, #3b82f6, #8b5cf6);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased">

    <!-- Navigation -->
    <nav class="fixed w-full z-50 bg-white/90 backdrop-blur-sm border-b border-slate-200 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex-shrink-0 flex items-center">
                    <span class="text-2xl font-bold text-slate-900 tracking-tight">HK<span class="text-primary">.</span></span>
                </div>
                
                <!-- Desktop Menu -->
                <div class="hidden md:flex space-x-8 items-center">
                    <a href="#home" class="text-slate-600 hover:text-primary font-medium transition-colors">Home</a>
                    <a href="#about" class="text-slate-600 hover:text-primary font-medium transition-colors">About</a>
                    <a href="#skills" class="text-slate-600 hover:text-primary font-medium transition-colors">Skills</a>
                    <a href="#certifications" class="text-slate-600 hover:text-primary font-medium transition-colors">Certifications</a>
                    <a href="#contact" class="px-5 py-2.5 bg-primary text-white font-medium rounded-full hover:bg-secondary transition-colors shadow-lg shadow-blue-500/30">Hire Me</a>
                </div>

                <!-- Mobile menu button -->
                <div class="md:hidden flex items-center">
                    <button id="mobile-menu-btn" class="text-slate-600 hover:text-slate-900 focus:outline-none p-2">
                        <i data-lucide="menu" class="h-6 w-6"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Menu Panel -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-slate-100 absolute w-full shadow-lg">
            <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
                <a href="#home" class="block px-3 py-2 text-base font-medium text-slate-700 hover:text-primary hover:bg-slate-50 rounded-md">Home</a>
                <a href="#about" class="block px-3 py-2 text-base font-medium text-slate-700 hover:text-primary hover:bg-slate-50 rounded-md">About</a>
                <a href="#skills" class="block px-3 py-2 text-base font-medium text-slate-700 hover:text-primary hover:bg-slate-50 rounded-md">Skills</a>
                <a href="#certifications" class="block px-3 py-2 text-base font-medium text-slate-700 hover:text-primary hover:bg-slate-50 rounded-md">Certifications</a>
                <a href="#contact" class="block px-3 py-2 text-base font-medium text-primary font-bold hover:bg-slate-50 rounded-md">Contact</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="pt-32 pb-20 md:pt-40 md:pb-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <div class="inline-block mb-4 px-3 py-1 bg-blue-50 text-blue-600 rounded-full text-sm font-medium">
                Web Developer & Cloud Practitioner
            </div>
            <h1 class="text-4xl md:text-6xl font-bold tracking-tight text-slate-900 mb-6">
                Hi, I'm <span class="gradient-text">Husein Kedir Kelil</span>
            </h1>
            <p class="mt-4 text-xl md:text-2xl text-slate-600 max-w-3xl mx-auto mb-8">
                Turning complex problems into digital solutions. Based in <span class="font-semibold text-slate-800">Jemo 01, Addis Ababa</span>, I blend technical engineering precision with modern web & AI technologies.
            </p>
            <div class="flex flex-col sm:flex-row justify-center gap-4">
                <a href="#contact" class="px-8 py-3.5 bg-slate-900 text-white font-semibold rounded-lg hover:bg-slate-800 transition-all shadow-xl hover:shadow-2xl transform hover:-translate-y-1 flex items-center justify-center gap-2">
                    <i data-lucide="mail" class="w-4 h-4"></i> Get in Touch
                </a>
                <a href="https://www.linkedin.com/in/husein-kedir-bb5189238" target="_blank" class="px-8 py-3.5 bg-white text-slate-900 border border-slate-200 font-semibold rounded-lg hover:bg-slate-50 transition-all flex items-center justify-center gap-2">
                    <i data-lucide="linkedin" class="w-4 h-4"></i> LinkedIn Profile
                </a>
            </div>
            <div class="mt-8 flex justify-center gap-6 text-slate-400">
                 <a href="https://g.dev/huseinkedir" target="_blank" class="hover:text-[#4285F4] transition-colors" title="Google Developer Profile">
                    <svg class="w-6 h-6" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.37 0 0 5.37 0 12s5.37 12 12 12 12-5.37 12-12S18.63 0 12 0zm0 4.91c1.36 0 2.62.46 3.63 1.32l-1.45 1.45c-.46-.44-1.15-.91-2.18-.91-1.86 0-3.37 1.54-3.37 3.4s1.51 3.4 3.37 3.4c1.7 0 2.82-1.07 3.15-2.46H12v-1.91h5.25c.08.44.12.85.12 1.37 0 3.32-2.23 5.7-5.37 5.7-3.1 0-5.63-2.53-5.63-5.63S9 4.91 12 4.91z"/></svg>
                 </a>
                 <a href="https://linktr.ee/Instructor%20Husein%20Kediir" target="_blank" class="hover:text-[#43E660] transition-colors" title="Linktree">
                    <svg class="w-6 h-6" viewBox="0 0 24 24" fill="currentColor"><path d="M13.511 5.858l-1.753.554L14.353 0h-4.69l2.584 6.412-1.746-.554-3.465 6.947h3.014L6.029 24h4.224l1.758-8.342 1.746 8.342h4.236l-4.021-11.193h3.014L13.511 5.858z"/></svg>
                 </a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-2 gap-12 items-start">
                <div class="relative">
                    <div class="absolute -inset-4 bg-gradient-to-r from-blue-100 to-purple-100 rounded-xl transform -rotate-2"></div>
                    <div class="relative bg-slate-50 p-8 rounded-xl border border-slate-100 shadow-sm">
                        <div class="flex flex-col space-y-4">
                            <h3 class="text-xl font-bold text-slate-900">Professional Journey</h3>
                            
                            <div class="relative pl-6 border-l-2 border-slate-200 pb-4">
                                <div class="absolute -left-[9px] top-0 w-4 h-4 rounded-full bg-blue-500 border-4 border-white"></div>
                                <p class="text-sm text-slate-500 mb-1">2020 - Present</p>
                                <h4 class="font-semibold text-slate-800">Trainer & Educational Consultant</h4>
                                <p class="text-sm text-slate-600">Nefas Silk Polytechnic College</p>
                            </div>

                            <div class="relative pl-6 border-l-2 border-slate-200 pb-4">
                                <div class="absolute -left-[9px] top-0 w-4 h-4 rounded-full bg-slate-300 border-4 border-white"></div>
                                <p class="text-sm text-slate-500 mb-1">2022 - Present</p>
                                <h4 class="font-semibold text-slate-800">Fact-Checking Evaluator / Auditor</h4>
                                <p class="text-sm text-slate-600">Appen (AI Data Reliability)</p>
                            </div>

                            <div class="relative pl-6 border-l-2 border-slate-200">
                                <div class="absolute -left-[9px] top-0 w-4 h-4 rounded-full bg-slate-300 border-4 border-white"></div>
                                <p class="text-sm text-slate-500 mb-1">Education</p>
                                <h4 class="font-semibold text-slate-800">B.Sc. Textile Engineering</h4>
                                <p class="text-sm text-slate-600">Bahir Dar University (EiTEX)</p>
                            </div>
                        </div>
                    </div>
                </div>
                <div>
                    <h2 class="text-3xl font-bold text-slate-900 mb-6">About Me</h2>
                    <p class="text-slate-600 text-lg leading-relaxed mb-6">
                        I am a multi-disciplinary professional with a strong foundation in engineering and a passion for technology. Transitioning from a background in **Textile Engineering**, I have cultivated deep expertise in **Web Development**, **Cloud Computing**, and **Data Analysis**.
                    </p>
                    <p class="text-slate-600 text-lg leading-relaxed mb-8">
                        Currently serving as an educator and consultant in Addis Ababa, I specialize in bridging the gap between traditional industry knowledge and modern digital solutions. Whether it's building responsive websites or analyzing complex data sets for AI models, I bring a problem-solving mindset to every project.
                    </p>
                    
                    <div class="grid grid-cols-2 gap-4">
                        <div class="p-4 bg-slate-50 rounded-lg border border-slate-100">
                            <h3 class="font-bold text-slate-900 text-xl mb-1">6+</h3>
                            <p class="text-slate-500 text-sm">Years in Education/Training</p>
                        </div>
                        <div class="p-4 bg-slate-50 rounded-lg border border-slate-100">
                            <h3 class="font-bold text-slate-900 text-xl mb-1">Global</h3>
                            <p class="text-slate-500 text-sm">Work Experience (Appen)</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-slate-900">Technical Proficiency</h2>
                <p class="mt-4 text-slate-600">A diverse skillset spanning Development, Cloud, and Data</p>
            </div>

            <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
                <!-- Skill 1 -->
                <div class="bg-white p-6 rounded-xl shadow-sm hover:shadow-md transition-shadow text-center group">
                    <div class="w-12 h-12 bg-orange-100 text-orange-600 rounded-full flex items-center justify-center mx-auto mb-4 group-hover:scale-110 transition-transform">
                        <i data-lucide="cloud" class="w-6 h-6"></i>
                    </div>
                    <h3 class="font-semibold text-slate-900">AWS & Google Cloud</h3>
                    <p class="text-xs text-slate-500 mt-1">Certified Practitioner</p>
                </div>
                <!-- Skill 2 -->
                <div class="bg-white p-6 rounded-xl shadow-sm hover:shadow-md transition-shadow text-center group">
                    <div class="w-12 h-12 bg-yellow-100 text-yellow-600 rounded-full flex items-center justify-center mx-auto mb-4 group-hover:scale-110 transition-transform">
                        <i data-lucide="code" class="w-6 h-6"></i>
                    </div>
                    <h3 class="font-semibold text-slate-900">JavaScript & Python</h3>
                    <p class="text-xs text-slate-500 mt-1">Web & Scripting</p>
                </div>
                <!-- Skill 3 -->
                <div class="bg-white p-6 rounded-xl shadow-sm hover:shadow-md transition-shadow text-center group">
                    <div class="w-12 h-12 bg-blue-100 text-blue-600 rounded-full flex items-center justify-center mx-auto mb-4 group-hover:scale-110 transition-transform">
                        <i data-lucide="brain-circuit" class="w-6 h-6"></i>
                    </div>
                    <h3 class="font-semibold text-slate-900">Generative AI</h3>
                    <p class="text-xs text-slate-500 mt-1">Prompt Engineering</p>
                </div>
                <!-- Skill 4 -->
                <div class="bg-white p-6 rounded-xl shadow-sm hover:shadow-md transition-shadow text-center group">
                    <div class="w-12 h-12 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-4 group-hover:scale-110 transition-transform">
                        <i data-lucide="bar-chart-3" class="w-6 h-6"></i>
                    </div>
                    <h3 class="font-semibold text-slate-900">Data Analysis</h3>
                    <p class="text-xs text-slate-500 mt-1">Excel & Analytics</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Certifications (New Section based on CV) -->
    <section id="certifications" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold text-slate-900">Certifications</h2>
                <p class="mt-4 text-slate-600">Verified credentials and continuous learning</p>
            </div>
            
            <div class="grid md:grid-cols-3 gap-8">
                <div class="border border-slate-200 p-6 rounded-xl hover:border-primary/50 transition-colors">
                    <div class="flex items-center gap-3 mb-4">
                        <div class="p-2 bg-slate-100 rounded-lg"><i data-lucide="award" class="w-6 h-6 text-primary"></i></div>
                        <h3 class="font-bold text-slate-900">Cloud Computing</h3>
                    </div>
                    <ul class="space-y-2 text-sm text-slate-600">
                        <li>• AWS Certified Cloud Practitioner</li>
                        <li>• Google Cloud Digital Leader</li>
                        <li>• Microsoft Certified Professional Developer</li>
                    </ul>
                </div>

                <div class="border border-slate-200 p-6 rounded-xl hover:border-primary/50 transition-colors">
                    <div class="flex items-center gap-3 mb-4">
                        <div class="p-2 bg-slate-100 rounded-lg"><i data-lucide="code-2" class="w-6 h-6 text-primary"></i></div>
                        <h3 class="font-bold text-slate-900">Development & AI</h3>
                    </div>
                    <ul class="space-y-2 text-sm text-slate-600">
                        <li>• Ethio Coders (Android, AI, Data)</li>
                        <li>• Intro to Generative AI (Google Cloud)</li>
                        <li>• UI/UX Design (Le Wagon)</li>
                    </ul>
                </div>

                <div class="border border-slate-200 p-6 rounded-xl hover:border-primary/50 transition-colors">
                    <div class="flex items-center gap-3 mb-4">
                        <div class="p-2 bg-slate-100 rounded-lg"><i data-lucide="line-chart" class="w-6 h-6 text-primary"></i></div>
                        <h3 class="font-bold text-slate-900">Business & Data</h3>
                    </div>
                    <ul class="space-y-2 text-sm text-slate-600">
                        <li>• Business Analytics with Excel</li>
                        <li>• Digital Marketing (eMarketing Institute)</li>
                        <li>• HR Analytics</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-20 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-2 gap-12">
                <div>
                    <h2 class="text-3xl font-bold mb-6">Let's work together</h2>
                    <p class="text-slate-300 mb-8 text-lg">
                        I'm currently available for freelance work, educational consulting, and cloud development projects.
                    </p>
                    
                    <div class="space-y-6">
                        <div class="flex items-center gap-4">
                            <div class="w-12 h-12 bg-slate-800 rounded-lg flex items-center justify-center">
                                <i data-lucide="phone" class="w-6 h-6 text-primary"></i>
                            </div>
                            <div>
                                <p class="text-sm text-slate-400">Call Me</p>
                                <a href="tel:+251914511558" class="text-lg font-semibold hover:text-primary transition-colors">+251 914 511 558</a>
                            </div>
                        </div>

                        <div class="flex items-center gap-4">
                            <div class="w-12 h-12 bg-slate-800 rounded-lg flex items-center justify-center">
                                <i data-lucide="map-pin" class="w-6 h-6 text-primary"></i>
                            </div>
                            <div>
                                <p class="text-sm text-slate-400">Location</p>
                                <p class="text-lg font-semibold">Jemo 01, Addis Ababa, Ethiopia</p>
                            </div>
                        </div>

                        <div class="flex items-center gap-4">
                            <div class="w-12 h-12 bg-slate-800 rounded-lg flex items-center justify-center">
                                <i data-lucide="mail" class="w-6 h-6 text-primary"></i>
                            </div>
                            <div>
                                <p class="text-sm text-slate-400">Email</p>
                                <a href="mailto:huseinked2022@gmail.com" class="text-lg font-semibold hover:text-primary transition-colors">huseinked2022@gmail.com</a>
                            </div>
                        </div>

                        <div class="pt-6 border-t border-slate-800">
                            <p class="text-sm text-slate-400 mb-3">Connect Online</p>
                            <div class="flex gap-4">
                                <a href="https://www.linkedin.com/in/husein-kedir-bb5189238" target="_blank" class="p-2 bg-slate-800 rounded-full hover:bg-blue-600 transition-colors">
                                    <i data-lucide="linkedin" class="w-5 h-5"></i>
                                </a>
                                <a href="https://g.dev/huseinkedir" target="_blank" class="p-2 bg-slate-800 rounded-full hover:bg-red-500 transition-colors" title="Google Dev Profile">
                                    <i data-lucide="code-2" class="w-5 h-5"></i>
                                </a>
                                <a href="https://linktr.ee/Instructor%20Husein%20Kediir" target="_blank" class="p-2 bg-slate-800 rounded-full hover:bg-green-500 transition-colors" title="LinkTree">
                                    <i data-lucide="link" class="w-5 h-5"></i>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Contact Form -->
                <form class="bg-slate-800 p-8 rounded-2xl shadow-xl space-y-4" onsubmit="event.preventDefault(); alert('Thank you for your message, Husein will contact you soon!');">
                    <div>
                        <label class="block text-sm font-medium text-slate-300 mb-1">Name</label>
                        <input type="text" class="w-full px-4 py-2 bg-slate-700 border border-slate-600 rounded-lg text-white focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary" placeholder="Your Name">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-slate-300 mb-1">Email</label>
                        <input type="email" class="w-full px-4 py-2 bg-slate-700 border border-slate-600 rounded-lg text-white focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary" placeholder="your@email.com">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-slate-300 mb-1">Message</label>
                        <textarea rows="4" class="w-full px-4 py-2 bg-slate-700 border border-slate-600 rounded-lg text-white focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary" placeholder="How can I help you?"></textarea>
                    </div>
                    <button type="submit" class="w-full py-3 bg-primary hover:bg-blue-600 text-white font-bold rounded-lg transition-colors flex items-center justify-center gap-2">
                        <i data-lucide="send" class="w-4 h-4"></i> Send Message
                    </button>
                </form>
            </div>
        </div>
    </section>

    <footer class="bg-slate-950 py-8 text-center text-slate-500 text-sm">
        <p>&copy; 2024 Husein Kedir Kelil. All rights reserved.</p>
    </footer>

    <script>
        // Initialize Lucide Icons
        lucide.createIcons();

        // Mobile Menu Toggle
        const btn = document.getElementById('mobile-menu-btn');
        const menu = document.getElementById('mobile-menu');

        btn.addEventListener('click', () => {
            menu.classList.toggle('hidden');
        });

        // Close mobile menu on link click
        document.querySelectorAll('#mobile-menu a').forEach(link => {
            link.addEventListener('click', () => {
                menu.classList.add('hidden');
            });
        });
    </script>
</body>
</html>
