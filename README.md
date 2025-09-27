
# 📊 Signalist - Real-Time Stock Tracker

Signalist is a modern, AI-powered stock market application built with Next.js, Shadcn, Better Auth, and Inngest. It allows users to track real-time stock prices, set personalized alerts, explore company insights, and manage watchlists. The admin dashboard enables managing stocks, publishing news, and monitoring user activity, while event-driven workflows power automated alerts, AI-driven daily digests, earnings notifications, and sentiment analysis.

---

## 🚀 Features

- **Real-Time Stock Dashboard**: Track live stock prices with interactive charts and historical data.
- **Watchlist & Alerts**: Create a personalized watchlist, set alert thresholds for price changes or volume spikes, and receive instant email notifications.
- **Company Insights**: Explore detailed financial data such as PE ratio, EPS, revenue, recent news, filings, analyst ratings, and sentiment scores.
- **AI-Powered Alerts & Summaries**: Generate personalized market summaries, daily digests, and earnings report notifications.
- **Admin Dashboard**: Manage stocks, publish news, and monitor user activity.
- **Event-Driven Workflows**: Automate processes like price updates, alert scheduling, automated reporting, and AI-driven insights using Inngest.

---

## ⚙️ Tech Stack

- **Frontend**: [Next.js](https://nextjs.org/), [Shadcn](https://github.com/shadcn/ui), [TailwindCSS](https://tailwindcss.com/), [TypeScript](https://www.typescriptlang.org/)
- **Backend**: [Node.js](https://nodejs.org/), [Express.js](https://expressjs.com/), [MongoDB](https://www.mongodb.com/)
- **Authentication**: [Better Auth](https://better-auth.com/)
- **Email Service**: [Nodemailer](https://nodemailer.com/)
- **Event-Driven Workflows**: [Inngest](https://www.inngest.com/)
- **Stock Market Data**: [Finnhub](https://finnhub.io/)

---

## 📸 Screenshots
<img width="1919" height="973" alt="Screenshot 2025-09-27 131626" src="https://github.com/user-attachments/assets/b0fbae8c-ade6-4f79-b594-ba70cbb06eae" />
<img width="1919" height="971" alt="Screenshot 2025-09-27 131643" src="https://github.com/user-attachments/assets/d1760a47-0336-4d73-af12-5aac1babd0dc" />



=<img width="1898" height="975" alt="Screenshot 2025-09-27 130858" src="https://github.com/user-attachments/assets/29d23b81-62a4-4a02-9769-f676bc115e63" />
<img width="1894" height="970" alt="Screenshot 2025-09-27 130847" src="https://github.com/user-attachments/assets/88338fe2-e42c-4a62-b156-934fab03291f" />
<img width="1919" height="971" alt="Screenshot 2025-09-27 130754" src="https://github.com/user-attachments/assets/cc9a8e4b-7c26-49aa-8c12-0fcebdb8e13e" />
<img width="1900" height="974" alt="Screenshot 2025-09-27 130739" src="https://github.com/user-attachments/assets/97d3dff4-914d-4296-88ca-4702fd00db3f" />
<img width="1893" height="974" alt="Screenshot 2025-09-27 130717" src="https://github.com/user-attachments/assets/064605f1-1c82-4a60-b08a-cd3e9a88b4fc" />


---

## 📦 Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Siddscell/Signalist.git
   cd Signalist


2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the root directory and add the following environment variables:

   ```env
   NODE_ENV='development'
   NEXT_PUBLIC_BASE_URL=http://localhost:3000

   # FINNHUB
   NEXT_PUBLIC_FINNHUB_API_KEY=your_finnhub_api_key
   FINNHUB_BASE_URL=https://finnhub.io/api/v1

   # MONGODB
   MONGODB_URI=your_mongodb_connection_string

   # BETTER AUTH
   BETTER_AUTH_SECRET=your_better_auth_secret
   BETTER_AUTH_URL=http://localhost:3000

   # GEMINI
   GEMINI_API_KEY=your_gemini_api_key

   # NODEMAILER
   NODEMAILER_EMAIL=your_nodemailer_email
   NODEMAILER_PASSWORD=your_nodemailer_password
   ```

   Replace the placeholder values with your actual credentials. You can obtain these by signing up at [MongoDB](https://www.mongodb.com/), [Gemini](https://www.gemini.com/), [Inngest](https://www.inngest.com/), and [Finnhub](https://finnhub.io/).

4. Run the development server:

   ```bash
   npm run dev
   npx inngest-cli@latest dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

---

## 📁 Project Structure

```
Signalist/
│
├── app/                  # Application logic and components
├── components/           # Reusable UI components
├── database/             # Database connection and models
├── hooks/                # Custom React hooks
├── lib/                  # Utility functions and libraries
├── middleware/           # API middleware
├── public/               # Static assets
├── scripts/              # Automation scripts
├── types/                # TypeScript types
├── .gitignore            # Git ignore file
├── package.json          # Project metadata and dependencies
└── README.md             # Project documentation
```

---

## 📚 Learn More

This project is part of a comprehensive tutorial available on the [JavaScript Mastery YouTube channel](https://www.youtube.com/javascriptmastery). Follow along to learn how to build projects like these step by step in a beginner-friendly manner.

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit your changes: `git commit -m "Add feature"`
4. Push to your branch: `git push origin feature-name`
5. Open a pull request

---

## 📄 License

This project is open-source and available under the MIT License.

---

## 📬 Contact

**Created by:** Siddscell
GitHub: [https://github.com/Siddscell](https://github.com/Siddscell)
Email: [siddhant@example.com](mailto:siddhant@example.com)

---

<footer align="center">
  <p>Made with ❤️ using Next.js, Shadcn, TailwindCSS, and Inngest</p>
  <p>© 2025 Signalist | All rights reserved</p>
</footer>
