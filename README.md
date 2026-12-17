# Voting App

A browser-local polling prototype built with React, TypeScript and Vite.

## Engineering overview

- `src/App.tsx` models issues, options, votes, comments and user-selected themes using TypeScript interfaces and React state.
- Local storage persists polls, vote selections, themes and comments between sessions.
- Users can create an issue, select an option and browse discussion comments.

## Local development

```bash
npm install
npm run dev
```

Open the URL printed by Vite.

```bash
npm run lint
npm run build
npm run preview
```

## Scope and next steps

There is no backend or authenticated identity provider. Local vote restrictions demonstrate UI behavior only and must not be treated as secure election controls. A shared data model, server-side vote validation and tests are natural next steps.
