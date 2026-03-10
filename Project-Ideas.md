# Project Ideas: From Fun to Mission Critical

Example projects you can build with Claude Code, ranging from work tools to fun personal apps. Each includes setup steps, sample CLAUDE.md content, and example prompts.

## How to Start Any Project

1. **Create a project folder** and `cd` into it
2. **Run `claude`** to start a session
3. **Describe what you want to build** in plain language
4. **Let Claude scaffold the project** (files, folders, dependencies)
5. **Run `/init`** to generate a CLAUDE.md so future sessions have full context
6. **Iterate**: ask Claude to add features, fix issues, write tests, deploy

> **Pro tip:** Before you start, create a brief CLAUDE.md describing the goal, tech stack, and any constraints. Even two paragraphs gives Claude a massive head start.

---

## Work Projects

### 1. Create a New Moodle Course

Generate an entire course structure with section content, descriptions, and activities using Moodle APIs.

```
mkdir moodle-course-creator && cd moodle-course-creator
claude
```

**Sample prompts:**

- "Create a PHP script for Moodle that generates a course called 'Introduction to Data Science' with 8 sections. Each section should have a descriptive title, a summary paragraph, and suggested activities. Use Moodle's `create_course()` and `course_update_section()` APIs."
- "Add a multiple choice quiz activity to Section 3 using Moodle's question bank API. Generate 10 questions about Python basics with 4 answer choices each."
- "Create a SCORM package uploader that takes a zip file and adds it as an activity to a specified section."

**What Claude builds:** A self contained PHP script with proper Moodle API calls, HTML formatted section content, quiz questions with flagged correct answers, and logic to handle both creating and updating courses.

---

### 2. Interactive Course Activities

Go beyond static content with drag and drop exercises, flashcards, and embedded JavaScript widgets that run inside Moodle pages.

```
mkdir moodle-activities && cd moodle-activities
claude
```

**Sample prompts:**

- "Create an interactive timeline activity for a World History course. Students should be able to drag events to the correct position on a timeline. Use vanilla JavaScript so it works inside a Moodle page label."
- "Build a flashcard widget that teachers can embed in any course section. It should read terms and definitions from a JSON array, show one side at a time, and let students flip and mark cards as 'learned' or 'review again'."
- "Create a peer discussion prompt generator that picks a random debate topic from a list and pairs it with a Socratic question. Add a button to generate a new prompt."

---

### 3. Self Serve Transcript Add On

A Moodle plugin that lets students download or view their own transcript: courses completed, grades, certificates earned, and enrollment history.

```
mkdir moodle-transcript && cd moodle-transcript
claude
```

**Sample CLAUDE.md:**

```
# Moodle Transcript Plugin

## Goal
Local plugin (local_transcript) that gives students a
"My Transcript" page showing all completed courses,
final grades, and certificate links.

## Requirements
- Works on Moodle 4.5+
- Uses Moodle completion API and gradebook API
- PDF export option (using TCPDF, bundled with Moodle)
- Respects Moodle capabilities (students see own data only)
- Clean, printable HTML view as well as PDF
```

**Sample prompts:**

- "Scaffold a Moodle local plugin called local_transcript. Include version.php, db/access.php with a view capability, lang/en strings, and a main page that lists all courses the current user has completed with their final grade."
- "Add a PDF export button that generates a formatted transcript using Moodle's built in TCPDF library. Include the student's name, the institution name from site settings, each course with completion date and grade, and a generation timestamp."
- "Add a verification hash to each transcript so someone receiving it can verify authenticity by visiting a URL."

---

### 4. Florida Outreach Marketing Tool

A campaign tool to share Saylor's free degree programs (degrees.saylor.org) with Florida residents through social media ads, email campaigns, and community outreach.

```
mkdir saylor-florida-campaign && cd saylor-florida-campaign
claude
```

**Sample CLAUDE.md:**

