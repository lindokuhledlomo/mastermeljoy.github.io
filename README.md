# mastermeljoy.github.io
This a website for viewing of master meljoy
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MelJoy Events | Function Master - Premier Event Management</title>
    <meta name="description" content="MelJoy Events T/A Function Master offers professional event equipment hire, tents, catering, and management services in Pelandaba.">
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
	<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.css" />
<script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    
<style>
    .service-card {
        transition: all 0.3s ease;
        box-shadow: 0 4px 20px -2px rgba(0, 0, 0, 0.05);
    }
    .service-card:hover {
        transform: translateY(-5px);
        box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1);
    }
</style>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brandRed: '#D21F3C',
                        brandBlue: '#002366',
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                }
            }
        }

// Gallery Lightbox Logic
function openLightbox(imageSrc) {
    const lightbox = document.getElementById('lightbox');
    const img = document.getElementById('lightbox-img');
    img.src = imageSrc;
    lightbox.classList.remove('hidden');
    document.body.style.overflow = 'hidden'; // Stop scrolling when open
}

function closeLightbox() {
    const lightbox = document.getElementById('lightbox');
    lightbox.classList.add('hidden');
    document.body.style.overflow = 'auto'; // Resume scrolling
}

// Close lightbox on 'Esc' key
window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeLightbox();
});
// Initialize Swiper
const swiper = new Swiper(".gallerySwiper", {
    slidesPerView: 1,
    spaceBetween: 20,
    loop: true,
    autoplay: {
        delay: 3000,
        disableOnInteraction: false,
    },
    pagination: {
        el: ".swiper-pagination",
        clickable: true,
    },
    navigation: {
        nextEl: ".swiper-button-next-custom",
        prevEl: ".swiper-button-prev-custom",
    },
    breakpoints: {
        640: {
            slidesPerView: 2,
        },
        1024: {
            slidesPerView: 3,
        },
    },
});

// Update Lucide icons for the new slider buttons
lucide.createIcons();

    </script>
