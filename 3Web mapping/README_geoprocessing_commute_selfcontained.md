# NYC Accessible Pedestrian Signals (APS) Community Map

This project is part of the **Web Mapping** assignment.  
It visualizes **Accessible Pedestrian Signals (APS)** locations in New York City from the NYC Open Data API,  
and allows users to contribute community reviews via a Firebase-powered interface.

---

## 1. Screenshot of the Web Map

![Web Map Screenshot](./screenshot.png)  
*(Replace `screenshot.png` with your actual screenshot file name in the repo)*

---

## 2. Live Web Map Link

[**Launch the Web Map**](https://jerry6063.github.io/final/)  
Click the link above to view the live interactive map.

---

## 3. Generated GeoJSON File

- **File name:** `aps_reviews_YYYY-MM-DD.geojson`  
- This file contains all community-submitted reviews in **GeoJSON** format, including:
  - Location coordinates (longitude & latitude)
  - Address
  - Facility type
  - Rating
  - Tags
  - Comments
  - User ID
  - Created/Updated timestamps

You can find the file in the `/data` folder or [download the latest export](./aps_reviews_YYYY-MM-DD.geojson).

---

## 4. Code Repository

- GitHub repository: [https://github.com/Jerry6063/final](https://github.com/Jerry6063/final)  
- Key files:
  - `index.html` — Web page structure
  - `style.css` — Map & sidebar styles
  - `main.js` — Map logic, Firebase integration, APS data loading, community review submission/export
  - `aps_reviews_YYYY-MM-DD.geojson` — Exported reviews

---

## 5. Data Sources

1. **Official APS data:** [NYC Open Data – Accessible Pedestrian Signals](https://data.cityofnewyork.us/Transportation/Accessible-Pedestrian-Signals-APS-/de3m-c5p4)  
   - Format: GeoJSON
   - Loaded dynamically via Socrata API
2. **Community reviews:** Collected in real time from Firebase Firestore.

---

## 6. Features

- Load official APS point data from NYC Open Data API.
- View APS details with borough, intersection, and address.
- Submit a community review:
  - Select location from map click or map center
  - Facility type, rating, tags, and optional comments
- Edit/delete own reviews (Firebase Auth anonymous sign-in)
- Export all reviews as **GeoJSON**
- Responsive layout with collapsible sidebar

---

## 7. How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Jerry6063/final.git
   cd final
