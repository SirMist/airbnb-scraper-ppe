[Airbnb Scraper Ppe](https://apify.com/onidivo/airbnb-scraper-ppe?fpr=data)

# Airbnb Scraper

Crawl the Airbnb site and extract data about rentals. Scrape rental details for any location with many filters.
Download and use the data in whatever way you want.

## Features

- Search by destination
- Scrape direct rental links
- Filter rentals by date and price
- Auto-split searches to get more results

## Cost of usage

When running the actor with memory of **512 MB** using datacenter proxies, average consumption is about **$0.2** usage
credits and **13 minutes** per **1000 results**.

## Bugs, issues, features, and feedback

You can report issues on the Actor tab "Issues"
or [here](https://github.com/onidivo/apify-actors/issues/new?title=Airbnb+-+) and discuss or
leave your
feedback [here](https://github.com/onidivo/apify-actors/discussions).

## Input

You can provide input either through the editor on the Apify platform or as a JSON object.

The only mandatory fields you need to provide are at least one of:  **location** or **startUrls**.

```
{
    "startUrls": [
        {
            "url": "https://www.airbnb.com/rooms/31671872"
        },
        {
            "url": "https://abnb.me/S2zNfBpfo9"
        }
    ],
    "location": "Malaga, Spain",
    "maxItems": 100,
    "addMoreHostInfo": false,
    "extraData": false,
    "calendarMonths": 0,
    "currency": "USD",
    "limitPoints": 100,
    "proxyConfiguration": {
        "useApifyProxy": true
    },
    "maxConcurrency": 5,
    "timeoutMs": 60000
}
```

**It is advised to use a low value for max concurrency to prevent API rate limiting and getting blocked.**

## Output

The output of each rental looks like this:

```
{
    "url": "https://www.airbnb.com/rooms/45732762",
    "airbnbId": 45732762,
    "name": "Paradise Villa Set Right on The Beach",
    "numberOfGuests": 12,
    "address": "Benahavís, Andalucía, Spain",
    "roomType": "Entire villa",
    "location": {
        "lat": 36.51952969994018,
        "lng": -5.044730218520636
    },
    "reviews": [],
    "pricing": {
        "rate": {
            "amount": 14296,
            "is_micros_accuracy": false
        }
    },
    "photos": [
        {
            "caption": "",
            "id": 1719688446,
            "large": "https://a0.muscache.com/im/pictures/prohost-api/Hosting-45732762/original/8a8d9c70-c3c5-47fa-a22f-1e55a782cf65.jpeg?aki_policy=large",
            "previewEncodedPng": "",
            "scrimColor": "",
            "isProfessional": false,
            "pictureOrientation": "LANDSCAPE",
            "aspectRatio": 1.7584994138335288
        }
    ],
    "amenities": [
        "Free parking on premises",
        "Wifi",
        "Hot tub",
        "Indoor fireplace",
        "Dryer",
        "Kitchen"
    ],
    "city": "Benahavís",
    "country": "Spain",
    "bedrooms": "5",
    "monthChecked": null,
    "yearChecked": null,
    "bathroomLabel": "6 baths",
    "bedLabel": "5 beds",
    "bedroomLabel": "5 bedrooms",
    "hasHouseRules": true,
    "id": 45732762,
    "isNewListing": false,
    "license": "CTC-2018057261",
    "listingRooms": [
        {
            "beds": [
                {
                    "id": "302834480/king_bed",
                    "quantity": 1,
                    "type": "king_bed"
                }
            ],
            "id": 302834480,
            "roomNumber": 4
        },
        {
            "beds": [
                {
                    "id": "302834465/king_bed",
                    "quantity": 1,
                    "type": "king_bed"
                }
            ],
            "id": 302834465,
            "roomNumber": 1
        },
        {
            "beds": [
                {
                    "id": "302834483/king_bed",
                    "quantity": 1,
                    "type": "king_bed"
                }
            ],
            "id": 302834483,
            "roomNumber": 5
        },
        {
            "beds": [
                {
                    "id": "302834472/king_bed",
                    "quantity": 1,
                    "type": "king_bed"
                }
            ],
            "id": 302834472,
            "roomNumber": 2
        },
        {
            "beds": [
                {
                    "id": "302834476/king_bed",
                    "quantity": 1,
                    "type": "king_bed"
                }
            ],
            "id": 302834476,
            "roomNumber": 3
        }
    ],
    "p3SummaryAddress": "Benahavís, Andalucía, Spain",
    "primaryHost": {
        "about": "living in the Swiss alps with our young family married to Ira  and love traveling the world with all our children",
        "badges": [
            {
                "count": 921,
                "id": "reviews",
                "label": "921 Reviews",
                "link": "/users/show/2770598#reviews"
            },
            {
                "count": 1,
                "id": "references",
                "label": "1 Reference",
                "link": "/users/show/2770598#references"
            },
            {
                "id": "identity-verified",
                "label": "Identity verified"
            }
        ],
        "firstName": "Moriya",
        "id": 2770598,
        "isSuperhost": true,
        "memberSinceFullStr": "Joined in June 2012",
        "name": "Moriya",
        "languages": [
            "English",
            "Français",
            "Deutsch",
            "עברית",
            "Italiano",
            "Español"
        ],
        "pictureUrl": "https://a0.muscache.com/im/users/2770598/profile_pic/1340892406/original.jpg?aki_policy=profile_x_medium",
        "responseRateWithoutNa": "100%",
        "responseTimeWithoutNa": "within an hour",
        "hasInclusionBadge": false,
        "pictureLargeUrl": "https://a0.muscache.com/im/users/2770598/profile_pic/1340892406/original.jpg?aki_policy=profile_large",
        "hostIntroTags": [
            "921 reviews",
            "Verified"
        ]
    },
    "roomTypeCategory": "entire_home",
    "sectionedDescription": {
        "authorType": "human",
        "description": "The Villa is located in Los Monteros, an area well-known to be the finest address on the east side of Marbella. Los Monteros is prized for its peaceful sophistication within a stroll from the finest dunes and beaches in the Marbella area, as well as the neighbouring Rio Real golf course, and the seaside promenade.\n\nSet conveniently first line of the beach but still close to the main coastal road and therefore easily linked to shopping, dining, golf and all the other amenities offered by the 5 star Hotel Los Monteros, like its exclusive La Cabâne beach club, fine dining restaurants, Wellness Spa, and a Tennis and Padel Club.\n\nIn spite of this being a prized oasis of beachside tranquillity, Marbella town’s law firms, medical centres, shopping areas, lovely shaded squares and eateries are just ten minutes away by car. It is this convenience, combined with the peace, tranquillity and quality of its properties and prime sea-fronting location that makes Los Monteros so sought after among those in the market for Marbella’s finest properties.\n\nThe Villa is ideal for families and people who want an important property with space right by the sea yet also close to all amenities. It is this mix of ingredients that makes this Villa a destination itself.\n\nROOMS FEATURES AND AMENITIES\nUpper Level\n\nBedroom 1: Master Suite: King size bed, Ensuite bathroom, Television, Private Terrace overlooking the pool & sea.\n\nBedroom 2: Master II: King size bed, Ensuite bathroom, Private Terrace overlooking the pool & sea.\n\nBedroom 3: Queen size bed, Ensuite bathroom with stand-alone shower, and private terrace overlooking the garden & sea.\n\nMain Level\n\nBedroom 4: Queen size bed + two twins beds, Ensuite bathroom with stand-alone shower, overlooking the garden.\n\nGuest House\n\nBedroom 5: King size bed, Ensuite bathroom with stand-alone shower, overlooking the garden.\n\n- 10 km to Marbella\n- 20 km to Puerto Banús\n- 77 km to Malaga\n- 72 km to Gibraltar\n- 50 meters km to Monteros Beach\n- 5 Km to Nicky Beach\n- 73 km to Malaga Airport (AGP)\n\nSTAFF & SERVICES\nIncluded\n\nVilla manager\nCleaning 3 Days 4h per week.\nExtra cost (advance notice may be required):\n\n- Chef\n- Butler\n- Masseuse\n- Villa pre-stocking\n- Airport transfer\n- Activities and excursions\n- Car rental\n- Additional maid for reservations over 6 guests - mandatory\n- Ask our concierge manager for additional services\n- Maximum 12 pax (Family Only)\n- Additional bedding (upon request)\n\nHOUSE RULES\n- Social events permitted (small day time events )\n- Non-smoking villa\n- Pets are allowed\n- Children welcome / Play ground area",
        "locale": "en",
        "localizedLanguageName": "English",
        "name": "Paradise Villa Set Right on The Beach",
        "notes": "STAFF & SERVICES\nIncluded\n\nVilla manager\nCleaning 3 Days 4h per week.\nExtra cost (advance notice may be required):\n\n- Chef\n- Butler\n- Masseuse\n- Villa pre-stocking\n- Airport transfer\n- Activities and excursions\n- Car rental\n- Additional maid for reservations over 6 guests - mandatory\n- Ask our concierge manager for additional services\n- Maximum 12 pax (Family Only)\n- Additional bedding (upon request)\n\nHOUSE RULES\n- Social events permitted (small day time events )\n- Non-smoking villa\n- Pets are allowed\n- Children welcome / Play ground area",
        "space": "Set conveniently first line of the beach but still close to the main coastal road and therefore easily linked to shopping, dining, golf and all the other amenities offered by the 5 star Hotel Los Monteros, like its exclusive La Cabâne beach club, fine dining restaurants, Wellness Spa, and a Tennis and Padel Club.\n\nIn spite of this being a prized oasis of beachside tranquillity, Marbella town’s law firms, medical centres, shopping areas, lovely shaded squares and eateries are just ten minutes away by car. It is this convenience, combined with the peace, tranquillity and quality of its properties and prime sea-fronting location that makes Los Monteros so sought after among those in the market for Marbella’s finest properties.\n\nThe Villa is ideal for families and people who want an important property with space right by the sea yet also close to all amenities. It is this mix of ingredients that makes this Villa a destination itself.\n\nROOMS FEATURES AND AMENITIES\nUpper Level\n\nBedroom 1: Master Suite: King size bed, Ensuite bathroom, Television, Private Terrace overlooking the pool & sea.\n\nBedroom 2: Master II: King size bed, Ensuite bathroom, Private Terrace overlooking the pool & sea.\n\nBedroom 3: Queen size bed, Ensuite bathroom with stand-alone shower, and private terrace overlooking the garden & sea.\n\nMain Level\n\nBedroom 4: Queen size bed + two twins beds, Ensuite bathroom with stand-alone shower, overlooking the garden.\n\nGuest House\n\nBedroom 5: King size bed, Ensuite bathroom with stand-alone shower, overlooking the garden.",
        "summary": "The Villa is located in Los Monteros, an area well-known to be the finest address on the east side of Marbella. Los Monteros is prized for its peaceful sophistication within a stroll from the finest dunes and beaches in the Marbella area, as well as the neighbouring Rio Real golf course, and the seaside promenade.",
        "transit": "- 10 km to Marbella\n- 20 km to Puerto Banús\n- 77 km to Malaga\n- 72 km to Gibraltar\n- 50 meters km to Monteros Beach\n- 5 Km to Nicky Beach\n- 73 km to Malaga Airport (AGP)"
    },
    "tierId": 0,
    "guestControls": {
        "allowsChildren": true,
        "allowsEvents": false,
        "allowsInfants": true,
        "allowsPets": false,
        "allowsSmoking": false,
        "personCapacity": 12,
        "structuredHouseRules": [
            "No pets",
            "No smoking, parties, or events",
            "Check-in is anytime after 5PM and check out by 10AM"
        ],
        "structuredHouseRulesWithTips": [
            {
                "key": "are_pets_allowed_as_host",
                "text": "No pets",
                "airmojiKey": "house_rules_no_pets"
            },
            {
                "key": "are_smoking_and_events_allowed",
                "text": "No smoking, parties, or events",
                "airmojiKey": "accomodation_home"
            },
            {
                "key": "check_in_time_and_check_out_time",
                "text": "Check-in is anytime after 5PM and check out by 10AM",
                "airmojiKey": "accomodation_keys"
            }
        ],
        "allowsNonChinaUsers": true
    },
    "hasSpecialOffer": false,
    "maxNights": 365,
    "minNights": 14
    //...
}
```

The **minimal** output of each business looks like this:

```
{
    "url": "https://www.airbnb.com/rooms/53169062",
    "airbnbId": 53169062,
    "name": "PLAYA AMANECER",
    "numberOfGuests": 4,
    "address": "Benajarafe, Andalucía, Spain",
    "roomType": "Entire guesthouse",
    "location": {
        "lat": 36.716,
        "lng": -4.203
    },
    "reviews": [
        {
            "author": {
                "firstName": "Chris",
                "hasProfilePic": true,
                "id": "159332062",
                "pictureUrl": "https://a0.muscache.com/im/pictures/user/ffd4e72b-b7e2-47f4-bb67-0d014b611483.jpg?aki_policy=profile_x_medium",
                "smartName": "Chris",
                "thumbnailUrl": "https://a0.muscache.com/im/pictures/user/ffd4e72b-b7e2-47f4-bb67-0d014b611483.jpg?aki_policy=profile_small"
            },
            "comments": "Hidden gem beautiful accommodation wonderful host and Cintra was an amazing helpful person <br/>Restaurants are good supermarkets in easy reach but I recommend a car",
            "createdAt": "2022-07-16T11:48:15Z",
            "id": "672223576895779524",
            "collectionTag": null,
            "rating": 5,
            "recipient": {
                "firstName": "Jose Manuel",
                "hasProfilePic": true,
                "id": "258977392",
                "pictureUrl": "https://a0.muscache.com/im/pictures/user/2036c645-cdd4-49fa-98fa-71b44a903b85.jpg?aki_policy=profile_x_medium",
                "smartName": "Jose Manuel",
                "thumbnailUrl": "https://a0.muscache.com/im/pictures/user/2036c645-cdd4-49fa-98fa-71b44a903b85.jpg?aki_policy=profile_small"
            },
            "response": null,
            "localizedDate": "July 2022",
            "localizedReview": null
        }
    ],
    "pricing": {
        "rate": {
            "amount": 16216,
            "is_micros_accuracy": false
        }
    },
    "photos": [
        "https://a0.muscache.com/im/pictures/83f34263-ecc8-4495-a290-acd8418edf79.jpg?aki_policy=large",
        "https://a0.muscache.com/im/pictures/44d71427-9377-4c4b-908b-3e2aa4e8b826.jpg?aki_policy=large",
        "https://a0.muscache.com/im/pictures/327ce732-9001-4409-871c-b3c4afe9dc6e.jpg?aki_policy=large",
        "https://a0.muscache.com/im/pictures/51557eb0-7363-45c9-b8a2-e010620fb2a9.jpg?aki_policy=large"
    ],
    "amenities": [
        "Wifi",
        "Kitchen",
        "Dedicated workspace",
        "Air conditioning",
        "Hair dryer",
        "Iron",
        "Heating",
        "Hangers",
        "Essentials",
        "Washer",
        "TV",
        "Free street parking",
        "First aid kit",
        "Fire extinguisher",
        "Private entrance",
        "Children’s books and toys",
        "Pack ’n play/Travel crib",
        "Room-darkening shades",
        "Hot water",
        "Bed linens",
        "Microwave",
        "Coffee maker",
        "Refrigerator",
        "Dishwasher",
        "Dishes and silverware",
        "Cooking basics",
        "Oven",
        "Patio or balcony",
        "Backyard",
        "Luggage dropoff allowed",
        "Long term stays allowed",
        "Waterfront",
        "Outdoor dining area",
        "Toaster",
        "Outdoor furniture",
        "Freezer",
        "Board games",
        "Drying rack for clothing",
        "Clothing storage",
        "Wine glasses"
    ],
    "city": "malaga",
    "country": "spain",
    "bedrooms": "2",
    "monthChecked": null,
    "yearChecked": null
}
```