</head>
<body class="bg-white text-gray-900">

    <nav class="fixed w-full z-50 bg-white/95 backdrop-blur-md shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-20 items-center">
                <div class="flex-shrink-0 flex flex-col">
                    <span class="text-brandBlue font-bold text-xl leading-none">MELJOY EVENTS</span>
                    <span class="text-brandRed text-xs font-semibold tracking-widest uppercase">Function Master</span>
                </div>
                <div class="hidden md:flex space-x-8 font-medium">
                    <a href="#home" class="hover:text-brandRed transition">Home</a>
                    <a href="#about" class="hover:text-brandRed transition">About</a>
                    <a href="#services" class="hover:text-brandRed transition">Services</a>
                    <a href="#contact" class="hover:text-brandRed transition">Contact</a>
                </div>
                <div class="flex items-center space-x-4">
                    <a href="tel:0292401087" class="hidden lg:block text-brandBlue font-semibold">029 240 1087</a>
                    <a href="#contact" class="bg-brandRed text-white px-6 py-2 rounded-full font-bold hover:bg-red-700 transition shadow-lg">Get Quote</a>
                </div>
            </div>
        </div>
    </nav>

    <section id="home" class="relative h-screen flex items-center pt-20 overflow-hidden">
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1519167758481-83f550bb49b3?auto=format&fit=crop&q=80" alt="Event background" class="w-full h-full object-cover opacity-20">
            <div class="absolute inset-0 bg-gradient-to-r from-white via-white/80 to-transparent"></div>
        </div>
        
        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="max-w-2xl">
                <h1 class="text-5xl md:text-7xl font-bold text-brandBlue leading-tight mb-6">
                    Excellence in Every <span class="text-brandRed">Occasion.</span>
                </h1>
                <p class="text-lg text-gray-600 mb-8 leading-relaxed">
                    Reliable, modern, and efficient event solutions for weddings, corporate functions, and public events. From premium tent hire to full-scale event management.
                </p>
                <div class="flex flex-col sm:flex-row gap-4">
                    <a href="#contact" class="bg-brandBlue text-white px-8 py-4 rounded-lg text-center font-bold hover:bg-blue-900 transition flex items-center justify-center">
                        Request a Quote <i data-lucide="arrow-right" class="ml-2 w-5 h-5"></i>
                    </a>
                    <a href="tel:0773380881" class="border-2 border-brandBlue text-brandBlue px-8 py-4 rounded-lg text-center font-bold hover:bg-brandBlue hover:text-white transition">
                        Call Now
                    </a>
                </div>
            </div>
        </div>
    </section>

    <section class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-12 text-center">
                <div>
                    <div class="bg-white w-16 h-16 rounded-2xl shadow-md flex items-center justify-center mx-auto mb-6 text-brandRed">
                        <i data-lucide="shield-check" class="w-8 h-8"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-2">Reliable Service</h3>
                    <p class="text-gray-500">Punctual delivery and professional setup for every single event.</p>
                </div>
                <div>
                    <div class="bg-white w-16 h-16 rounded-2xl shadow-md flex items-center justify-center mx-auto mb-6 text-brandBlue">
                        <i data-lucide="award" class="w-8 h-8"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-2">Premium Quality</h3>
                    <p class="text-gray-500">Modern, well-maintained equipment that elevates your brand and venue.</p>
                </div>
                <div>
                    <div class="bg-white w-16 h-16 rounded-2xl shadow-md flex items-center justify-center mx-auto mb-6 text-brandRed">
                        <i data-lucide="users" class="w-8 h-8"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-2">Expert Team</h3>
                    <p class="text-gray-500">Years of experience in high-stakes corporate and private event management.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="services" class="py-24 bg-gray-50">
    <div class="max-w-7xl mx-auto px-4">
        <div class="text-center mb-16">
            <h2 class="text-4xl font-bold text-brandBlue mb-4">Our Services</h2>
            <div class="h-1 w-20 bg-brandRed mx-auto"></div>
        </div>
        
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            
            <div class="service-card bg-white p-10 rounded-xl border border-gray-50 flex flex-col items-center text-center group cursor-default">
                <div class="w-16 h-16 bg-blue-50 rounded-full flex items-center justify-center mb-4 group-hover:bg-red-50 transition-colors">
                    <i data-lucide="tent" class="text-brandBlue w-8 h-8 group-hover:text-brandRed transition-colors"></i>
                </div>
                <span class="font-bold text-gray-700 tracking-tight">Peg & Pole Tents</span>
            </div>

            <div class="service-card bg-white p-10 rounded-xl border border-gray-50 flex flex-col items-center text-center group cursor-default">
                <div class="w-16 h-16 bg-blue-50 rounded-full flex items-center justify-center mb-4 group-hover:bg-red-50 transition-colors">
                    <i data-lucide="layout" class="text-brandBlue w-8 h-8 group-hover:text-brandRed transition-colors"></i>
                </div>
                <span class="font-bold text-gray-700 tracking-tight">Frame Tents</span>
            </div>

            <div class="service-card bg-white p-10 rounded-xl border border-gray-50 flex flex-col items-center text-center group cursor-default">
                <div class="w-16 h-16 bg-blue-50 rounded-full flex items-center justify-center mb-4 group-hover:bg-red-50 transition-colors">
                    <i data-lucide="maximize-2" class="text-brandBlue w-8 h-8 group-hover:text-brandRed transition-colors"></i>
                </div>
                <span class="font-bold text-gray-700 tracking-tight">Stretch Tents</span>
            </div>

            <div class="service-card bg-white p-10 rounded-xl border border-gray-50 flex flex-col items-center text-center group cursor-default">
                <div class="w-16 h-16 bg-blue-50 rounded-full flex items-center justify-center mb-4 group-hover:bg-red-50 transition-colors">
                    <i data-lucide="palmtree" class="text-brandBlue w-8 h-8 group-hover:text-brandRed transition-colors"></i>
                </div>
                <span class="font-bold text-gray-700 tracking-tight">Cabana Tents</span>
            </div>

            <div class="service-card bg-white p-10 rounded-xl border border-gray-50 flex flex-col items-center text-center group cursor-default">
                <div class="w-16 h-16 bg-blue-50 rounded-full flex items-center justify-center mb-4 group-hover:bg-red-50 transition-colors">
                    <i data-lucide="armchair" class="text-brandBlue w-8 h-8 group-hover:text-brandRed transition-colors"></i>
                </div>
                <span class="font-bold text-gray-700 tracking-tight">Chairs Hire</span>
            </div>

            <div class="service-card bg-white p-10 rounded-xl border border-gray-50 flex flex-col items-center text-center group cursor-default">
                <div class="w-16 h-16 bg-blue-50 rounded-full flex items-center justify-center mb-4 group-hover:bg-red-50 transition-colors">
                    <i data-lucide="utensils" class="text-brandBlue w-8 h-8 group-hover:text-brandRed transition-colors"></i>
                </div>
                <span class="font-bold text-gray-700 tracking-tight">Catering Equipment</span>
            </div>

            <div class="service-card bg-white p-10 rounded-xl border border-gray-50 flex flex-col items-center text-center group cursor-default">
                <div class="w-16 h-16 bg-blue-50 rounded-full flex items-center justify-center mb-4 group-hover:bg-red-50 transition-colors">
                    <i data-lucide="flower-2" class="text-brandBlue w-8 h-8 group-hover:text-brandRed transition-colors"></i>
                </div>
                <span class="font-bold text-gray-700 tracking-tight">Decor Equipment</span>
            </div>

            <div class="service-card bg-white p-10 rounded-xl border border-gray-50 flex flex-col items-center text-center group cursor-default">
                <div class="w-16 h-16 bg-blue-50 rounded-full flex items-center justify-center mb-4 group-hover:bg-red-50 transition-colors">
                    <i data-lucide="volume-2" class="text-brandBlue w-8 h-8 group-hover:text-brandRed transition-colors"></i>
                </div>
                <span class="font-bold text-gray-700 tracking-tight">PA System Hire</span>
            </div>

            <div class="service-card bg-white p-10 rounded-xl border border-gray-50 flex flex-col items-center text-center group cursor-default">
                <div class="w-16 h-16 bg-blue-50 rounded-full flex items-center justify-center mb-4 group-hover:bg-red-50 transition-colors">
                    <i data-lucide="info" class="text-brandBlue w-8 h-8 group-hover:text-brandRed transition-colors"></i>
                </div>
                <span class="font-bold text-gray-700 tracking-tight">Mobile Toilet Hire</span>
            </div>

            <div class="service-card bg-white p-10 rounded-xl border border-gray-50 flex flex-col items-center text-center group cursor-default">
                <div class="w-16 h-16 bg-blue-50 rounded-full flex items-center justify-center mb-4 group-hover:bg-red-50 transition-colors">
                    <i data-lucide="droplets" class="text-brandBlue w-8 h-8 group-hover:text-brandRed transition-colors"></i>
                </div>
                <span class="font-bold text-gray-700 tracking-tight">Water Tanks</span>
            </div>

            <div class="service-card bg-white p-10 rounded-xl border border-gray-50 flex flex-col items-center text-center group cursor-default">
                <div class="w-16 h-16 bg-blue-50 rounded-full flex items-center justify-center mb-4 group-hover:bg-red-50 transition-colors">
                    <i data-lucide="sun" class="text-brandBlue w-8 h-8 group-hover:text-brandRed transition-colors"></i>
                </div>
                <span class="font-bold text-gray-700 tracking-tight">Solar Lights</span>
            </div>

            <div class="service-card bg-white p-10 rounded-xl border border-gray-50 flex flex-col items-center text-center group cursor-default">
                <div class="w-16 h-16 bg-blue-50 rounded-full flex items-center justify-center mb-4 group-hover:bg-red-50 transition-colors">
                    <i data-lucide="mic-2" class="text-brandBlue w-8 h-8 group-hover:text-brandRed transition-colors"></i>
                </div>
                <span class="font-bold text-gray-700 tracking-tight">Venue & Stage Hire</span>
            </div>

        </div>
    </div>
