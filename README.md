# Uber Clone

## Description

Uber Clone is a full-stack mobile application built with React Native, designed to replicate the core ride-hailing experience of Uber. With features like live location, ride selection, payment integration, and ride history, this project demonstrates how to build scalable, production-grade mobile apps using modern tools and APIs.

The app leverages Google Maps for seamless navigation and real-time tracking, Stripe for secure payments, serverless PostgreSQL for data management, and Tailwind CSS for robust styling. Its architecture showcases state management, authentication, and modular component reuse, making it a comprehensive template for transportation and logistics apps.

## Features

- **Onboarding Flow**: Guided registration and onboarding for new users.
- **Email/Password Authentication with Verification**: Secure sign-in, sign-up, and email verification using Clerk.
- **Google OAuth**: One-tap sign-in with Google.
- **Authorization**: Role-based access and protected routes.
- **Home Screen with Live Location & Google Map**: Real-time location tracking, map navigation, and driver/car markers.
- **Recent Rides**: View history of recent rides.
- **Google Places Autocomplete**: Instant location search and autocomplete.
- **Find Rides**: Set origin and destination, view available drivers, and estimate fares.
- **Select Rides from Map**: Choose drivers visually from map markers.
- **Confirm Ride with Details**: See fare, driver info, estimated time, and route before booking.
- **Stripe Payments**: Pay for rides securely using Stripe (supports cards and more).
- **Ride Creation After Payment**: Rides are confirmed and created only after successful payment.
- **User Profile**: Manage account info and settings.
- **Ride History**: Browse and review all past rides.
- **Responsive Design**: Optimized for both Android and iOS.
- **Code Architecture & Reusability**: Modular components, clear separation of logic, and scalable patterns.

# 📸 Screenshots
<img width="250" alt="1" src="https://github.com/user-attachments/assets/258e1287-7430-4b60-b97a-968e6ec6a6da" />
<img width="250" alt="2" src="https://github.com/user-attachments/assets/ef772ae7-597f-4770-8132-bdc22111c0e7" />
<img width="250" alt="3" src="https://github.com/user-attachments/assets/83b3fd15-9ad3-474c-93e0-1d6492408654" />
<img width="250" alt="4" src="https://github.com/user-attachments/assets/50a97598-b0fe-46a6-814f-3778b2bc57bf" />
<img width="250" alt="5" src="https://github.com/user-attachments/assets/b447655b-d547-4557-9367-fe5d3bea5c9f" />
<img width="250" alt="6" src="https://github.com/user-attachments/assets/100657ae-25d9-4dbe-a7bd-fe05bc72d1ec" />
<img width="250" alt="7" src="https://github.com/user-attachments/assets/9213c682-dafb-4d94-ab06-ae53b38fc746" />
<img width="250" alt="8" src="https://github.com/user-attachments/assets/f811c5f7-b7f1-43cb-a861-ccc74aec309a" />


## Tech Stack

- **Frontend**
  - **React Native**: Main framework for mobile development.
  - **Expo**: For rapid development, testing, and deployment.
  - **Tailwind CSS**: Utility-first styling adapted for React Native.
  - **Google Maps API**: Maps, places autocomplete, and directions.
  - **Zustand**: Lightweight state management.
  - **TypeScript**: Type safety and improved developer experience.

- **Backend / Services**
  - **Clerk**: Authentication and user management.
  - **Stripe**: Payment processing and integration.
  - **PostgreSQL (Serverless/NeonDB)**: Relational database for storing ride and user data.
  - **Geoapify**: Geolocation and mapping services.

## Example Project Flow

1. **User Onboarding**: Register and verify account.
2. **Home Screen**: See nearby drivers and your location on Google Maps.
3. **Set Pickup and Drop-off**: Use autocomplete for locations.
4. **Select Driver**: Pick from available drivers on the map.
5. **Confirm and Pay**: Review fare and details, then pay via Stripe.
6. **Ride Creation**: Ride is booked and tracked in history.
7. **Profile & History**: Manage user info and browse all past rides.

## File Structure Highlights

- `components/`: Reusable UI components (buttons, input fields, driver cards).
- `lib/`: Utility functions for API requests, mapping, and formatting.
- `types/`: TypeScript type definitions for core entities (Driver, Ride, MarkerData).
- `constants/`: Centralized app constants and asset references.
- `app/`: Main application code and navigation.
- `.env`: Environment variable configuration.

## Summary

Uber Clone is a comprehensive React Native template for ride-hailing and logistics apps, integrating maps, payments, authentication, and robust UI components. It serves as an ideal foundation for building scalable, user-friendly transportation platforms.
