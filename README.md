![Better Bite Orlando web and mobile application mockup on a laptop and phone](assets/banner.png)

# Better Bite Orlando

**Kenji A. Nakanishi · Frontend & Mobile Developer**  
Valencia College · Software Development Capstone (CEN 4910C) · Fall 2026

How do you find a food pantry you can reach by bus? Better Bite Orlando lets residents search by ZIP code, compare nearby locations on a map, and get directions. The team’s web application also helps people find restaurants and recipes that fit their dietary preferences.

I worked on the web frontend and built a React Native companion that connects to the team's API. My focus was making it easy to go from a search result to a place someone could visit and find again later.

[Project website](https://betterbiteorlando.com/) · [Team repository](https://github.com/FatimaHarrison/Better-Bite-Orlando) · [Mobile branch](https://github.com/FatimaHarrison/Better-Bite-Orlando/tree/feature/mobile-react-native/mobile)

**Original screenshots** · [Desktop homepage](assets/web-home.png) · [Mobile homepage](assets/mobile-home.jpg) · [Saved restaurants](assets/mobile-favorites.jpg)

## A three-mile search on mobile

| 1. Set the radius | 2. Compare locations | 3. Plan the trip | 4. Return later |
|:---:|:---:|:---:|:---:|
| ![Grocery search with ZIP code 32837 and a three-mile radius](assets/grocery-filters.jpg) | ![Map with purple pantry markers, green grocery markers and a list of results](assets/grocery-map.jpg) | ![Greeneway Food Pantry details with driving, bus and walking directions](assets/grocery-details.jpg) | ![Greeneway Food Pantry saved in the Groceries tab of Favorites](assets/favorites.jpg) |

The map uses purple markers for food pantries. Opening Greeneway Food Pantry shows the distance and travel options. In this example, the listing has no opening hours, so the app says they’re unavailable and offers a website link.

## What I built

| Area | My contribution |
| --- | --- |
| Web search | Added a grocery search radius, fixed restaurant dietary filters, and connected map popups to full location details. |
| Accounts and favorites | Integrated profile and dietary preference updates. Built shared web favorite buttons so the same item shows a consistent saved state across views. |
| Mobile | Built search, location details, and favorites screens in React Native and TypeScript. Integrated mobile sign-in through the same API authentication flow as the web application. |
| Accessibility | Updated shared colors, button states, and visible keyboard focus across 11 stylesheets. Reviewed automated contrast results with Lighthouse. |

## From beta feedback to a simpler map search

During beta testing, the restaurant and grocery pages displayed hours and directions differently. I standardized how both pages display midnight, aligned distance and direction controls, and added **View Full Details** to grocery map popups. Someone exploring the map could now open a location directly without searching for its card in the list.

[Restaurant beta fixes #109](https://github.com/FatimaHarrison/Better-Bite-Orlando/pull/109) · [Location details #134](https://github.com/FatimaHarrison/Better-Bite-Orlando/pull/134)

## How we coordinated the release

**Beta testing — Kenji A. Nakanishi**  
I coordinated task assignments in Excel and created a shared Google Docs template for our meeting notes. After each meeting, we updated the document with progress and next steps. Team members could check the spreadsheet for their assignments and the notes for what had changed.

**Final release — Kelly**  
Kelly coordinated the final release through GitHub Issues. She assigned each remaining task to a team member and tracked its progress through completion.

## Testing and follow-up

I tested sign-in, location searches, and favorites on an Android phone with Expo Go. On the web, I reviewed **19 pages** in a Lighthouse contrast audit. Sixteen passed the automated contrast checks, two needed further work, and one required a signed-in session. The next step is to retest those three pages and check keyboard navigation manually.

[Accessibility review #142](https://github.com/FatimaHarrison/Better-Bite-Orlando/pull/142) · [Shared favorites #144](https://github.com/FatimaHarrison/Better-Bite-Orlando/pull/144)

## System architecture

The website and mobile app use the same Express API. The arrows show the direction of requests for the features below.

![Web and mobile clients call the Node.js and Express API, which accesses MySQL through Prisma, Geoapify for places, Feeding America for food pantries, and Spoonacular for recipes.](assets/architecture.svg)

**From search to favorites.** When someone searches by ZIP code, the app sends the ZIP code, category, and radius to `GET /places/groceries`. The backend uses Geoapify for geocoding, grocery stores, and farmers markets. When the search includes food pantries, it also queries **Feeding America** and converts the listings into the same format as the other results. When a signed-in user saves a result, `POST /favorites` writes it to MySQL through Prisma. The Favorites screen uses `GET /favorites` to retrieve saved items without repeating the search.

## Technology stack

![JavaScript](assets/javascript.svg) ![TypeScript](assets/typescript.svg) ![React Native](assets/react-native.svg) ![Expo](assets/expo.svg) ![Node.js](assets/nodejs.svg) ![Express](assets/express.svg) ![Prisma](assets/prisma.svg) ![MySQL](assets/mysql.svg)

- **Web** — JavaScript, HTML, CSS, Bootstrap
- **Mobile companion** — React Native, TypeScript, Expo, Expo Router
- **Shared backend** — Node.js, Express, Prisma, MySQL

## Team and acknowledgments

Ten of us built Better Bite Orlando together at Valencia College. These are some of the ways each person contributed.

| Team member | Contributions |
| --- | --- |
| Alaa | Database implementation and documentation |
| Alondra | Early project coordination, UX design and Figma prototypes that guided the mobile app |
| Aram | API research and integration |
| Fatima | Early project coordination, documentation, and web page development |
| Gerald | Web frontend development |
| Kelly | Quality tester, deployment support, and final release coordination through GitHub Issues |
| Kenji A. Nakanishi | Web frontend, mobile development, API integration, and beta coordination |
| Laura | Web frontend development |
| Marla | Research, project coordination, and web page development |
| Zekia | API development and integration |

### Special thanks

**Kelly** was one of the main contributors to Better Bite Orlando. I especially appreciated how she carried our beta planning into the final release. By tracking assignments alongside the code in GitHub, she made it easy for everyone to see which fixes still needed attention and who was working on them.

Thank you to **Dr. Waluskis** for guiding our team and providing feedback throughout the capstone.

## Project notes

This case study covers my contributions to the Valencia College team project. The website is the team's documented production release. The mobile screenshots come from the [companion app’s user guide](https://github.com/FatimaHarrison/Better-Bite-Orlando/tree/feature/mobile-react-native/mobile/assets/resource-pages/mobile-guide). Source links may require repository access.
