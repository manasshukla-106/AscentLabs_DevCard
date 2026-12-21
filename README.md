# AscentLabs_DevCard

A sleek, live GitHub developer dashboard designed to give you instant insights into any GitHub user's profile, repository activity, and language preferences.

## Features
- **Real-time Data:** Fetches live profile data directly from the public GitHub API.
- **Developer Metrics:** View bio, repositories, followers, following, and total stars earned.
- **Top Repository Insights:** See a breakdown of the developer's most popular repositories.
- **Language Breakdown:** Interactive doughnut chart visualizing the language distribution across the developer's public repositories.
- **Recent Searches:** Handy persistent storage of your recent lookups for quick access.
- **Clean UI:** A modern, dark-themed dashboard built with performance and readability in mind.

## Technologies Used
- **Frontend:** Vanilla JavaScript, CSS, HTML
- **Charting:** [Chart.js](https://www.chartjs.org/) for the language breakdown visualization.
- **Backend:** Node.js (minimal built-in `http` server)
- **API:** [GitHub REST API](https://docs.github.com/en/rest)

## How to Run
1. Ensure you have [Node.js](https://nodejs.org/) installed on your machine.
2. Clone this repository to your local machine:
   ```bash
   git clone https://github.com/manasshukla-106/AscentLabs_DevCard.git
   cd AscentLabs_DevCard
   ```
3. Start the server:
   ```bash
   node server.js
   ```
4. Open your web browser and navigate to: `http://127.0.0.1:5555`

## Screenshot / Sample output

<img width="1808" height="668" alt="Screenshot 2026-12-21 160810" src="https://github.com/user-attachments/assets/337809b5-2d71-44b5-898e-e89d18f666b9" />
<img width="1807" height="732" alt="Screenshot 2026-12-21 160828" src="https://github.com/user-attachments/assets/fafa8850-0282-4234-8a79-15ddca914090" />
<img width="1812" height="718" alt="Screenshot 2026-12-21 160854" src="https://github.com/user-attachments/assets/96741fa6-a895-4d48-bbe0-c12b0b3e409d" />

## License
MIT – feel free to fork, improve, and share!