```
# Saylor Florida Outreach Campaign

## Goal
Marketing campaign targeting Florida residents to promote
free, accredited degree programs at degrees.saylor.org.

## Target Audience
- Adults 22 to 55 in Florida
- Career changers, working professionals, parents
- Community college students looking to transfer
- Veterans and military families (FL has large bases)
- People searching for affordable/free college options

## Channels
- Facebook/Instagram ads (geo-targeted to FL)
- Google Search ads (keywords: free degree Florida, etc.)
- Reddit (r/florida, r/college, r/careerguidance)
- LinkedIn (career changers, workforce development)
- Email outreach to FL workforce development boards
- Community partnerships (libraries, workforce centers)

## Key Messages
- Fully accredited, tuition free degree programs
- Study at your own pace, 100% online
- Transfer credits from community college
- No application fees, no hidden costs
```

**Sample prompts:**

- "Create a Florida specific landing page (HTML/CSS) for degrees.saylor.org that highlights the value proposition for Florida residents. Include a hero section, three benefit cards, testimonial placeholders, a program catalog section, and a clear CTA. Mobile responsive."
- "Generate 10 Facebook ad variations targeting Florida adults 22 to 45. Each ad should have a headline (under 40 characters), body text (under 125 characters), and a call to action. Focus on themes: career advancement, zero tuition, flexibility, and accreditation."
- "Create a Google Ads keyword strategy for Florida. Include 50 keywords organized by intent (informational, comparison, ready to enroll). Add negative keywords and suggested bid strategy notes."
- "Build a campaign analytics dashboard in HTML/JS that tracks: landing page visits, ad click through rates, enrollment starts by source, and cost per enrollment. Use Chart.js for visualizations."
- "Draft 5 email templates for outreach to Florida workforce development boards and community organizations."
- "Create social media content calendar for 30 days of posts across Facebook, Instagram, LinkedIn, and Reddit."

---

## Fun Projects

### 5. Personal Recipe Manager

A single page web app to organize recipes, scale ingredients, and generate shopping lists.

```
mkdir my-recipes && cd my-recipes && claude

"Build a single page recipe manager using HTML, CSS, and
vanilla JavaScript. Features: add recipes with ingredients
and steps, search by name or ingredient, scale servings
up or down (adjusts all quantities), generate a combined
shopping list from selected recipes, and save everything
to localStorage so it persists. Make it look good on mobile."
```

---

### 6. Family Movie Night Picker

End the "what should we watch" debate forever.

```
mkdir movie-picker && cd movie-picker && claude

"Build a fun 'Movie Night Picker' web app. Each family
member enters their mood (adventurous, cozy, funny, scary,
mind-bending) and the app finds the intersection. It should
have a spinning wheel animation for the final pick, a
'veto' button (limited to one per person), and a history
of past movie nights. Use the free OMDB API for movie data.
Make it colorful, playful, and mobile friendly."
```

---

### 7. Workout Generator

A personalized workout builder that adapts to your equipment, time, and fitness level.

```
mkdir workout-gen && cd workout-gen && claude

"Create a workout generator web app. Users select: available
equipment (bodyweight, dumbbells, barbell, resistance bands),
time available (15/30/45/60 minutes), target area (full body,
upper, lower, core, cardio), and fitness level (beginner,
intermediate, advanced). Generate a structured workout with
sets, reps, and rest times. Include a built in timer with
audio cues. Save workout history with personal records."
```

---

## What Makes These Projects Work Well with Claude Code

- **Clear goal:** Each project starts with a specific, describable outcome
- **Iterative building:** Start simple, then add features one prompt at a time
- **Real context via CLAUDE.md:** The more you describe your constraints and goals upfront, the better the results
- **Testable output:** You can see the results immediately (open the HTML file, run the script, check the Moodle course)

> **Remember:** Claude Code is most powerful when you treat it as a collaborator, not a vending machine. Describe the "why" behind what you want, review what it produces, and iterate. The best projects come from a conversation, not a single prompt.
