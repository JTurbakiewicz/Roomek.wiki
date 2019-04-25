# The specific fields are rated as follows:
### Offer name
* If the scraped offer_name is an empty string or is None -> offer_name rating is 0
* Else -> offer_name rating is 1

### Offer thumbnail
* If the scraped offer_thumbnail_url is an empty string or is None -> offer_thumbnail_url rating is 0
* Else -> offer_thumbnail_url rating is 1