</section>

<section id="gallery" class="py-24 bg-white overflow-hidden">
    <div class="max-w-7xl mx-auto px-4">
        <div class="text-center mb-12">
            <h2 class="text-4xl font-bold text-brandBlue mb-4">Event Gallery</h2>
            <div class="h-1 w-20 bg-brandRed mx-auto mb-6"></div>
            <p class="text-gray-600 max-w-2xl mx-auto">Browse through our portfolio of successful events and premium equipment setups.</p>
        </div>

        <div class="swiper gallerySwiper pb-12">
            <div class="swiper-wrapper">
                <div class="swiper-slide cursor-pointer" onclick="openLightbox('https://images.unsplash.com/photo-1511795409834-ef04bbd61622?auto=format&fit=crop&q=80')">
                    <img src="https://images.unsplash.com/photo-1511795409834-ef04bbd61622?auto=format&fit=crop&q=80" class="w-full h-80 object-cover rounded-xl shadow-lg" alt="Wedding Setup">
                </div>
                <div class="swiper-slide cursor-pointer" onclick="openLightbox('https://images.unsplash.com/photo-1464366420604-17305bad31ff?auto=format&fit=crop&q=80')">
                    <img src="https://images.unsplash.com/photo-1464366420604-17305bad31ff?auto=format&fit=crop&q=80" class="w-full h-80 object-cover rounded-xl shadow-lg" alt="Corporate Tent">
                </div>
                <div class="swiper-slide cursor-pointer" onclick="openLightbox('https://images.unsplash.com/photo-1478146896981-b80fe463b330?auto=format&fit=crop&q=80')">
                    <img src="https://images.unsplash.com/photo-1478146896981-b80fe463b330?auto=format&fit=crop&q=80" class="w-full h-80 object-cover rounded-xl shadow-lg" alt="Catering Equipment">
                </div>
                <div class="swiper-slide cursor-pointer" onclick="openLightbox('https://images.unsplash.com/photo-1505236858219-8359eb29e329?auto=format&fit=crop&q=80')">
                    <img src="https://images.unsplash.com/photo-1505236858219-8359eb29e329?auto=format&fit=crop&q=80" class="w-full h-80 object-cover rounded-xl shadow-lg" alt="Stretch Tent Setup">
                </div>
                <div class="swiper-slide cursor-pointer" onclick="openLightbox('https://images.unsplash.com/photo-1492684223066-81342ee5ff30?auto=format&fit=crop&q=80')">
                    <img src="https://images.unsplash.com/photo-1492684223066-81342ee5ff30?auto=format&fit=crop&q=80" class="w-full h-80 object-cover rounded-xl shadow-lg" alt="Stage Lighting">
                </div>
            </div>
            
            <div class="flex justify-center items-center space-x-4 mt-8">
                <div class="swiper-button-prev-custom cursor-pointer text-brandBlue hover:text-brandRed transition">
                    <i data-lucide="chevron-left" class="w-10 h-10"></i>
                </div>
                <div class="swiper-pagination !static !w-auto"></div>
                <div class="swiper-button-next-custom cursor-pointer text-brandBlue hover:text-brandRed transition">
                    <i data-lucide="chevron-right" class="w-10 h-10"></i>
                </div>
            </div>
        </div>
    </div>
