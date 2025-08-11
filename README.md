# Agile Automation Hub

An intelligent, AI-powered assistant for Scrum Masters and agile teams designed to automate administrative tasks, reduce meeting time, and provide data-driven insights for better sprint planning and execution.

---

## The Problem

In modern software development, Scrum Masters and agile teams are often bogged down by:
- **Meeting Fatigue:** Daily stand-ups, retrospectives, and planning sessions consume a significant portion of the team's focused time.
- **Administrative Overhead:** Manually tracking metrics, preparing for reviews, and chasing status updates.
- **Lack of Proactive Insights:** It's often difficult to spot risks or unrealistic plans until it's too late.

The Agile Automation Hub is designed to solve these problems by making information asynchronous, automating repetitive tasks, and using AI to act as a strategic partner for the team.

---

## 📈 The Goal: Tangible Results

The Agile Automation Hub isn't just about features; it's about driving measurable improvements for your team. By automating the mundane and providing proactive insights, our goal is to help you achieve:

-   **80% Reduction in Daily Meeting Time:** By replacing the mandatory 15-minute stand-up with an asynchronous digest and an optional 5-minute huddle, a team of 8 reclaims over 100 person-minutes every single day.
-   **2-3 Hours Saved per Sprint:** The automated Sprint Review prep eliminates the manual work of creating presentations and release notes, freeing up the Product Owner and team members.
-   **15-20% Improvement in Sprint Predictability:** The AI Sanity Check helps teams avoid overcommitment, leading to a higher rate of achieving sprint goals and more reliable forecasting.
-   **Increased Focus Time:** By reducing interruptions from meetings and status requests, the team gets more deep-work time to solve complex problems.

---

## ✨ Key Features

This tool is more than just a task board. It's a proactive assistant powered by the Gemini API.

- **📊 Real-Time Dashboard:** A single pane of glass showing key sprint metrics like task completion and a live burn-down chart.
- **🤖 AI Risk Radar:** Proactively analyzes the sprint board and daily updates to identify potential risks (e.g., sprint overload, dependencies) before they become major impediments.
- ** Kanban Board:** A classic drag-and-drop task board for managing the sprint backlog.
- **🧠 AI Epic Breakdown:** Describe a high-level feature, and the AI will suggest smaller, manageable user stories with estimated story points.
- **⏱️ 5-Minute Huddle Digest:** Replaces the traditional daily stand-up. The AI analyzes asynchronous updates and generates a concise summary, identifying blockers and recommending a brief, optional huddle for only the people who need to sync.
- **❤️ Team Health & Capacity Planner:**
    - **Capacity Calculator:** Allows team members to log their availability for the upcoming sprint.
    - **AI Sprint Goal Sanity Check:** Analyzes team capacity and historical velocity to provide a data-driven risk assessment of your sprint plan.
- **📝 Automated Sprint Review Prep:** Automatically generates a business-friendly summary and draft release notes based on all completed work in the sprint, saving hours of prep time.

## 🚀 How to Use

This application is a single, self-contained HTML file.

1.  **Download:** Save the `index.html` file to your computer.
2.  **Open:** Open the file in any modern web browser (like Chrome, Firefox, or Edge).
3.  **Collaborate:** Share the link with your team. Since it uses a shared Firestore database, all changes will be reflected in real-time for everyone.

## 🛠️ Technology Stack

-   **Frontend:** HTML, Tailwind CSS, Chart.js
-   **Database:** Google Firestore (for real-time, persistent data storage)
-   **Authentication:** Firebase Authentication (for unique user identification)
-   **AI Engine:** Google Gemini API

## ⚙️ Setup for Self-Hosting

To run your own independent version of this tool, you will need to configure a few things in the `index.html` file:

1.  **Firebase Project:**
    -   Create a new project in the [Firebase Console](https://console.firebase.google.com/).
    -   Create a new **Firestore Database**.
    -   Enable anonymous authentication in the **Authentication** section.
    -   In your project settings, find your Firebase configuration object and paste it into the `firebaseConfig` variable in the script.

2.  **Gemini API Key:**
    -   Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).
    -   Paste your key into the `apiKey` variable in the script.

```html
<script type="module">
    // ...
    // --- CONFIGURATION ---
    const appId = 'your-unique-app-id'; // Set a unique ID for your project
    const firebaseConfig = { /* PASTE YOUR FIREBASE CONFIG HERE */ };
    const apiKey = "YOUR_GEMINI_API_KEY"; // PASTE YOUR API KEY HERE
    // ...
</script>
```

## 🤝 Contributing

This project is a proof-of-concept. Contributions and ideas are welcome! Some potential future features include:
-   Calculating and tracking historical velocity across multiple sprints.
-   Integrations with Slack or Microsoft Teams for notifications.
-   More advanced team health metrics (e.g., cycle time, lead time).
-   User-specific roles and permissions.

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
