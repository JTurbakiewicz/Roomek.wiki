# The specific fields are rated as follows:
### Offer name
* If the scraped offer_name is an empty string or is None -> offer_name rating is 0
* Else -> offer_name rating is 1

### Offer thumbnail
* If the scraped offer_thumbnail_url is an empty string or is None -> offer_thumbnail_url rating is 0
* Else -> offer_thumbnail_url rating is 1

### Offer price
All of the offers with the same city, district, offer_type and offer_purpose are collected. Their mean of prices is calculated. 

* If `price < 0.5 mean` -> `rating = 1`
* If `price < 0.75 mean` -> `rating = 0.75`
* If `price < 1.0 mean` -> `rating = 0.5`
* If `price < 1.5 mean` -> `rating = 0.25`
* If `price > 1.5 mean` -> `rating = 1`