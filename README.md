# Tok Data

Tok Data is a small React project that shows a trending poll generated from Papua New Guinea news (Google News RSS) and a sidebar of latest PNG news. The app includes hooks for fetching news and managing polls, unit tests for those hooks, and a Tailwind/Framer Motion powered UI.

## Features
- Fetch latest PNG news from Google News RSS (via rss2json)
- Auto-generate a trending poll from top news item
- Poll voting with localStorage persistence
- Custom React hooks: useNews and usePolls
- Unit tests for hooks (Jest + @testing-library/react-hooks)

## Local setup
1. Clone the repository:
   git clone https://github.com/jactune-byte/Tok-Data.git
2. Install dependencies:
   npm install
   or
   yarn install

## Available scripts
- npm run dev / yarn dev — start the development server (Next.js/Vite/CRA depending on project)
- npm run build / yarn build — build for production
- npm run test / yarn test — run unit tests with Jest

## Testing
This repo includes unit tests for the custom hooks under src/hooks/__tests__.
To run tests locally:

1. Ensure dev dependencies are installed (jest, @testing-library/react, @testing-library/react-hooks, babel-jest or appropriate transformer)
2. Add or confirm a test script in package.json:
   "test": "jest --watchAll=false"
3. Run:
   npm test

Notes: If the project is a Next.js app, follow Next.js Jest setup docs. If using Vite, adapt jest/vitest configuration accordingly.

## Hooks
- src/hooks/useNews.js — fetches RSS -> rss2json, provides news, loading, error, refresh
- src/hooks/usePolls.js — manages polls state, voting, persistence and reset

## Tests
- src/hooks/__tests__/useNews.test.js
- src/hooks/__tests__/usePolls.test.js

## Deploy
Recommended platforms:
- Vercel (recommended for Next.js)
- Netlify (static builds)

To deploy on Vercel:
1. Connect your GitHub account and import this repo.
2. Vercel auto-detects Next.js/React projects and sets build commands.
3. Deploy.

## Contributing
Contributions are welcome. Create a branch for your changes and open a PR.

## License
MIT
