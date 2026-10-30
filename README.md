# 🍱 Save Food Share Food – Food Connect

### Connecting Surplus Food with People Who Need It

<p align="center">
  <strong>Reduce Food Waste. Share Food. Build a Better Community.</strong>
</p>

---

## 🌍 About the Project

**Save Food Share Food (Food Connect)** is a location-based food-sharing platform designed to reduce food wastage by connecting people and organizations with surplus food to nearby individuals and communities who need it.

Every day, restaurants, event organizers, households, and other establishments have surplus food that may go to waste, while many people struggle to access sufficient meals.

Food Connect bridges this gap through a simple digital platform that enables donors to share available food and allows seekers to discover nearby food opportunities.

Our goal is to transform surplus food into a valuable resource through technology, community participation, and real-time coordination.

## 🎯 Problem Statement

- Large quantities of edible food are wasted every day.
- People in need often lack information about nearby surplus food.
- Food donors and recipients have no simple, centralized way to connect.
- Delayed communication can cause food to expire before distribution.
- Traditional food donation coordination can be time-consuming.

## 💡 Our Solution

Food Connect provides a centralized platform where:

- Donors can publish surplus-food details.
- Seekers can discover available food nearby.
- Location-based matching helps identify relevant opportunities within a 20 km radius.
- Expiry-based availability helps users identify food that is still available.
- WhatsApp integration enables direct communication.
- Google Maps links help users navigate to food collection locations.

## ✨ Key Features

### 1. User Authentication
Secure user authentication powered by Supabase.

### 2. Food Donation Management
Donors can publish food information, including:
- Food name and category.
- Food quantity and servings.
- Pickup location.
- Contact information.
- Availability and expiry details.

### 3. Location-Based Food Discovery
- Uses latitude and longitude coordinates.
- Finds relevant food listings within a 20 km radius.
- Uses PostGIS geographic capabilities.
- Calculates distances between donors and seekers.

### 4. Food Availability Tracking
Food listings are displayed based on their availability and expiry information, helping users identify relevant donation opportunities.

### 5. Direct WhatsApp Communication
Users can contact donors directly through WhatsApp to coordinate food collection.

### 6. Google Maps Navigation
Location links help seekers navigate to the food collection point.

### 7. Responsive User Interface
Designed to provide a convenient experience across desktop and mobile devices.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and responsive design |
| JavaScript | Application functionality |
| Supabase | Backend services |
| Supabase Auth | User authentication |
| PostgreSQL | Database management |
| PostGIS | Geographic location processing |
| Netlify | Frontend deployment |
| WhatsApp | Donor-recipient communication |
| Google Maps | Location navigation |

## 🏗️ System Architecture

```text
              USER
               |
               v
       FOOD CONNECT WEB APP
               |
        HTML / CSS / JS
               |
               v
          SUPABASE
               |
       +-------+-------+
       |               |
       v               v
  Supabase Auth    PostgreSQL
                       |
                       v
                    PostGIS
                       |
                       v
             LOCATION MATCHING
                       |
             +---------+---------+
             |                   |
             v                   v
        FOOD DONORS         FOOD SEEKERS
             |                   |
             +---------+---------+
                       |
                       v
                WHATSAPP
                       |
                       v
               FOOD COLLECTION
```

## 🔄 How It Works

**Step 1 – Register or Log In**

Users access the platform through authentication.

**Step 2 – Share Surplus Food**

Donors publish available food details, quantities, expiry information, and collection locations.

**Step 3 – Discover Nearby Food**

Seekers explore available food listings based on geographical proximity.

**Step 4 – Location Matching**

The application uses geographical coordinates and PostGIS functionality to identify relevant listings within the 20 km matching radius.

**Step 5 – Contact the Donor**

Interested seekers can communicate directly with donors through WhatsApp.

**Step 6 – Collect and Share**

The seeker navigates to the collection location and coordinates the food pickup.

## 🚀 Getting Started

### Prerequisites

- A modern web browser.
- A Supabase account.
- A Netlify account (for deployment).
- Basic knowledge of HTML, CSS, and JavaScript.

### Installation

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd save-food-share-food
```

**3. Configure Supabase**

Create a Supabase project and configure:

- Authentication.
- PostgreSQL database.
- Required database tables.
- PostGIS extension and geographic functionality.
- Appropriate Row Level Security (RLS) policies.

**4. Configure application credentials**

Add your Supabase project URL and public anon/publishable key to the application's configuration.

Never expose your Supabase service-role key in frontend code.

**5. Run the application**

Open the project's main HTML file using a local development server.

**6. Deploy**

Deploy the frontend through Netlify and configure the required environment settings.

## 🔐 Security Considerations

- Supabase authentication for user access.
- Row Level Security (RLS) for database access control.
- Public frontend credentials must use appropriate database policies.
- Sensitive service-role credentials must never be exposed.
- Validate user inputs before processing food listings.

## 🌱 Social Impact

Food Connect aims to contribute towards:

- Reducing avoidable food wastage.
- Improving access to surplus food.
- Encouraging community participation.
- Connecting food donors with nearby seekers.
- Promoting responsible food consumption.
- Supporting a more sustainable food-sharing ecosystem.

## 🔮 Future Enhancements

- AI-powered food demand and availability prediction.
- NGO and volunteer network integration.
- Real-time food donation notifications.
- Food quality and safety information.
- Advanced donor and seeker dashboards.
- Food donation analytics and impact tracking.
- Multilingual support.
- Improved food distribution and collection coordination.

## 👨‍💻 Project Information

**Project Name:** Save Food Share Food – Food Connect

**Developed by:** JAYALINGAM A

**Project Domain:** Social Impact Technology | Web Development | Location-Based Services

**Frontend:** HTML, CSS, JavaScript

**Backend:** Supabase

**Database:** PostgreSQL with PostGIS

**Deployment:** Netlify

## ❤️ Our Vision

We believe that food should reach people, not waste bins.

Through technology and community collaboration, Save Food Share Food aims to create a connected ecosystem where surplus food becomes an opportunity to support someone in need.

**One Share. One Meal. One Better World.**

---

<p align="center">
  <strong>🍱 SAVE FOOD. SHARE FOOD. SAVE LIVES.</strong>
</p>

# Food Connect v26

This is the cleaned, single-file v26 build based on the deployed v24 HTML supplied by the project owner.

## What v26 fixes

- Correct Supabase project URL and publishable key.
- One clean authentication implementation: create account, email confirmation, sign in, resend confirmation, forgot password, password recovery and show/hide password.
- No verification requirement in the user flow or matching logic.
- Donor flow: donor details → food details → photos/safety → exact pickup location.
- Seeker flow: organization details → food need/location → WhatsApp consent/authorization.
- Browser GPS + Leaflet map pin + area/locality, district and city fill.
- Nearby matching through the `get_nearby_network` RPC within 20 km.
- Nearby match creation after a donor submits through `create_nearby_matches`.
- Nearby preview shows up to five fallback results when nothing is inside 20 km.
- WhatsApp buttons prepare a message and open `wa.me`; WhatsApp is never sent automatically.
- Food photos upload to the `food-photos` Supabase Storage bucket.
- Live database stats and live pending donation listings; no hard-coded demo counts/listings.
- Mobile-responsive landing page, navigation drawer and food-themed Share/Request cards.

