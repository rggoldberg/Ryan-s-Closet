# CLAUDE.md

This file provides guidance for AI assistants working with the Ryan-s-Closet repository.

## Product Overview

Ryan's Closet is an iOS-first sneaker collection management app with investment analysis. Users track sneaker ownership, purchase prices, current market value, and ROI over time. The MVP focuses on personal collection tracking and analytics, with social discovery enabled but resale/flipping deferred to V2. **This is not a marketplace in MVP.**

## Target Platform

- **MVP:** iOS (iPhone only)
- **Future:** iPad, Android
- Follow Apple Human Interface Guidelines
- Light mode and dark mode supported

## Core User Goals

1. Track what sneakers I own
2. Understand how my collection is performing financially
3. Organize and analyze my collection
4. Discover other collectors and browse their collections (social-lite)

## Repository Structure

```
/
├── CLAUDE.md          # AI assistant guidance (this file)
└── README.md          # Project readme
```

## Current State

- **Status:** Fresh repository, no application code or infrastructure yet
- **Language/Framework:** Not yet chosen
- **Package Manager:** Not yet chosen
- **Build System:** Not yet configured
- **Testing:** Not yet configured
- **CI/CD:** Not yet configured
- **Deployment:** Not yet configured

## Authentication & Accounts

- **Supported auth methods:** Sign in with Apple, Email + password
- Users can change username and password
- User profiles are public by default

## Privacy Controls

Users can configure:
- Hide entire collection
- Hide individual sneakers
- Hide total collection value
- Hide individual sneaker values

UI and logic must respect privacy settings across Home, Profile, Analytics, and Social views.

## Onboarding

- Skippable
- Collects: typical shoe size (default), retail-focused / resale-focused / both, market awareness preferences
- Shoe size is stored per sneaker; default size is only a helper

## Core Domain Model

### Sneaker Entity

Each sneaker instance represents one owned pair. Multiple pairs of the same sneaker are allowed.

**Required fields:**
- `id`, `brand`, `model`, `colorway`, `size`, `condition`
- `purchase_price`, `purchase_date`
- `current_market_value`, `market_value_source`
- `notes`, `tags`
- `created_at`, `updated_at`

**Notes:**
- Condition and size affect market value
- Manual market value entry is allowed as fallback
- Automated search / camera-based entry preferred

### Condition Types

Canonical condition taxonomy:
- **DS** — Deadstock
- **VNDS** — Very Near Deadstock
- **Used – Excellent**
- **Used – Good**
- **Used – Fair**

Condition must be factored into market value calculations.

### Market Value & Pricing

- Market value is primarily sourced automatically (e.g., StockX-like data)
- Historical market value should be stored when available
- Manual override is allowed

### ROI & Performance

- ROI includes unrealized gains/losses and realized gains/losses (future sales)
- ROI visibility is toggleable
- ROI can be hidden via privacy settings

## Key Screens & Features

### Add Sneaker Flow

Modal-based UI with steps:
1. Select sneaker (search / camera / manual)
2. Confirm size & condition
3. Enter purchase details
4. Review & save

Purchase source does not affect analytics.

### Home Dashboard

- Total pairs owned
- Total purchase spend
- Current market value
- ROI summary
- Portfolio value chart (time-based)
- Sneaker preview grid
- Sneaker news from major brands
- Upcoming releases awareness module

### Sneaker Detail Screen

- Sneaker image
- Purchase price vs market value
- ROI chart over time
- Metadata (size, condition)
- Notes
- Edit / delete actions
- **Selling is explicitly NOT supported in MVP**

### Search, Filters & Organization

- **Search by:** sneaker name, brand, tags
- **Filters:** brand, size, condition, ROI (positive / negative)
- **Sorting:** purchase date, market value, ROI %, alphabetical
- Filters do not persist unless saved as a custom filter
- **Tags:** predefined system tags + user-defined tags (must comply with content rules)

### Analytics

- Portfolio value over time
- Best and worst performers
- Brand-level breakdown
- Interactive drill-down behavior
- Time ranges: 30d / 90d / YTD / All-time
- Analytics are read-only but interactive

### Social Features (MVP Scope)

- Public user profiles
- Search and browse users
- Follow / friend users

**Explicitly excluded from MVP:** likes, comments, posts, messaging

### Notifications

- Users can define value-change thresholds
- MVP: in-app notifications only
- Push and email notifications deferred to V2

### Export & Data

- CSV export supported in MVP
- Export must respect privacy settings

## Non-Goals (Do NOT Build in MVP)

- Sneaker resale or checkout
- Payment processing
- Likes, comments, or posting
- Push notifications
- Messaging between users

## Compliance & Privacy

- Standard privacy and data protection practices required
- Account deletion supported
- Data export on demand

## Design & UX Constraints

- Card-based layouts
- Royal blue-based brand system
- Minimalist, premium aesthetic
- Strong empty, loading, and error states
- Designed to scale to iPad and Android later

## Git Conventions

- **Default branch:** `main`
- **Branch naming:** Feature branches use descriptive names (e.g., `claude/feature-name-id`)
- Write clear, concise commit messages that explain *why* a change was made

## Development Guidelines

As the project is built out, update this section with:

- How to install dependencies
- How to run the development server
- How to run tests and linters
- How to build for production
- Environment variable requirements

## Conventions for AI Assistants

- Read existing code before proposing changes
- Keep changes minimal and focused on the task at hand
- Favor clarity over clever abstractions
- Keep domain models explicit
- Avoid premature optimization
- Structure code to allow V2 features without rewrites
- **Respect MVP boundaries strictly**
- Do not add unnecessary abstractions, comments, or features beyond what is requested
- Do not commit files containing secrets or credentials
- Update this CLAUDE.md when the project structure or workflows change significantly
