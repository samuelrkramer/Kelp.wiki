## `/` - Home page
* Mainly features a search bar for businesses
* Attractive splash page (hopefully)
  List of recent businesses at the bottom?
  List of recent reviews at the bottom?

## `/search` - Search results
* Lists businesses matching the description
  * Sorted by distance? Rating?

## `/newBusiness` - Create business form
* Inputs for all fields (title, description, address, city, state, zipCode, lat, lng)

## `/editBusiness:businessId` - Edit business form (restricted to owner)
* Re-use create form, pre-populated with existing info
* Button to delete business (with confirmation)

## `/businesses/:businessId` - Individual business page
* Shows details of business
  * Edit button (restricted to owner)
* Cumulative rating(, likes?)
* Button to write review
* Button to like(?)
* Display reviews (all? recent? top rated? _(probably all)_)
* Map of business? _(maybe future bonus feature)_


## `/newReview/:businessId` - Write a review form
* Title of business
* Rating selector
* Text area for review (answer)
* Edit button (restricted to author) _(not yet planned)_

## `/editReview/:reviewId` - Edit review form (restricted to author)
### CRUD not required on Reviews (yet), not yet planned
* Re-use create form, pre-populated with existing info
* Button to delete (with confirmation)

## `/businesses` - List of businesses
### Not on Yelp, not yet planned
* List all businesses?
  * Sort by distance? Rating?
  * Best of each category? Needs categories
