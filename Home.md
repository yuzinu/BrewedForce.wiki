# BrewedForce

### BrewedForce

BrewedForce the definitive resource for new and aspiring coffee lovers allowing you to dive deeper into your newfound or long-standing passion for making and enjoying coffee.

## Background and Overview

As former coffee professionals and coffee enthusiasts we saw that there was a void when it came to a trust-worthy source for coffee information. Our app aims to fill that void as well as become the trusted resource vetted by industry professionals and experienced aficionados.

BrewedForce will have both a recommendations section for users to share locations or items they enjoyed along with the ability to review them. It will also have a section for users to generate a custom brewing guide based on various parameters ranging from coffee varietal to roast age to equipment to water chemistry in order to create the golden cup that we all aspire to achieve.

## Functionality and MVP
  - [ ] User Auth
  - [ ] Brew Guide with formulas
  - [ ] Reviews using Google Maps for location tagging
  - [ ] Predetermined form for reviewing (Vivino):
  - [ ] Liking, Replies
  - [ ] Search functionality
  - [ ] Production README

## Technologies and Technical Challenges
  - [ ] **Google Maps API**: location tagging for coffees, shops, roasters
  - [ ] **AWS storage**: photos of coffee, shops, roasters
### Challenges:
  * Data collection: there is no real database for statistics on coffees so initial seeding may be difficult.
  * Formulas for brew guide: Identical parameters must output the same guide
    * Designing a hierarchy and weighting parameters
    * Setting accurate formulas
  * Connecting AWS buckets as an association for our models
  * Implementing an efficient and accurate search function for all data types (Coffees, Users, Locations, keywords, etc.)

## Group Members and Work Breakdown
**Mark Camilleri**, 
**Kun Hee Kim**, 
**Eugene Moon**, 
**Drew Webster**

### Day 1
  - Create skeleton for application - **Team**
  - Build basic skeleton for React - **Mark**
  - Build basic skeleton for Backend - **Kun Hee**
  - Collect data for seeds - **Drew/Eugene**

### Day 2
  - Set up AWS - **Eugene**
  - Seed initial data - **Kun Hee**
  - Check user auth
  - Check saved data
  - Build calculator

### Day 3
  - Integrate Google Maps API - **Mark**
  - Build out views for reviews

### Day 4
  - Delegation of duties after team meeting

### Day 5
  - Full CSS day?
  - Wrap it all up and full test