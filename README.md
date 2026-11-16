# Wastopia

**A blockchain-backed waste-to-energy platform concept** for making waste collection and energy recovery transparent, rewarded and accountable. Best Emerging Team in the Blockchain category at **UIU CSE FEST 2025**.

**[project-wastopia.vercel.app](https://project-wastopia.vercel.app)**

> **Status:** the website presenting the concept is built. The blockchain layer (Hyperledger Fabric or Besu) and the user dashboard for tracking waste are planned (see the roadmap). The site does not process real waste data.

## The idea

Waste management loses trust at every handover: nobody can verify that collected waste reached a recycler or a power plant, communities have no reason to sort their waste, and authorities lack a reliable picture of the whole chain. Wastopia proposes one shared, tamper-evident record of that chain, with incentives for the people who take part.

| Pillar | What it would do |
|---|---|
| **Transparent tracking** | Record each stage of collection and energy generation on a shared ledger |
| **Waste-to-energy dashboard** | Show waste streams and how efficiently they convert to energy |
| **Community incentives** | Reward recycling and awareness programmes |
| **Government collaboration** | A framework for policy integration and monitoring |
| **Impact analytics** | Track environmental and sustainability results |

## Built with

Next.js (App Router) · TypeScript · Tailwind CSS · Framer Motion · deployed on Vercel.

## Run it locally

```bash
git clone https://github.com/SpicyFalcon619/Project-Wastopia.git
cd Project-Wastopia
npm install
npm run dev      # http://localhost:3000
```

`npm run build && npm start` runs the production build.

## Roadmap

- [ ] Blockchain module (Hyperledger Fabric or Besu)
- [ ] User dashboard for tracking waste
- [ ] Tools for government and NGO partners
- [ ] ML-based analytics
- [ ] Scaling and a token-based incentive system

## Project structure

```text
src/app/          pages (App Router)
src/components/   reusable UI components
public/           images and icons
```

## Author

A team project from United International University, presented at UIU CSE FEST 2025. Repository maintained by Ahmad Maruf Hossain ([@SpicyFalcon619](https://github.com/SpicyFalcon619)); portfolio at [spicyfalcon619.github.io](https://spicyfalcon619.github.io).
