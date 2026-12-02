# NFT Marketplace

A responsive NFT marketplace front end built with React during my Frontend Simplified internship. Static UI was turned into a data-driven app: every section loads from a REST API, shows skeleton loaders while it waits, and links through to author and item pages.

**Live demo:** https://makram-internship.vercel.app

![Screenshot of NFT Marketplace](./NFT-Marketplace.png)

## Features

- Home page with Hot Collections and New Items carousels (react-owl-carousel), Top Sellers, and Browse by Category
- Live countdown timers on items with an expiry date
- Explore page with "Load more" and sorting by price or likes
- Author pages and item detail pages from dynamic routes
- Skeleton loading states on every data-driven section
- Scroll animations with AOS

## Tech stack

React 17, React Router 6, Create React App (`react-scripts` 5), Axios, react-owl-carousel, AOS, Bootstrap-based template CSS.

Data comes from Cloud Functions endpoints at `https://us-central1-nft-cloud-functions.cloudfunctions.net/` (`hotCollections`, `newItems`, `topSellers`, `explore`, `authors`, `itemDetails`). No API key or environment variables are needed.

## Getting started

Requires Node.js 18+.

```bash
git clone https://github.com/findmakram/nft-marketplace.git
cd nft-marketplace
npm install
npm start
```

## Scripts

| Script | Description |
| --- | --- |
| `npm start` | Start the dev server at http://localhost:3000 |
| `npm test` | Run tests in watch mode |
| `npm run build` | Production build in `build/` |

## Project structure

```
src/pages/            Home, Explore, Author, ItemDetails
src/components/home/  Landing, HotCollections, NewItems, TopSellers, BrowseByCategory
src/components/explore/ Explore grid, filters and "Load more"
src/components/author/  Author item grid
src/components/UI/    CountdownTimer, Skeleton
src/css/              Template styles, fonts and colour schemes
```

Image credits are listed in `image-credits.txt`.

## Author

Makram Ibrahim: [findmak.com](https://www.findmak.com) · [GitHub](https://github.com/findmakram) · [LinkedIn](https://www.linkedin.com/in/mak-ibrahim/)
