# Anthony Malon
**Senior Product Manager · AI products and digital customer journeys**
Dubai · [LinkedIn](https://www.linkedin.com/in/anthonymalon) · anthony@malonadvisory.com

10 years in product management for Stellantis, BNP Paribas Personal Finance, RATP, EDF and AG2R La Mondiale. Today I also build working prototypes myself with AI coding agents, so a team can click through an idea before anyone writes a ticket.

**The fastest way to see how I work: try the demos below.** They run in the browser, with no sign-up, and use sample data (WeStay Desk is shown in a live walkthrough).

## Try the live demos

| Demo | What you can do | Link |
|---|---|---|
| **24/7 voice assistant for a car dealership** | Click "Talk to us 24/7" and ask, out loud, about models, prices, finance or trade-in, in English or Arabic. Then book a test drive. | [Nissan Dubai concept](https://car-dealership-omega-sandy.vercel.app/nissan-dubai) · [Lexus UAE concept](https://car-dealership-omega-sandy.vercel.app/lexus-uae) |
| **Liwan Desk: WhatsApp assistant for a clinic** | Send messages as a patient and watch the assistant answer prices, hours and bookings, or hand the message to the receptionist with the reason. The demo uses sample replies, with no live AI. | [Open the demo](https://liwan-dental-demo.vercel.app) · [Code](https://github.com/Anthomalone/liwan-desk) |
| **WeStay Desk: lead capture for a luxury concierge** | Send a jet, yacht or chauffeur enquiry from the web form or WhatsApp, see it scored and checked on the team desk, then approve the drafted quote. | [Walkthrough on request](https://www.linkedin.com/in/anthonymalon) |
| **Rounds: licence renewal app** | Walk through a healthcare professional's licence and training renewal, step by step. | [Open the demo](https://license-renewal-demo.vercel.app) |

*All demos are independent concepts I built. They are not official websites of the brands named.*

## Featured projects

### 1. Car dealership voice assistant
*Live demo · Next.js, ElevenLabs voice agent, Calendly, Vercel*
- **Problem:** car buyers ask questions in the evening and at weekends, when showrooms can't answer, and leads go cold before a test drive is booked.
- **What it does:** a voice assistant answers 24/7, in English or Arabic, from the dealership's real line-up and prices, then books a 30-minute test drive at a showroom or at home.
- **Product decisions:** one site file per dealership, so a new brand is added with data, not new code. Prices come from the brand's own website, with the date they were copied shown on the page. The assistant follows a written price rule, so it repeats the published price and doesn't invent one.
- **Outcome:** working concept. No results claimed.

### 2. Liwan Desk: an AI front desk that can't make things up
*Live demo · Next.js, Claude, Vercel*
- **Problem:** a clinic's WhatsApp fills with the same questions, answered late by busy staff. In healthcare, a chatbot that invents a price or a slot is worse than no answer.
- **What it does:** sorts each message, applies the clinic's rules in code, lets the AI write the reply but not choose the numbers, checks every reply before it goes out, and hands anything uncertain to a person with the reason.
- **Product decisions:** prices and opening hours live in code, not in the prompt. Words like "pain" or "bleeding" always go to a person. Every step and its cost is shown, so the clinic can see what the assistant did.
- **Outcome:** working concept with made-up data. No results claimed.

### 3. WeStay Desk: CRM automation that captures and qualifies luxury travel leads
*Working concept · Next.js, TypeScript, Claude API, WhatsApp via 360dialog (test mode) · an independent concept, not affiliated with WeStay*
- **Problem:** a luxury concierge (private jets, helicopters, yachts, chauffeurs) receives enquiries through a generic "Enquire now" form with no trip details. Every lead starts with a back-and-forth to collect dates, numbers and places, and the team can't see which leads to answer first.
- **What it does:** captures each enquiry from a structured web form or WhatsApp, reads it with AI, checks it against 11 business rules in code, scores the lead from 1 to 10 with the reasons, and alerts the team on WhatsApp for hot leads and emergencies. It drafts a quote priced from the rate card, which the team approves before anything with a price reaches the guest.
- **Product decisions:** the AI reads and writes the wording, but code decides every status, score and price. Automatic guest replies are approved templates, and the price lines are rendered by code so no amount can be invented. Each quote needs an approval, and is sent once only. Emergencies and complaints always reach a person, and are never treated as duplicates. The team signs in, and every action is logged without guest message text. It was built in two parallel lanes (design and functionality), with three rounds of review by a second AI model.
- **Outcome:** working concept with made-up data. On 40 sample enquiries it gave the expected result 40 times out of 40, sent no quote without an approval, and cost USD 0.0002 in AI per enquiry. No results claimed with real clients. The code is private; I'm happy to walk through it live.

### 4. Voyages-AI: lead qualification for travel advisors
*Live service · [voyages-ai.com](https://voyages-ai.com)*
- **Problem:** independent travel advisors lose time on enquiries that never turn into trips.
- **What it does:** qualifies and follows up travel leads with AI, so advisors spend their time on travellers ready to book.
- **Outcome:** taken from pilot to a first paying client.

### 5. Island travel enquiry site
*In build · Next.js, Supabase, Resend, Cloudflare Turnstile, Vercel*
- **Problem:** travellers want meaningful island trips, but planning and trusting options takes time.
- **Users:** travellers (no account needed) and agency staff.
- **Product decisions:** 11 stories in version 1, 9 deliberately left for later (AI companion, map, mobile app, French). Up to three recommendations, each with a "why it fits" line and an "indicative only" note. Protection against double submissions. Staff sign in by email link, from an approved list only, and follow each enquiry through a status pipeline.
- **Outcome:** not live yet. The code is private; I'm happy to walk through it live.

### 6. Tutor booking app: a paid year-long programme
*In build · Next.js, Supabase, Stripe (test mode), Resend, Vercel*
- **Problem:** booking a tutor means back-and-forth messages to find a time, then a separate payment.
- **Product decisions:** one product (52 weekly lessons with one tutor) at one price, instant confirmation, a refund rule agreed before building, no double-booking, and times shown in each person's time zone.
- **Delivered so far:** product requirements, 18 user stories with acceptance checks, screen rules and design system, database design, and tested money, refund and time logic.
- **Outcome:** not live yet. [Code and documents](https://github.com/Anthomalone/ai-agency-tutor-booking)

## How I run a product
| Step | What I produce |
|---|---|
| Requirements | A product brief: problem, users, must-haves, what's out of scope, open questions |
| Backlog | Numbered stories, each with a test a non-technical person can run |
| Experience | Screen-by-screen rules, agreed before building |
| Delivery | A plan per feature, small steps, automatic checks that must pass |
| Assurance | A second AI model reviews every change; I check each finding against the brief |

## How I keep AI under control
- **People decide, AI drafts.** Plans are approved before building, and nothing goes live without my OK.
- **Rules in code, not in prompts.** Prices, dates and anything that matters are set by code the AI can't change.
- **Test the AI's behaviour.** I check for the known risks: instructions hidden in user messages, AI acting without approval, unchecked AI output, and personal data in logs.
- **Know the cost.** I track what each AI request costs against the value it creates.

## Skills
Product strategy and roadmap · product briefs, user stories, acceptance criteria · backlog prioritisation · release planning · UX collaboration · AI agents and voice assistants · AI-assisted building and review · stakeholder communication · French (native), English (fluent)
