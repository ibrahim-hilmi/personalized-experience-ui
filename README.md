# Sweeter Frontend

A Twitter clone frontend with integrated pixel tracking for user behavior analytics.

## Overview

This project is a Twitter-like social media interface that tracks user interactions using pixel tracking technology. It displays images in a feed format and monitors user engagement metrics such as hover time and likes.

## Features

- **Twitter-style Interface**: Familiar social media layout with sidebar navigation, feed, and widgets
- **Infinite Scroll**: Dynamically loads images as users scroll through the feed
- **Pixel Tracking**: Monitors user behavior including:
  - Image hover time (triggers after 2+ seconds)
  - Like button interactions
  - Gender, age, and type-based tracking pixels
- **Analytics Dashboard**: Includes report pages for viewing tracked data:
  - Age-based results
  - Gender-based results
  - Type-based results

## Project Structure

- `index.html` - Main Twitter clone interface
- `styles.css` - Styling for the main interface
- `reportPage1/` - Analytics dashboard (version 1)
- `raportPage2/` - Analytics dashboard (version 2)
- `pixelDemo/` - Pixel tracking demonstration
- `images/` - Image assets

## Setup

1. Open `index.html` in a web browser
2. Ensure the backend services are running:
   - Image service: `http://localhost:8085`
   - Pixel tracking service: `http://localhost:8083`

## Technologies Used

- HTML5, CSS3, JavaScript
- jQuery
- Bootstrap (SB Admin 2 template for dashboards)
- Font Awesome & Material Icons
- Chart.js for analytics visualization

## Note

This project requires backend services to be running for full functionality. Update the API endpoints in the script section of `index.html` if your backend is hosted elsewhere.

