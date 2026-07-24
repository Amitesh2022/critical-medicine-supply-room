# Critical Medicine Supply Room

## One-sentence benefit

Critical Medicine Supply Room helps health organisations coordinate shortages and protect access to essential medicines.

## Live demo

[Watch the verified product walkthrough](docs/demo.webm).

## Screenshots

![Critical Medicine Supply Room overview](docs/screenshot.png)

## Main features

- See medicine supply cases and their current stage.
- Search by medicine, responsible team or status.
- Add a new shortage or supply case.
- Move work from draft through review to an agreed action.
- Highlight high-priority shortages.
- Open a separate page explaining the service.

## Technology used

React powers the browser application. Java and Spring Boot provide the shared medicine-supply service.

## Installation instructions

Install Java 21 or newer, Maven, Node.js and npm. Run `cd backend && mvn spring-boot:run`. In another terminal run `npm ci && npm run dev`, then open the local address shown on screen.

## Commercial licensing/contact

This portfolio demonstration is not offered under an open-source licence. Contact Amitesh2022 through GitHub to discuss business use or a commercial licence.

## Business problem and users

Medicine shortages can affect hospitals across several regions and countries. This product is useful for pharmacy networks, procurement teams, health authorities and supply coordinators.

## Key workflows

Users can review supply cases, search for a medicine, add a shortage and move it forward as teams agree on a response.

## React highlights

React provides separate pages, forms, searchable lists and immediate updates. Shared information stays consistent between pages, and automated checks protect the main supply journey.

## Java backend highlights

The Spring Boot service lists, searches, creates and updates supply cases. It checks incoming information, returns clear errors, provides a health check and includes automated Java tests.

## Architecture and state flow

The browser calls the Java service on port 8081. The service checks and stores each case, then returns it so the supply register refreshes.

## Accessibility and responsive behaviour

Clear headings, labels, status text and keyboard-friendly controls make the workspace easier to use. The layout adapts to laptops, tablets and smaller screens.

## Verification commands

Run `npm test`, `npm run lint`, `npm run build` and `cd backend && mvn test package`.

## Project structure

The `src` folder contains React pages. The `backend` folder contains the Java service. The `docs` folder contains the verified screenshot and video.

## Tradeoffs

Sample cases are held in memory. A production service would use protected supply data, authenticated partners and official stock information.

## Roadmap

Future work could add inventory feeds, substitute medicines, procurement plans, expiry risks, alerts and regional comparisons.
