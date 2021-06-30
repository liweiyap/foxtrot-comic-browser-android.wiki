# Firebase

## Initial Idea

The first user of the app scrapes the website and then pushes all scraped strip entries into the Firebase database. Subsequent users of the app only have to fetch the strip entries from the Firebase database, without spending time scraping.

## Awkwardness

Locally, we have to store each user's favourited strips. It is more feasible to do so using an SQLite database via Room, rather than using an `ArrayList` in the `SharedPreferences` (?) This means that we maintain two separate databases that are largely the same (except for the fact that the local database has an additional column for storing a `Boolean` variable for whether or not the strip is a Favourite).

## Cost

I probably won't use Firebase after all because of the costs involved in making use of the cloud.

### Links

* https://firebase.google.com/pricing
* https://firebase.google.com/docs/firestore/quotas

Note that there are two kinds of databases: **Cloud Firestore** and **Realtime Database**.