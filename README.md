Flatmate — Find your people. Find your place. Feel at home.

Flatmate is an intelligent, privacy-first roommate, group-matching, and shared accommodation discovery web application designed for cities across India. Built as a responsive single-file application (index.html), it combines a deterministic weighted compatibility engine, multi-photo room galleries, role-based portals, mutual-consent phone sharing, and an allowlist-protected governance console.

Table of Contents

Key Features

Compatibility & Group Matching Engine

Roles, Portals & Access Control

Privacy & Safety Architecture

Project Structure

Running & Deploying

Testing & Verification Checklist

Limitations & Roadmap Notes

Key Features

1. Landing Page & Interactive Sandbox

Hero & Multi-Mode Search: Filter by Indian city (Hyderabad, Bengaluru, Mumbai, Pune, Delhi NCR, Chennai, Kolkata, Ahmedabad, Gurugram, Noida), monthly rent budget, move-in date, and discovery mode (Individual, Group, or Shared Rooms).

Live Compatibility Sandbox: Adjust city, monthly budget slider, food habit, and sleep rhythm in real time to observe score and breakdown recalculations.

10-Section Landing Flow: Covers how Flatmate works, compatible flatmate previews, individual vs. group matching explainers, popular cities, safety pillars, room previews, FAQ accordion, call-to-action banner, and multi-column footer.

2. Find Flatmates Directory & Side-by-Side Breakdown

Filter by city, maximum budget, occupation (Working Professional, Student), food habits, sleep schedule (Early Bird, Night Owl), and smoking preference.

Sort by Highest Compatibility, Lowest Monthly Budget, or Earliest Move-In Date, and toggle between Grid and List layouts.

Inspect category scores, matching habits, potential differences, and pre-move-in discussion prompts inside the profile comparison modal.

3. Roommate Groups (1-to-Group & Group-to-Group)

View group capacity, open slots, per-person budget, member tags, and Group Fit scores alongside the lowest member compatibility score so potential friction is surfaced transparently.

Create new roommate groups with city, locality, per-person budget, group size, and shared living notes.

4. Multi-Photo Shared Rooms & Video Walkthroughs

Switch room thumbnails directly on cards or open the full gallery modal with photo strip navigation and a Video Tour tab (supports YouTube links, .mp4 streams, or a motion walkthrough fallback when no video URL is supplied).

Filter rooms by city, furnishing (Fully Furnished, Semi-Furnished), and occupancy (Private Room, Twin Sharing).

5. Seeker Dashboard, 7-Step Onboarding & Secure Messaging

7-Step Preference Wizard: Walks users through occupation, city/locality, budget, food & cooking style, sleep & smoking habits, cleanliness standards, and hard non-negotiables (Smoke-Free and Vegetarian / Vegan Kitchen Only).

DPDP-Friendly Data Export: Export personal lifestyle preferences as a JSON file (flatmate-personal-preferences.json).

In-App Chat with Mutual Phone Consent: Message flatmates, groups, and hosts in-app with quick emoji reactions, safety reporting, and explicit mutual approval required before phone numbers are revealed.

Compatibility & Group Matching Engine

Individual compatibility is computed deterministically in computeCompatibility(candidate, customUser) using weighted category scores:

Dimension

Weight

Scoring Logic

Monthly Budget

25%

Scales down from 100 based on relative budget difference between user max budget and candidate budget (clamped between 45 and 100).

Location (City)

25%

96 when cities match, 65 otherwise.

Cleanliness

20%

98 when cleanliness standards match (High vs. Moderate), 74 otherwise.

Food & Kitchen

15%

96 for exact match, 84 for Vegetarian + Eggetarian overlap, 70 otherwise.

Sleep Lifestyle

15%

95 for matching Early Bird / Night Owl rhythm, 68 otherwise.

Hard Non-Negotiables: If hardNonSmoker is enabled and a candidate is not a Non-Smoker, or hardVegOnly is enabled and a candidate is neither Vegetarian nor Vegan, a conflict flag is raised and the total score is capped at 48.

Group Compatibility: computeGroupCompatibility(group) evaluates each group member against the user's preferences and combines the average with the lowest member score (55% average + 45% lowest score).

Roles, Portals & Access Control

Seeker (role: 'seeker'): Browse flatmates and groups, customize 7-step preferences, save profiles/rooms, send connection or room requests, export JSON preferences, and chat in-app.

Room Owner / Host (role: 'owner'): Access the Room Owner & Property Host Studio to publish new rooms with uploaded files or sample interior photos, review incoming tenant applications with compatibility badges, select or decline applicants, and message applicants directly.

Private Admin Console (role: 'admin'): Restricted strictly to the allowlisted administrator credentials (ALLOWED_ADMIN_EMAIL / ALLOWED_ADMIN_PHONE in index.html). Unauthorized identifiers are blocked with an error toast, and admin navigation/views remain hidden for non-admin sessions.

Privacy & Safety Architecture

Phone Number Masking: Contact numbers appear masked (+91 98XXX X4120) in chat until mutual consent is granted.

Approximate Locality Masking: Room listings display approximate areas/localities rather than exact door numbers or street addresses prior to approval.

Transparent Verification & Safety Resources: Verification badges indicate completed Email/Phone OTP checks rather than personal safety guarantees, paired with a dedicated Safety & Trust Center view and Indian helpline numbers (112, 1091, 1930).

Project Structure

.
├── index.html      # Complete single-file application (markup, Tailwind & custom CSS, state, matching & UI logic)
└── README.md       # Project documentation


Running & Deploying

No build step or package manager is required to run the application locally:

Clone or download the repository containing index.html.

Open index.html in any modern web browser, or serve the folder with a local static server:

npx serve .
# or
python3 -m http.server 8080


To deploy on GitHub Pages, push index.html to your repository's default branch, open Settings → Pages, select the branch and root (/) folder, and save.

Testing & Verification Checklist

Authentication & OTP Flow: Open the auth modal from Login, Get Started, or Room Owner / Host Portal, verify 18+ registration checks, and complete the 6-digit OTP step using preview code 739204.

Compatibility Sandbox & 7-Step Wizard: Change controls in the Interactive Sandbox or complete the 7-Step Onboarding modal and confirm scores and cards update immediately.

Room Gallery, Host Portal & Chat: Switch room photo thumbnails, open the Photos / Video Tour modal, submit a room request, test Select Tenant in the Owner Portal, and send messages in Secure Messages.

Admin Allowlist Guard: Attempt admin sign-in with a non-allowlisted email/phone to confirm access is denied, then test with the configured allowlisted admin identifier and OTP 739204.

Limitations & Roadmap Notes

Client-Side State Only: All listings, groups, messages, reports, and preferences currently live in browser memory (state, GROUPS_DB, ROOMS_DB) and reset on full page reload unless wired to a backend API/database.

Preview OTP Flow: The 6-digit OTP step uses a local browser preview code (739204) rather than a live SMS/email gateway."# Flatemate" 
