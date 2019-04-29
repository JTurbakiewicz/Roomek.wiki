# The specific fields are rated as follows:
### Offer name
* If value is an empty string or is None -> rating is 0
* Else -> rating is 1

### Offer thumbnail
* If value is an empty string or is None -> rating is 0
* Else -> rating is 1

### Offer price
All of the offers with the same city, district, offer_type and offer_purpose are collected. Their mean of prices is calculated. 

* If `price < 0.5 mean` -> `rating = 1`
* If `price < 0.75 mean` -> `rating = 0.75`
* If `price < 1.0 mean` -> `rating = 0.5`
* If `price < 1.5 mean` -> `rating = 0.25`
* If `price > 1.5 mean` -> `rating = 1`

### Street
* If value is an empty string or is None -> rating is 0
* Else -> rating is 1

### District
* If value is an empty string or is None -> rating is 0
* Else -> rating is 1

### Date of the offer
* If `offer_age < 1 hour` -> `rating = 1`
* If `offer_age < 4 hours` -> `rating = 0.75`
* If `offer_age < 1 day` -> `rating = 0.5`
* If `offer_age < 3 days` -> `rating = 0.25`
* If `offer_age > 3 days` -> `rating = 0`

### Offer_id
* If value is an empty string or is None -> rating is 0
* Else -> rating is 1