</section>
<div id="lightbox" class="fixed inset-0 z-[100] bg-black/90 hidden flex items-center justify-center p-4">
    <button onclick="closeLightbox()" class="absolute top-6 right-6 text-white hover:text-brandRed">
        <i data-lucide="x" class="w-10 h-10"></i>
    </button>
    <img id="lightbox-img" src="" class="max-w-full max-h-[90vh] rounded-lg shadow-2xl">
</div>

    <section id="contact" class="py-24 bg-brandBlue text-white">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-1 lg:grid-cols-2 gap-16">
            <div>
                <h2 class="text-4xl font-bold mb-8">Let's Plan Your Next Event</h2>
                <p class="text-blue-100 mb-12">Contact MelJoy Events today for a customized quotation tailored to your specific needs.</p>
                
                <div class="space-y-6">
                    <div class="flex items-start">
                        <i data-lucide="map-pin" class="mr-4 text-brandRed"></i>
                        <p>61058 Pelandaba</p>
                    </div>
                    <div class="flex items-start">
                        <i data-lucide="phone" class="mr-4 text-brandRed"></i>
                        <div>
                            <p>077 338 0881 | 077 175 6475</p>
                            <p>029 240 1087 (Landline)</p>
                        </div>
                    </div>
                    <div class="flex items-start">
                        <i data-lucide="mail" class="mr-4 text-brandRed"></i>
                        <p>masterfunction1@gmail.com</p>
                    </div>
                    <div class="flex items-start">
                        <i data-lucide="clock" class="mr-4 text-brandRed"></i>
                        <p>Mon – Fri: 07:00 – 17:00</p>
                    </div>
                </div>
            </div>

            <div class="bg-white rounded-2xl p-8 text-gray-900 shadow-2xl">
                <form action="#" class="space-y-4">
                    <div class="grid grid-cols-2 gap-4">
                        <input type="text" placeholder="Full Name" class="w-full p-3 border rounded-lg focus:outline-brandRed">
                        <input type="text" placeholder="Phone Number" class="w-full p-3 border rounded-lg focus:outline-brandRed">
                    </div>
                    <input type="email" placeholder="Email Address" class="w-full p-3 border rounded-lg focus:outline-brandRed">
                    <div class="grid grid-cols-2 gap-4">
                        <input type="date" class="w-full p-3 border rounded-lg focus:outline-brandRed">
                        <select class="w-full p-3 border rounded-lg focus:outline-brandRed">
                            <option>Select Service</option>
                            <option>Tent Hire</option>
                            <option>Catering/Decor</option>
                            <option>PA System</option>
                            <option>Full Management</option>
                        </select>
                    </div>
                    <textarea rows="4" placeholder="Your Message" class="w-full p-3 border rounded-lg focus:outline-brandRed"></textarea>
                    <button class="w-full bg-brandRed text-white py-4 rounded-lg font-bold hover:bg-red-700 transition uppercase tracking-wider">Send Quotation Request</button>
                </form>
            </div>
        </div>
    </section>

    <footer class="bg-gray-900 text-gray-400 py-12">
        <div class="max-w-7xl mx-auto px-4 text-center">
            <div class="mb-8 flex flex-col items-center">
                <span class="text-white font-bold text-2xl uppercase tracking-tighter">MelJoy Events</span>
                <span class="text-brandRed font-semibold text-sm">FUNCTION MASTER</span>
            </div>
            <p class="mb-8">Driven by Excellence. Designed for You.</p>
            <div class="flex justify-center space-x-6 mb-8">
                <a href="https://wa.me/263773380881" class="w-12 h-12 bg-green-600 text-white rounded-full flex items-center justify-center hover:scale-110 transition shadow-lg">
                    <i data-lucide="message-circle"></i>
                </a>
            </div>
            <hr class="border-gray-800 mb-8">
            <p class="text-sm">&copy; 2026 MelJoy Investments. All Rights Reserved.</p>
        </div>
    </footer>

    <script>
        // Initialize Lucide icons
        lucide.createIcons();
    </script>
</body>
</html>
