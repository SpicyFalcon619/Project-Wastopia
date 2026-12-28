<p align="center"><img src="src/app/icon.png" alt="Site icon" width="88"></p>

<h1 align="center">Wastopia</h1>

<p align="center">
  <b>Waste you can follow, from the bin to the power plant.</b><br>
  A concept for a blockchain and IoT platform that makes waste management transparent and rewards the people who take part.
</p>

<p align="center">
  <img alt="Status: concept" src="https://img.shields.io/badge/status-concept-b45309">
  <img alt="Next.js" src="https://img.shields.io/badge/website-Next.js-000000?logo=nextdotjs&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="Hosted on Vercel" src="https://img.shields.io/badge/hosted%20on-Vercel-000000?logo=vercel&logoColor=white">
</p>

<p align="center">
  <a href="https://project-wastopia.vercel.app"><b>Open the site</b></a> ·
  <a href="public/assets/Team%20Se7en_Whitepaper.pdf">Whitepaper (PDF)</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

![The website presenting the Wastopia concept](docs/site.jpg)

---

> **What exists today:** the whitepaper and this website. The blockchain layer, the dashboard and the token are designs, not working software. The site handles no real waste data.

**Best Emerging Team, Blockchain category, UIU CSE FEST 2025.**

## Contents

- [The problem](#the-problem)
- [The proposal](#the-proposal)
- [How it would work](#how-it-would-work)
- [Roadmap](#roadmap)
- [Run the website](#run-the-website)
- [Project structure](#project-structure)
- [Team](#team)

---

## The problem

Waste management loses trust at every handover. Nobody can check that collected waste reached a recycler or a power plant, communities have little reason to sort it, and authorities have no reliable picture of the whole chain.

## The proposal

One shared record of that chain that is hard to alter, with rewards for the people who take part.

| Part | What it would do |
|---|---|
| **Tracking** | Record every stage of collection, processing and energy generation |
| **Waste-to-energy dashboard** | Show waste streams and how well they turn into energy |
| **WastoCoin** | Reward proper disposal with tokens |
| **Public oversight** | Give authorities a shared view for policy and monitoring |
| **Impact figures** | Track environmental results over time |

## How it would work

```mermaid
flowchart LR
    H[Homes and<br/>campuses] -->|sorted waste| C[Collection]
    C --> P[Recycler or<br/>power plant]
    P --> E[Energy and<br/>materials]
    H -.->|record| L[(Shared ledger<br/>Hyperledger Fabric and Besu)]
    C -.->|record| L
    P -.->|record| L
    E -.->|record| L
    L -->|reward| H
    L -->|reports| A[Authorities]
```

This is the planned design. The [whitepaper](public/assets/Team%20Se7en_Whitepaper.pdf) has the details.

## Roadmap

- [x] Whitepaper
- [x] Website presenting the concept
- [ ] Blockchain module (Hyperledger Fabric and Besu)
- [ ] User dashboard for tracking waste
- [ ] Tools for government and NGO partners
- [ ] Analytics with machine learning
- [ ] Token-based incentives at a larger scale

## Run the website

```bash
git clone https://github.com/SpicyFalcon619/Project-Wastopia.git
cd Project-Wastopia
npm install
npm run dev      # http://localhost:3000
```

`npm run build && npm start` runs the production build. It is a Next.js site in TypeScript with plain CSS.

## Project structure

```text
src/app/          the page and its styles
src/components/   interface parts
public/assets/    images and the whitepaper
docs/             the picture on this page
```

## Team

**Team Se7en**, United International University. Whitepaper by Najib Hossain Nahin, Sadia Noman Tonni, Mohammad Mahadi Hasan and Ahmad Maruf Hossain.

Repository maintained by Ahmad Maruf Hossain ([@SpicyFalcon619](https://github.com/SpicyFalcon619)).
