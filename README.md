# Om Maurya — Developer Portfolio

A personal developer portfolio built with Next.js, TypeScript and React. It combines project presentation, animated UI elements, a 3D visual layer, Firebase-backed content and a contact workflow.

**Live portfolio:** https://om-portfolio-lemon.vercel.app  
**Repository:** https://github.com/ommaurya2580-beep/om-portfolio

## Technology Stack
- Next.js 16.1.6
- React 19
- TypeScript
- Tailwind CSS 4
- Three.js and React Three Fiber
- React Three Drei
- GSAP and Framer Motion
- Lenis
- Firebase client SDK and Firebase Admin SDK
- EmailJS
- next-themes

Versions are based on the dependencies declared in the current `package.json`.

## Features and Structure
The repository includes:
- Next.js App Router application.
- Reusable page sections and UI components.
- Three.js / React Three Fiber components for 3D visuals.
- Firebase initialisation and Firestore helper modules.
- Theme support and animation libraries.
- EmailJS-based contact integration.
- Admin upload-related routes/components.

Review server-side authentication and authorisation before exposing administrative functionality publicly.

## Project Structure
```text
om-portfolio/
├── app/                 # Next.js routes and layouts
├── components/          # Page sections, UI and 3D components
├── lib/                 # Firebase and Firestore helpers
├── scripts/             # Project utility scripts
├── firestore.rules      # Firestore access rules
├── next.config.ts
├── package.json
└── README.md
```

## Getting Started
```bash
git clone https://github.com/ommaurya2580-beep/om-portfolio.git
cd om-portfolio
npm install
npm run dev
```
Open the local URL printed by Next.js (usually `http://localhost:3000`).

## Production Build
```bash
npm run build
npm run start
```

## Environment and Security
- Create a local `.env.local` file with the variable names expected by the application.
- Never commit real environment files, service-account credentials or admin secrets.
- Keep Firebase Admin SDK credentials server-side only.
- Review Firestore rules before changing public read/write access.
- Protect admin routes with server-side authorisation; hiding a UI route is not access control.
- Rotate any credential that has previously been committed.

## Future Improvements
- [ ] Add screenshots of the current portfolio.
- [ ] Document environment variable names in a safe `.env.example`.
- [ ] Add tests for admin upload authorisation and content loading.
- [ ] Document deployment and Firebase setup.
- [ ] Add accessibility and performance notes.

## Author
**Om Maurya** · [GitHub](https://github.com/ommaurya2580-beep) · [LinkedIn](https://linkedin.com/in/om-maurya-dev)
