# Crunchy - reducing household food waste in Copenhagen

A Software Engineering project at the IT University of Copenhagen (Group 6 - *Scrummy Bears*, 2025).
**Crunchy** is a mobile app concept that helps households in Copenhagen waste less food by tracking
what they buy, suggesting recipes before things expire, and making their impact visible.

> My role: **Developer** in a 7-person Scrum team - from user research and requirements through to
> the interactive prototype and user testing.

## The problem
In Denmark, households waste around **95 kg of food per person each year (~€390)**, mostly from
overbuying and losing track of what's in the fridge. Crunchy targets this by raising awareness and
giving people practical tools to use what they already have.

## What Crunchy does
- **Product log** - add items by manual entry, voice, or a barcode scanner (with room for supermarket API integration).
- **Storage & recipes** - keep logged products in one place and get recipe suggestions for items close to expiry.
- **Personal profile** - accounts with email / phone OTP verification.
- **Notifications** - alerts when logged products are about to expire.

**Target audience:** digitally-oriented adults (18+) in Copenhagen who want to live more sustainably.

## How we built it (process)
Agile / Scrum across multiple sprints, grounded in real research:
- **Discovery** - user interviews, a survey, personas (Maja, Anders), a rich picture of the problem space, and a competitor analysis (Kitche, NoWaste).
- **Requirements** - functional & non-functional requirements and user stories.
- **Design** - interactive prototype in Figma.
- **Validation** - a round of usability testing with a written user-test report.

<p align="center">
  <img src="images/rich-picture.png" alt="Rich picture of the food-waste problem space" width="640">
</p>

## Design & prototype
Wireframes and an interactive prototype in Figma, covering the core flow: home -> add an item
(manual / scan / import) -> confirm details -> inventory with expiry tracking.

<p align="center">
  <img src="images/mockup-home.png" width="24%">
  <img src="images/mockup-add-item.png" width="24%">
  <img src="images/mockup-add-item-filled.png" width="24%">
  <img src="images/mockup-inventory.png" width="24%">
</p>

🔗 [Figma - app wireframes](https://www.figma.com/design/PiCuL1c2PcsAm3WXfgL5aI/Mockup---Interface-Session---Design) · [Figma - personas board](https://www.figma.com/board/fqhnjfFVDhPeiC0HhAA64e/Persona)

## Object-oriented analysis & design

**Use cases.** The User adds food items (manual entry, barcode scan, or receipt import), manages the
inventory, checks expiration dates, receives notifications, gets recipe suggestions, and manages their
profile. An Admin maintains the supermarket-API integrations and the user database.

<p align="center">
  <img src="images/use-case-diagram.png" alt="UML use case diagram" width="660">
</p>

**Class diagram.** A `User` has `Ingredient`s (tracked as `Available Ingredient`s) and chooses
`Recipe`s. A `Recipe` specifies its `Necessary Ingredient`s; when the User picks one it becomes a
`Selected Recipe`. This lets the system work out whether a recipe can be cooked from what's in stock.

<p align="center">
  <img src="images/class-diagram.png" alt="UML class diagram" width="680">
</p>

## User testing
<p align="center">
  <img src="images/user-test-1.png" width="24%">
  <img src="images/user-test-2.png" width="24%">
  <img src="images/user-test-3.png" width="24%">
  <img src="images/user-test-4.png" width="24%">
</p>

## Documentation
- [Product description](docs/product-description.pdf)
- [Process overview](docs/process-overview.pdf)
- [Technical overview](docs/technical-overview.pdf)
- [User stories](docs/user-stories.pdf)
- [Functional & non-functional requirements](docs/requirements.pdf)
- [Interviews analysis](docs/interviews-analysis.pdf) · [Survey review](docs/survey-review.pdf)
- [Literature review](docs/literature-review.pdf)
- [User test report](docs/user-test-report.pdf)

## Team
Group 6 - Scrummy Bears: Cristina Gallud Espelleta (PO), Dina Cravcenco (PO),
Bianca-Maria Pavel (SM), Leonie Berthold (Dev), **Gabriele Matteoli (Dev)**,
Simon Sebastian Neess Eldahl (Dev), Vanilla Lykke Rasmussen (Dev).

## Methods & tools
Scrum · user research (interviews, survey, personas) · requirements engineering · Figma · usability testing
