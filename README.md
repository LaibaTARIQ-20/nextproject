# Name Prediction App

A modern Next.js application that predicts age, gender, and nationality based on a person's name using public APIs. This interactive web app provides instant predictions with a clean and responsive user interface.

## 📋 Table of Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Installation](#installation)
- [Usage](#usage)
- [APIs Used](#apis-used)
- [Project Structure](#project-structure)
- [Learn More](#learn-more)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

- **Name-based Predictions**: Enter any name to get instant predictions
- **Age Prediction**: Estimates the likely age based on the name
- **Gender Prediction**: Predicts the gender associated with the name
- **Nationality Prediction**: Determines the most likely nationality/country of origin
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Modern UI**: Clean interface built with Tailwind CSS
- **Fast Performance**: Built with Next.js 13 for optimal speed
- **TypeScript**: Fully typed for better development experience

## 📸 Screenshots

### Home Page
*[Add screenshot of the home page here]*

![Home Page](path/to/homepage-screenshot.png)

### Prediction Results
*[Add screenshot of the prediction results page here]*

![Prediction Results](path/to/results-screenshot.png)

## 🛠️ Technologies Used

- **[Next.js 13](https://nextjs.org/)** - React framework for production
- **[React 18](https://reactjs.org/)** - JavaScript library for building user interfaces
- **[TypeScript](https://www.typescriptlang.org/)** - Typed superset of JavaScript
- **[Tailwind CSS](https://tailwindcss.com/)** - Utility-first CSS framework
- **[ESLint](https://eslint.org/)** - Code linting and formatting

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:
- Node.js 16.x or higher
- npm, yarn, or pnpm

### Installation

1. Clone the repository:
```bash
git clone https://github.com/LaibaTARIQ-20/nextproject.git
cd nextproject
```

2. Install dependencies:
```bash
npm install
# or
yarn install
# or
pnpm install
```

3. Run the development server:
```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## 📖 Usage

1. **Enter a Name**: On the home page, type any name in the input field
2. **Submit**: Click the "Submit" button or press Enter
3. **View Results**: The app will display predictions for:
   - Estimated age
   - Predicted gender
   - Most likely nationality

The predictions are generated in real-time using public APIs.

## 🔌 APIs Used

This project uses the following free public APIs:

- **[Agify.io](https://agify.io/)** - Predicts age based on a name
- **[Genderize.io](https://genderize.io/)** - Predicts gender based on a name
- **[Nationalize.io](https://nationalize.io/)** - Predicts nationality based on a name

All APIs are free to use with rate limits. No API keys required for basic usage.

## 📁 Project Structure

```
nextproject/
├── public/              # Static files
├── src/
│   └── app/
│       ├── globals.css  # Global styles
│       ├── layout.tsx   # Root layout component
│       ├── page.tsx     # Home page (name input form)
│       └── prediction/
│           └── [name]/
│               ├── page.tsx    # Prediction results page
│               ├── loading.tsx # Loading state
│               └── error.tsx   # Error handling
├── .eslintrc.json       # ESLint configuration
├── next.config.js       # Next.js configuration
├── package.json         # Project dependencies
├── tailwind.config.js   # Tailwind CSS configuration
└── tsconfig.json        # TypeScript configuration
```

## 📚 Learn More

To learn more about the technologies used in this project:

- [Next.js Documentation](https://nextjs.org/docs) - Learn about Next.js features and API
- [Next.js Tutorial](https://nextjs.org/learn) - Interactive Next.js tutorial
- [React Documentation](https://react.dev/) - Learn React
- [Tailwind CSS Documentation](https://tailwindcss.com/docs) - Learn Tailwind CSS
- [TypeScript Documentation](https://www.typescriptlang.org/docs/) - Learn TypeScript

## 🚢 Deployment

### Deploy on Vercel (Recommended)

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme):

1. Push your code to GitHub
2. Import your repository to Vercel
3. Vercel will automatically detect Next.js and configure the build
4. Your app will be deployed with a live URL

Check out the [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.

### Other Deployment Options

- **Netlify**: [Deploy to Netlify](https://www.netlify.com/)
- **AWS Amplify**: [Deploy to AWS](https://aws.amazon.com/amplify/)
- **Docker**: Build and deploy using Docker containers

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

Made with ❤️ using Next.js
