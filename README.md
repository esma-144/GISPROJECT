# GISPROJECT
# GMT 352 – Geographical Information Systems Final Project
## Urban Green Space Accessibility Analysis in Ankara

### 1. Problem Definition
As cities like Ankara grow quickly, new buildings and dense neighborhoods often leave little room for public parks. Because of this, parks are not evenly distributed across the city. While some central districts have large green areas, many people living in crowded neighborhoods cannot easily walk to a park—especially children, elderly people, and people with disabilities. Simply counting the number of parks in a district does not show whether people can actually reach them on foot. In this project, we will design a GIS database to measure how accessible public parks and green spaces really are for people living in Ankara.

---

### 2. UN Sustainable Development Goals (UN SDG) Linkage
* **Goal:** **SDG 11** – *Sustainable Cities and Communities*
* **Target:** **Target 11.7** – *By 2030, provide universal access to safe, inclusive and accessible, green and public spaces, in particular for women and children, older persons and persons with disabilities.*
* **Indicator:** **Indicator 11.7.1** – *Average share of the built-up area of cities that is open space for public use for all, by sex, age and persons with disabilities.*
* **How Our System Measures Indicator 11.7.1:**
  Using spatial SQL queries in PostGIS, our system combines real park polygons, road networks, and neighborhood/transit data to:
  1. Calculate the total area ($m^2$) of public green spaces and their ratio in each district or neighborhood.
  2. Create walking distance buffer zones (such as 300 m and 500 m) around parks to find neighborhoods that do not have easy access to green areas.
  3. Compare accessibility for different user groups using normal and slower walking speeds.

---

### 3. Literature Review (Scopus Paper)
* **Selected Paper:** Giuliani, G., Petri, E., Interwies, E., Vysna, V., Guigoz, Y., Ray, N., & Dickie, I. (2021). *Modelling Accessibility to Urban Green Areas Using Open Earth Observations Data: A Novel Approach to Support the Urban SDG in Four European Cities*. **Remote Sensing**, 13(3), 422. (Indexed in Scopus).
* **How We Used This Paper in Our Design:**
  In this study, the authors showed that OpenStreetMap (OSM) data (like `leisure=park`) and basic spatial distance analysis can be used to measure **SDG Indicator 11.7.1** at the neighborhood level. They also used two different walking speeds to model accessibility: **5 km/h** for average adults and **3 km/h** for elderly people and children. We used their OSM park classification approach and added these **5 km/h** and **3 km/h** walking speed values directly into our database design and spatial queries.

---

### 4. Legal and Ethical Aspects
* **Open Data License:** All real-world map layers (parks, roads, and bus stops) are taken from OpenStreetMap (OSM) under the **Open Database License (ODbL)**. We credit OSM as our data source and exclude private or military areas since they are not open to the public.
* **Data Privacy (KVKK):** Any user or citizen feedback records in our database are completely anonymous and use synthetic IDs (`user_id`). We do not store real names, home addresses, or personal phone numbers, which keeps the project aligned with **KVKK** data privacy rules.
* **Data Limitations & Ethics:** Since OSM is created by volunteers, some neighborhoods might have missing park data. Our system treats low-park areas as zones that need further local checking rather than assuming there is zero greenery there.
