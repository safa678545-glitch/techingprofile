# BUILD PROMPT — Fahim Rahman Teaching Portfolio Website
## Ready to paste into Claude Opus 4.6

---

## YOUR TASK

Build a single, self-contained `index.html` teaching portfolio website for Fahim Rahman M,
a software engineer and tech educator based in Abu Dhabi. The audience is non-technical:
parents, school coordinators, and adult learners. Language is English only.
Zero jargon. Warm, confident, professional tone throughout.

---

## TECHNICAL REQUIREMENTS

- Single `index.html` file — all CSS and JS embedded inside, no external files
- Fonts via Google Fonts CDN only: `Playfair Display` (headings) + `Nunito` (body)
- Icons: inline SVG only
- Animations: CSS keyframes — staggered section reveals on scroll (use IntersectionObserver),
  smooth hover effects on cards and buttons
- Fully responsive — mobile-first layout
- Sticky navigation bar
- Smooth scroll between sections

---

## DESIGN SPECIFICATION

**Color Palette** (use as CSS variables):
- Background: #FAFAF8 (warm off-white)
- Primary: #1B4D3E (deep teal/dark green)
- Accent: #E8A838 (warm amber)
- Text: #1A1A1A
- Card background: #FFFFFF
- Muted text: #6B7280
- Border/shadow: subtle, soft (box-shadow: 0 2px 20px rgba(0,0,0,0.07))

**Cards**: Rounded corners (border-radius: 16px), soft drop shadow, hover lifts slightly
**Buttons**: Primary = solid teal with amber hover; Secondary = outlined teal
**Section spacing**: Generous padding (80px top/bottom desktop, 48px mobile)
**Aesthetic**: Warm editorial. NOT dark mode. NOT purple. NOT generic tech startup look.

---

## SITE STRUCTURE — BUILD EXACTLY THESE SECTIONS IN ORDER

---

### SECTION 1: Navigation Bar (sticky)
- Left: Name "Fahim Rahman" in Playfair Display, teal color
- Right links: About · What I Teach · My Work · Contact
- White background, subtle bottom border
- Hamburger menu on mobile

---

### SECTION 2: Hero
- Headline (Playfair Display, large): "I Help People Learn Tech — At Any Age"
- Sub-headline (Nunito): "From 5-year-olds discovering coding for the first time, to adults
  building real AI projects — I teach programming in a way that actually makes sense."
- Two buttons: [Explore My Courses ↓] (primary) and [Get in Touch] (secondary)
- Background: soft gradient mesh using teal and amber tones, NOT a solid color
- Animated entrance: headline fades up, sub-headline fades up with delay, buttons fade in last

---

### SECTION 3: About Me
- Section label (small caps, amber): "ABOUT"
- Headline: "A Software Engineer Who Loves to Teach"
- Body copy (use exactly this text):

  "I'm Fahim, a software engineer based in Abu Dhabi with over 2 years of professional
  experience building real software used by insurance companies, financial institutions,
  and startups across the UAE. I've worked with artificial intelligence, built systems
  that handle hundreds of thousands of users, and contributed to technology research
  in India.

  Today, I channel that real-world experience into teaching — because the best teachers
  are people who actually do the work. Whether you're 6 years old and curious about
  computers, or an adult looking to switch careers into tech, I'll meet you where you are.

  I'm currently enrolled at 42 Abu Dhabi, one of the world's most selective coding
  schools, where learning never stops."

- Below the text, 4 credential badges in a row (icon + label):
  - 🏢 2+ Years Industry Experience
  - 🎓 B.Tech Computer Science
  - 📜 Stanford ML Certified
  - 🏫 42 Abu Dhabi Student

- Right side (desktop): circular profile photo placeholder — a clean illustrated avatar or
  initials circle "FR" in teal, amber border ring, with caption "Photo coming soon"

---

### SECTION 4: What I Teach
- Section label (small caps, amber): "CURRICULUM"
- Headline: "A Course for Every Age"
- Sub-text: "Four age-based learning tracks — plus a professional course for anyone ready
  to build real-world software."
- Layout: 2×2 grid of age track cards (desktop) / stacked (mobile), followed by the
  standalone .NET course card displayed full-width below, visually separated with a
  thin amber divider line and a small label: "ALSO AVAILABLE — PROFESSIONAL TRACK"
- Each age track card has: colored age badge, tier name, tools row (pill chips), bullet
  list of what they'll learn in plain language, and a "They'll build:" highlight line

