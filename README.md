![MyTube project banner](./readme-banner.svg)

![React](https://img.shields.io/badge/React-087EA4?style=for-the-badge&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Express](https://img.shields.io/badge/Express-374151?style=for-the-badge&logo=express&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-B45309?style=for-the-badge&logo=firebase&logoColor=white)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-B91C1C?style=for-the-badge)](https://koushik272.github.io/mytube/)

# MyTube

> A video discovery workspace with the tools to organize what you want to watch.

**[Open the live demo](https://koushik272.github.io/mytube/)** · React · TypeScript · Express · Firebase

## About the project

MyTube is a full-stack video browsing project focused on the everyday experience of finding, filtering and saving videos. It separates the client interface from the server and uses Firebase configuration for the data layer.

## Key features

- Search for videos by keyword.
- Explore categories and filter the catalog.
- Create and organize custom playlists.
- Keep a Watch Later queue for videos to revisit.

## Project structure

| Path | Purpose |
| --- | --- |
| `client/` | React application |
| `server/` | Express backend |
| `firebase.json` and `firestore.rules` | Firebase configuration and rules |
| `vercel.json` | Deployment configuration |

## Local development

Clone the repository and install each application's dependencies:

```bash
git clone https://github.com/koushik272/mytube.git
cd mytube
npm --prefix client install
npm --prefix server install
```

Run the client and backend in separate terminals from the repository root:

```bash
npm run dev
npm run dev:server
```

Configure any required Firebase and backend settings according to the environment used. Keep secrets outside source control. The repository's root build scripts are `npm run build:client` and `npm run build:server`.

## Project focus

Component-based UI, full-stack separation, video discovery, and organizing persisted data. MyTube is an independent educational project; use only videos and content you are authorized to access.
