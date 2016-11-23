# Example Usage

```php
/* Call the Zillow Class. */
$zillow = new ZillowAPI('YOUR-API-KEY');

/* Example call to get Zillow Property ID from URL. */
$zpid = $zillow->get_zpid_from_url( 'http://www.zillow.com/homedetails/14750-Round-Valley-Dr-Sherman-Oaks-CA-91403/19987875_zpid/' );
```