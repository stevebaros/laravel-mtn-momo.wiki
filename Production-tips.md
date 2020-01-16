Welcome to the laravel-mtn-momo wiki!

### Getting started in Production
Once you have applied to go in production, subscription to the product is done via paperwork 
1. Register your client details.

```bash
php artisan mtn-momo:init
```
2.Upon approval of your company documents
Unlike sandbox , creating an API user (Client Id) and Secret (API KEY) in production is already handled for you via the [partner portal](https://mobilemoneyreadonly.mtn.co.ug/).

You will receive an email from the Mobile Money Office in order to access the partner portal with  this [**link
**](https://mobilemoneyreadonly.mtn.co.ug/)

 

Your username and one-time password are indicated on the simpack picked from the Mtn Mobile Money Offices.
Enter the username and select ‘First Login’

Once logged in navigate to the top right corner and create an API User.
Use the Generated APIUSER as the client ID and API_KEY as the secret.

### Usage

Update your Env file with the latest production credentials 
```env
MOMO_APP="Your App Name"

MOMO_ENVIRONMENT="mtnuganda"

MOMO_CURRENCY="UGX"

MOMO_PRODUCT="collection" // can be disbursment or remittence

MOMO_COLLECTION_SUBSCRIPTION_KEY="PRODUCT SUBSCRIPTION KEY"

MOMO_API_BASE_URI = "https://ericssonbasicapi1.azure-api.net/"   // this is the production url

MOMO_COLLECTION_REDIRECT_URI = "https://yourcallbackhost.com"

MOMO_COLLECTION_ID = "APIUSER FROM PARTNER PORTAL"

MOMO_COLLECTION_SECRET= "API KEY FROM PARTNER PORTAL"



```

#### In production,make sure the phone number to collect funds from starts with international country code other than a leading Zero.

Forexample, in uganada use '2567XXXXXXXX' instead of '07XXXXXXXX'  cameroon use '237XXXXXXXX' instead ot the leading Zero etc..

