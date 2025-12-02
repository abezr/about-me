# Portfolio Generation Prompt

> **Use this prompt to recreate or adapt this portfolio approach for other contexts.**

---

## Session Setup Prompt

```
I need to create a personal portfolio/landing page GitHub repository with AI-generated 
infographics. Apply the same approach used for the ComplexChaos architecture review:

1. Fetch and analyze my CV/LinkedIn content
2. Generate professional infographics using image generation (GPT-Image-1 or similar)
3. Structure as an interview-ready presentation
4. Optimize for a specific job position

TARGET POSITION: [Insert job description here]

CV/RESUME: [Insert link or paste content]
LINKEDIN: [Insert LinkedIn URL]

INFOGRAPHICS TO GENERATE:
1. Hero banner with name, title, key badges
2. Career timeline showing progression
3. Technical skills radar/competency map
4. Achievements with quantified metrics
5. Value proposition (why hire me)
6. Education and certifications

STYLE: Modern dark theme, premium SaaS aesthetic (Vercel/Linear style), 
gradient accents, glass-morphism effects, clean typography.

OUTPUT: GitHub README.md with embedded infographics, optimized for the target role.
```

---

## Infographic Generation Prompts

### 1. Hero Banner
```
Create a hero banner for a software engineer's personal portfolio website. 
Modern dark theme with animated-style gradient mesh background (deep blue, purple, teal).

Main text (large, bold, centered): "[YOUR NAME]"
Subtitle: "[Your Title] | [Specialty 1] | [Specialty 2]"

Below subtitle, three glowing badge pills:
- "[X]+ Years Experience"
- "[Location]"  
- "Available for Hire"

At bottom, tech logo icons: [Your tech stack icons]

Premium SaaS landing page aesthetic. Clean modern typography. 
Resolution 1920x800 hero banner format.
```

### 2. Career Timeline
```
Create a professional career timeline infographic. Modern dark theme with gradient blues.
Horizontal timeline from [START YEAR] to [END YEAR].

Title: "[X]+ YEARS OF ENGINEERING EXCELLENCE"
Subtitle: "From [Start Role] to [Current Role]"

Timeline nodes (left to right):
[YEAR]: "[Company]" - [Level]
- Icon: [relevant icon]
- "[Key technologies/focus]"

[Repeat for each role...]

Show career progression arrow curving upward. Each node glows with different accent color.
Premium tech portfolio aesthetic. Resolution 1920x600 banner format.
```

### 3. Technical Skills Radar
```
Create a professional technical skills radar/competency infographic. 
Modern dark theme with neon accents.

Title: "TECHNICAL COMPETENCIES"
Subtitle: "[Your specialty]"

Show 6 skill domains as interconnected hexagonal clusters:

1. [DOMAIN 1] (color glow) - [Skills list]
2. [DOMAIN 2] (color glow) - [Skills list]
3. [DOMAIN 3] (color glow) - [Skills list]
4. [DOMAIN 4] (color glow) - [Skills list] - HIGHLIGHTED as differentiator
5. [DOMAIN 5] (color glow) - [Skills list]
6. [DOMAIN 6] (color glow) - [Skills list]

Premium dashboard aesthetic with glowing connections. Resolution 1920x1080.
```

### 4. Achievements Metrics
```
Create a professional achievements/impact metrics infographic. 
Modern dark theme with gradient from deep blue to purple.

Title: "IMPACT & ACHIEVEMENTS"
Subtitle: "Measurable Results Across [X]+ Years"

Display 6 key metrics as glowing stat cards in 2 rows:

Row 1:
- "[NUMBER]" [Metric 1] (icon) - [color]
- "[NUMBER]" [Metric 2] (icon) - [color]
- "[NUMBER]" [Metric 3] (icon) - [color]

Row 2:
- "[NUMBER]" [Metric 4] (icon) - [color]
- "[NUMBER]" [Metric 5] (icon) - [color]
- "[NUMBER]" [Metric 6] (icon) - [color]

Below metrics, add 3 notable project badges.
Premium dashboard aesthetic. Resolution 1920x900.
```

### 5. Value Proposition
```
Create a professional "Why Hire Me" value proposition infographic for [TARGET ROLE]. 
Modern dark theme with electric blue and coral accents.

Title: "PERFECT FIT FOR YOUR TEAM"
Subtitle: "[Target Role Title]"

Show a central hub-and-spoke diagram with 5 connected value propositions:

CENTER HUB: Profile silhouette with "[X]+ Years [Specialty]" badge

SPOKE 1: "[Value 1]" - "[Description]" - [Icon]
SPOKE 2: "[Value 2]" - "[Description]" - [Icon]
SPOKE 3: "[Value 3]" - "[Description]" - [Icon] - HIGHLIGHTED
SPOKE 4: "[Value 4]" - "[Description]" - [Icon]
SPOKE 5: "[Value 5]" - "[Description]" - [Icon]

Connect spokes with glowing lines to center. Resolution 1920x1080.
```

### 6. Education
```
Create a professional education and certifications infographic. 
Modern dark theme with gradient accents.

Title: "EDUCATION & CERTIFICATIONS"

Show 3 sections:

SECTION 1 - FORMAL EDUCATION (blue theme):
"[University Name]"
- [Degree]: "[Field]" ([Years])
- [Degree]: "[Field]" ([Years])

SECTION 2 - PROFESSIONAL TRAINING (green theme):
"[Institution]" - "[Course]" ([Year])
"[Institution]" - "[Course]" ([Year])

SECTION 3 - CERTIFICATIONS (gold theme):
"[Certification Name]" - [Issuer]

Premium dark dashboard aesthetic. Resolution 1920x700.
```

---

## README Structure Template

```markdown
<div align="center">
<img src="./assets/infographics/hero-banner.png" alt="[Name] - [Title]" width="100%">

[![LinkedIn](badge)](link)
[![Email](badge)](mailto:)
</div>

---

## About Me
> [Elevator pitch paragraph]

---

## Career Journey
<img src="./assets/infographics/career-timeline.png">
[Timeline table with details]

---

## Technical Competencies  
<img src="./assets/infographics/technical-skills.png">
[Skills breakdown]

---

## Impact & Achievements
<img src="./assets/infographics/achievements.png">
[Quantified results table]

---

## Why Hire Me
<img src="./assets/infographics/value-proposition.png">
[Role-specific fit table]

---

## Education & Certifications
<img src="./assets/infographics/education.png">
[Academic details]

---

## Let's Connect
[Contact information]
```

---

## Key Principles

1. **Fetch real data** — Don't make up content. Use CV/LinkedIn as source of truth.
2. **Optimize for target role** — Highlight skills/experience that match job requirements.
3. **Quantify everything** — Numbers are more compelling than adjectives.
4. **Consistent visual style** — Dark theme, gradient accents, premium SaaS aesthetic.
5. **Mobile-friendly** — Use `width="100%"` for responsive images.
6. **Demonstrate meta-skills** — The portfolio itself shows AI-assisted development capability.

---

## Tools Used

- **Image Generation**: GPT-Image-1 (gpt-image-1 model)
- **Document Parsing**: Crawler + summarize_large_document for CV/LinkedIn
- **Hosting**: GitHub Pages (free) or any static host
- **Format**: Markdown with embedded images

---

*This approach can be adapted for any role: Backend, Frontend, DevOps, ML Engineer, etc.*