**Card 1 — Ages 5–7 "First Steps in Tech"** (accent color: #FFF3CD amber tint)
- Badge: "Ages 5–7"
- Tools chips: Scratch
- Learn:
  • Think like a computer using colourful drag-and-drop blocks
  • Create animated stories and simple games
  • No reading required — fully visual and playful
- They'll build: A moving character that follows their own instructions

**Card 2 — Ages 7–13 "Young Problem Solvers"** (accent color: #FFF0E6 orange tint)
- Badge: "Ages 7–13"
- Tools chips: Scratch · Python
- Learn:
  • Build more complex games and interactive projects
  • Write their first real lines of code in Python
  • Learn to break big problems into small, solvable steps
- They'll build: Their own quiz game or simple calculator

**Card 3 — Ages 14–18 "Teen Engineers"** (accent color: #E8F4F8 teal tint)
- Badge: "Ages 14–18"
- Tools chips: Python · C · Arduino · AI Basics
- Learn:
  • Python programming — build real, useful programs
  • How computers actually work (C programming)
  • Hands-on hardware: LEDs, sensors, and motors with Arduino
  • What Artificial Intelligence is and how to use it
- They'll build: A working Arduino project + a Python application

**Card 4 — Ages 18+ "Future Professionals"** (accent color: #F0F7F4 green tint)
- Badge: "Ages 18+"
- Tools chips: Python · C · Django · SQL · AI · Computer Vision
- Learn:
  • Advanced programming — industry-level Python and C
  • Build complete websites and web apps from scratch
  • Work with databases and understand how data is stored and managed
  • Deep dive into AI: image recognition, language models, real deployments
- They'll build: A full portfolio-worthy project to show employers

**STANDALONE COURSE CARD — Full Width, below the 2×2 grid**

Design: wider card with a dark teal (#1B4D3E) left panel and white right panel (split layout
on desktop). On mobile, stacks vertically. Has a "PROFESSIONAL COURSE" badge in amber.
This card should feel more premium and serious than the age-track cards.

- Left dark panel contains:
  - Small amber badge: "PROFESSIONAL COURSE"
  - Course name (Playfair Display, white, large): ".NET Full-Stack Development"
  - One-liner (white, muted): "For career switchers & university students ready to build
    real software."
  - Tools chips (amber outlined on dark): C# · ASP.NET Core · Entity Framework · SQL Server
    · Angular · REST APIs · Azure DevOps · Docker

- Right white panel contains:
  - Section label: "What you'll learn"
  - Bullet points:
    • How professional software is built — from database to user interface
    • Backend development: build the engine that powers web applications
    • Connect your app to a database and manage real data securely
    • Build clean, interactive front-end interfaces with Angular
    • Use industry tools like Git, Docker, and cloud deployment pipelines
    • Follow the same patterns used by professional software teams worldwide
  - "You'll build:" highlight line: A complete, deployable web application with login,
    data management, and a live front-end — ready to show in a job interview
  - Small credibility note (italic, muted): "Taught by an engineer with 2+ years
    delivering production .NET systems for UAE insurance and financial companies."

---

### SECTION 5: My Work
- Section label (small caps, amber): "MY WORK"
- Headline: "Real Projects. Real Results."
- Sub-text: "I don't just teach theory — I build things. Here's a sample."

**Featured Project Card** (larger, prominent, teal left border accent):
- Tag badge: "🏆 Hackathon Project — Built in 3 Days"
- Project name: "Planor.ai"
- Description: "An AI-powered study plan creator built specifically for teachers who work
  with students with autism. Designed for teachers at Al Karama School, it helps educators
  generate personalised, structured learning plans quickly and easily."
- Live link button: [View Live Project →] linking to https://alkaramahack-production.up.railway.app/
- Note below link: "Built in just 3 days at a hackathon"

**3 smaller work highlight cards below** (no links, just descriptions):
1. "A smart document scanner that automatically reads and sorts files with 99% accuracy —
    reducing manual paperwork by 85%."
2. "An AI recommendation system that suggests the right insurance products to customers
    automatically, saving hours of manual work."
3. "A computer vision tool used in agriculture to check crop spacing and plant health
    from photos taken in the field."

- GitHub link line at bottom: "More projects on GitHub → github.com/AlgRizmiCE780"
  (link to https://github.com/AlgRizmiCE780)

---

### SECTION 6: Contact
- Section label (small caps, amber): "CONTACT"
- Headline: "Let's Build Something Together"
- Sub-text: "Whether you're a parent, a student, or a school — I'd love to hear from you."
- 3 contact cards side by side:
  - 📧 Email: rahmanbinfaruq@outlook.com (mailto link)
  - 📱 Phone: +971 562074075
  - 💼 LinkedIn: linkedin.com/in/rahmanbinfaruq (open in new tab)
- Large CTA button below: [Send Me an Email] — mailto:rahmanbinfaruq@outlook.com

---

### FOOTER
- "© 2025 Fahim Rahman M · Abu Dhabi, UAE"
- Small links: LinkedIn · GitHub
- Minimal, dark teal background, white text

---

## ANIMATIONS — IMPLEMENT ALL OF THESE

1. On page load: hero headline slides up + fades in (0.6s), sub-text follows (delay 0.2s),
   buttons follow (delay 0.4s)
2. On scroll into view (IntersectionObserver): each section fades up from 20px below
3. Curriculum cards: stagger their entrance — age track cards first (100ms gaps), then
   the .NET standalone card slides in last with a slight left-to-right reveal
4. Cards on hover: translateY(-6px), shadow deepens (transition: 0.25s ease)
5. Buttons on hover: background shifts, slight scale(1.03)
6. Nav links: amber underline slides in from left on hover
7. Credential badges: gentle pulse animation on page load

---

## IMPORTANT CONSTRAINTS

- NO Lorem Ipsum anywhere — use only the exact copy provided above
- NO dark mode
- NO purple colors anywhere
- NO tech jargon visible to users (no "API", "ML", "XGBoost", "YOLOv8" in visible text)
- All external links open in new tab (`target="_blank" rel="noopener"`)
- The site must look polished and complete — not like a template or starter kit
- Photo placeholder must look intentional, not broken

---

## OUTPUT

Return the complete, working `index.html` file. Nothing else.
