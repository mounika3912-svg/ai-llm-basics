# Create YouTube Script Prompts

## What I Did
I created and compared **three prompt versions** (V1 Basic, V2 Structured, V3 Paced & Visual-Cue Driven) to generate a short YouTube video script from the same input topic using a free AI tool, without including any private or personal data.

## Shared Input Topic (No Personal Data)
- **Topic:** How REST APIs work explained with a simple restaurant analogy
- **Target Length:** ~60 seconds (around 130–160 spoken words)
- **Audience:** Beginners learning web development
- **Goal:** Keep viewers engaged from the first 5 seconds with clear visual cues and spoken narration

---

## Prompt Versions & Outputs

### Version 1: Basic Prompt (Before)

**Exact Prompt:**
> Write a short YouTube script explaining how REST APIs work for beginners.

**Output:**
> Hello guys, welcome back to my channel! Today we are going to learn about REST APIs. A REST API stands for Representational State Transfer Application Programming Interface. It allows a client and a server to communicate over HTTP using methods like GET, POST, PUT, and DELETE. When you open an app, it sends a request to the server and gets data back, usually in JSON format. If you liked this video, please like, share, and subscribe!

---

### Version 2: Structured Prompt

**Exact Prompt:**
> Act as a tech YouTuber. Write a 60-second YouTube Shorts script explaining REST APIs to beginners using a restaurant waiter analogy. Include a strong 5-second hook, a clear explanation of GET and POST, and a quick wrap-up. Keep the spoken words between 130 and 160 words and skip slow channel intros.

**Output:**
> Ever wondered how your weather app gets live updates in half a second? It uses a REST API—and it works just like ordering food at a restaurant.
>
> Imagine you are the customer, and the kitchen is the server where all the data lives. You cannot just walk into the kitchen and grab ingredients yourself. Instead, you tell the waiter what you want. That waiter is the REST API.
>
> When you ask for the menu or your food, that is a GET request—you are fetching data. When you place a new order, that is a POST request—you are sending new data to the server. The kitchen prepares it, and the waiter brings back the response, usually packaged neatly as JSON.
>
> Simple, fast, and organized. Next time an app loads your feed, remember there is a digital waiter running behind the scenes!

---

### Version 3: Paced & Visual-Cue Driven Prompt (After / Best)

**Exact Prompt:**
> You are a beginner-friendly coding educator scripting a 60-second YouTube video.
> Topic: How REST APIs work using a restaurant waiter analogy.
> Constraints:
> - Spoken narration strictly 130–160 words (~1 minute pacing)
> - No "Hey guys, welcome back" intro
> - Format as a two-column or bracketed script with `[VISUAL]` cues alongside `[VOICEOVER]`
> - Structure: 0–5s pattern-interrupt hook, 5–25s analogy setup, 25–45s GET vs POST example, 45–60s memorable takeaway + comment prompt
> - Tone: conversational, energetic, crystal clear, zero personal data.

**Output:**
> **[0:00–0:05]**
> **[VISUAL]:** Split screen: phone loading a food app on left, restaurant kitchen on right.
> **[VOICEOVER]:** You use REST APIs a hundred times a day—and they work exactly like a restaurant waiter.
>
> **[0:05–0:25]**
> **[VISUAL]:** Simple diagram showing Client (Table) <-> API (Waiter) <-> Server (Kitchen).
> **[VOICEOVER]:** Think of your phone app as a customer sitting at a table, and the database as the kitchen. Apps are not allowed to walk straight into the kitchen for security reasons. So they rely on a messenger—the API—to carry requests back and forth.
>
> **[0:25–0:45]**
> **[VISUAL]:** Pop-up labels: `GET = Fetch menu` and `POST = Send order`.
> **[VOICEOVER]:** When your app asks to view your profile, it sends a GET request—just like asking for the menu. When you submit a form or upload a photo, it sends a POST request—handing a new order to the kitchen.
>
> **[0:45–0:60]**
> **[VISUAL]:** JSON response box sliding onto phone screen.
> **[VOICEOVER]:** The server processes it and sends back a clean JSON response. Which tech concept should we break down in 60 seconds next?

---

## Comparison: What Changed and Why

| Version | Key Change | What Worked | Limitation |
| :--- | :--- | :--- | :--- |
| **V1 (Basic)** | Single generic request with no length or format constraints | Fast output | Wastes the first seconds on a generic intro, lacks analogy, and reads like a textbook |
| **V2 (Structured)** | Added persona, restaurant analogy, 130–160 word limit, and removed slow intro | Engaging hook and clear explanation within 1-minute speaking pace | Gives only plain text without visual direction for filming or editing |
| **V3 (Paced & Visual-Cue Driven)** | Added timestamped structure, `[VISUAL]` + `[VOICEOVER]` cues, and strict word count | Ready to record immediately; balances spoken pacing with on-screen visuals | Slightly longer prompt setup, though much less editing work afterward |

### What Worked Best and Why
**Version 3** worked best because separating `[VISUAL]` cues from `[VOICEOVER]` narration—while enforcing a **130–160 word budget** and **timestamped beats**—turned a generic explanation into a practical, film-ready 1-minute script.

---

## How to See It
1. Open the GitHub repository link in an **Incognito / Private** browser window.
2. Navigate to the `youtube-script-prompts/` folder.
3. Open `README.md` to view all exact prompts, outputs, comparison table, and notes.

---

## What I Learned
- Constraining spoken word count (130–160 words per minute) prevents AI from writing scripts that run way over time.
- Asking for `[VISUAL]` cues alongside `[VOICEOVER]` forces the AI to think in scenes instead of walls of text.
- Cutting generic intros ("Welcome back to my channel") immediately makes the first 5 seconds stronger.
-
