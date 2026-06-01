# Viral Edge Solution — Premium Next.js Portfolio Website

## Tech Stack
- Next.js 15
- Tailwind CSS
- Framer Motion
- Lucide React Icons
- Dark/Light Mode
- Responsive Design
- Admin Dashboard Starter

---

# 1. Create Project

```bash
npx create-next-app@latest viral-edge-solution
cd viral-edge-solution
```

Install dependencies:

```bash
npm install framer-motion lucide-react next-themes
```

---

# 2. Tailwind Setup

## app/globals.css

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

html {
  scroll-behavior: smooth;
}

body {
  background: #050816;
  color: white;
}

.gradient-text {
  background: linear-gradient(to right, #3b82f6, #06b6d4);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.glow {
  box-shadow: 0 0 40px rgba(59,130,246,0.4);
}
```

---

# 3. Main Layout

## app/layout.js

```jsx
import './globals.css'

export const metadata = {
  title: 'Viral Edge Solution',
  description: 'Shopify & Web Development Expert',
}

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  )
}
```

---

# 4. Homepage

## app/page.js

```jsx
'use client'

import { motion } from 'framer-motion'
import { Moon, Sun, ArrowRight } from 'lucide-react'
import { useState } from 'react'

export default function Home() {
  const [dark, setDark] = useState(true)

  return (
    <main className={`${dark ? 'bg-[#050816] text-white' : 'bg-white text-black'} min-h-screen transition-all duration-300`}>
      {/* Navbar */}
      <nav className="fixed top-0 left-0 w-full backdrop-blur-lg border-b border-white/10 z-50">
        <div className="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
          <h1 className="text-2xl font-bold gradient-text">
            Viral Edge Solution
          </h1>

          <div className="hidden md:flex gap-8 text-sm font-medium">
            <a href="#home">Home</a>
            <a href="#services">Services</a>
            <a href="#work">Work</a>
            <a href="#about">About</a>
            <a href="#contact">Contact</a>
          </div>

          <button
            onClick={() => setDark(!dark)}
            className="p-2 rounded-full border border-white/20"
          >
            {dark ? <Sun size={18} /> : <Moon size={18} />}
          </button>
        </div>
      </nav>

      {/* Hero Section */}
      <section
        id="home"
        className="min-h-screen flex items-center justify-center px-6"
      >
        <div className="max-w-7xl mx-auto grid md:grid-cols-2 gap-16 items-center">
          <motion.div
            initial={{ opacity: 0, y: 50 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ duration: 0.8 }}
          >
            <p className="text-blue-400 mb-4 uppercase tracking-[4px]">
              Shopify & Web Dev Expert
            </p>

            <h1 className="text-5xl md:text-7xl font-bold leading-tight mb-6">
              Building Modern
              <span className="gradient-text"> Digital Experiences</span>
            </h1>

            <p className="text-gray-400 text-lg mb-8 max-w-xl">
              Premium Shopify development, modern websites, and high-converting
              digital solutions for brands ready to scale.
            </p>

            <div className="flex gap-4">
              <button className="bg-blue-600 hover:bg-blue-700 transition px-6 py-3 rounded-xl flex items-center gap-2 glow">
                Get Started
                <ArrowRight size={18} />
              </button>

              <button className="border border-white/20 px-6 py-3 rounded-xl">
                View Work
              </button>
            </div>
          </motion.div>

          <motion.div
            initial={{ opacity: 0, scale: 0.8 }}
            animate={{ opacity: 1, scale: 1 }}
            transition={{ duration: 1 }}
            className="relative"
          >
            <div className="absolute inset-0 bg-blue-500 blur-[120px] opacity-30"></div>

            <img
              src="/profile.png"
              alt="Abdulhayyi"
              className="relative rounded-3xl border border-white/10 glow"
            />
          </motion.div>
        </div>
      </section>

      {/* Services */}
      <section id="services" className="py-32 px-6">
        <div className="max-w-7xl mx-auto">
          <h2 className="text-4xl font-bold mb-16 text-center">
            My <span className="gradient-text">Services</span>
          </h2>

          <div className="grid md:grid-cols-3 gap-8">
            {[
              'Shopify Store Development',
              'Modern Website Design',
              'E-commerce Growth Solutions'
            ].map((service, index) => (
              <motion.div
                whileHover={{ y: -10 }}
                key={index}
                className="p-8 rounded-3xl border border-white/10 bg-white/5 backdrop-blur-lg"
              >
                <div className="w-14 h-14 rounded-2xl bg-blue-600 mb-6"></div>
                <h3 className="text-2xl font-semibold mb-4">{service}</h3>
                <p className="text-gray-400">
                  Premium high-converting solutions tailored for modern businesses.
                </p>
              </motion.div>
            ))}
          </div>
        </div>
      </section>

      {/* Work */}
      <section id="work" className="py-32 px-6 bg-black/20">
        <div className="max-w-7xl mx-auto">
          <h2 className="text-4xl font-bold mb-16 text-center">
            Featured <span className="gradient-text">Projects</span>
          </h2>

          <div className="grid md:grid-cols-2 gap-8">
            {[1,2,3,4].map((item) => (
              <div
                key={item}
                className="rounded-3xl overflow-hidden border border-white/10 bg-white/5"
              >
                <div className="h-64 bg-gradient-to-r from-blue-500 to-cyan-500"></div>

                <div className="p-6">
                  <h3 className="text-2xl font-bold mb-3">
                    Shopify Premium Store
                  </h3>

                  <p className="text-gray-400 mb-4">
                    Modern responsive Shopify website built for conversion and performance.
                  </p>

                  <button className="text-blue-400">
                    View Project →
                  </button>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* About */}
      <section id="about" className="py-32 px-6">
        <div className="max-w-6xl mx-auto grid md:grid-cols-2 gap-16 items-center">
          <img
            src="/profile.png"
            className="rounded-3xl border border-white/10"
          />

          <div>
            <h2 className="text-5xl font-bold mb-6">
              About <span className="gradient-text">Me</span>
            </h2>

            <p className="text-gray-400 text-lg leading-relaxed mb-6">
              I'm Abdulhayyi, founder of Viral Edge Solution. I help brands build
              high-converting Shopify stores and modern web experiences that stand out.
            </p>

            <div className="grid grid-cols-2 gap-6 mt-10">
              <div>
                <h3 className="text-4xl font-bold text-blue-400">50+</h3>
                <p className="text-gray-400">Projects</p>
              </div>

              <div>
                <h3 className="text-4xl font-bold text-blue-400">100%</h3>
                <p className="text-gray-400">Client Focus</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Contact */}
      <section id="contact" className="py-32 px-6 bg-black/20">
        <div className="max-w-3xl mx-auto text-center">
          <h2 className="text-5xl font-bold mb-6">
            Let's Build Something
            <span className="gradient-text"> Great</span>
          </h2>

          <p className="text-gray-400 mb-10">
            Ready to grow your brand with a premium Shopify or web solution?
          </p>

          <form className="space-y-6">
            <input
              type="text"
              placeholder="Your Name"
              className="w-full p-4 rounded-2xl bg-white/5 border border-white/10"
            />

            <input
              type="email"
              placeholder="Your Email"
              className="w-full p-4 rounded-2xl bg-white/5 border border-white/10"
            />

            <textarea
              rows="6"
              placeholder="Your Message"
              className="w-full p-4 rounded-2xl bg-white/5 border border-white/10"
            ></textarea>

            <button className="bg-blue-600 hover:bg-blue-700 transition px-8 py-4 rounded-2xl glow">
              Send Message
            </button>
          </form>
        </div>
      </section>
    </main>
  )
}
```

---

# 5. Add Your Images

Create:

```bash
public/profile.png
public/logo.png
```

Add:
- Your professional image
- Viral Edge Solution logo

---

# 6. Run Project

```bash
npm run dev
```

Open:

```bash
http://localhost:3000
```

---

# 7. Deploy Website

## Recommended: Vercel

```bash
npm install -g vercel
vercel
```

---

# 8. Future Upgrades

You can later add:

- CMS Dashboard
- Real Authentication
- Stripe Payments
- Booking System
- Blog System
- AI Chat Assistant
- Client Portal
- Admin Analytics
- Portfolio CMS
- Live Notifications
- 3D Animations
- GSAP Effects

---

# 9. Recommended Folder Structure

```bash
app/
components/
public/
styles/
lib/
utils/
admin/
```

---

# 10. Recommended Hosting

- Vercel
- Netlify
- Cloudflare Pages

---

# 11. Next Premium Upgrade Ideas

- Animated Cursor
- Particle Background
- Interactive Globe
- Mouse Trail Effects
- Dynamic Portfolio Filtering
- Video Background Hero
- Floating Tech Icons
- AI Contact Assistant

---

# DONE ✅

Your premium Viral Edge Solution website structure is now ready.

