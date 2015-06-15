Welcome to the garmr wiki! You are *welcome* here!

### What we're currently thinking about

#### Current Schema
- The information we currently store in the check-in sheet includes:
  - Name
  - BIDS Affiliation & Position
  - E-mail
  - Department
  - Check-in dates
    - An "X" for dates that the members came into BIDS, as recorded by people at the front desk. (Check-in but no check-out, prone to human error.)
- Additionally, we also get "Title", as well as an Application and a Faculty Sponsorship Letter from the membership application.

#### Personas
- As currently listed on the check-in sheets, our various BIDS affiliations include:
  - Senior Fellows
  - Fellows
  - Members
  - Student Members
  - Guests & Visitors
  - Guests attending events in the space
  - Members of the Data Science Collaborative

#### Signage & Documentation (In Progress)
- We want to be as transparent as possible, yet make it as painless as possible for people to sign in and out.
  - Sign-in "station", where people must put their name in (or tap their badge), which puts in all the information we need (will at least be more accurate and robust than the current implementation.
  - Allows easy change to check in guests, or to put guests into events (we should think about changing the schema here as well, e.g. do we really need event guess affiliation/department?)
- Badge vs. Pin
  - Badge - can just get a card reader, easy to sign in, everyone already has one (Cal ID)
  - Pin - harder to implement, long-range RFID? This will allow for easier sign-OUT, however. This can be opt-in, in addition to the sign-in station.
- Essentially, need to somehow convince people coming in that they have to sign in (or switch to one of the more automated ways) through the signage.

#### Procedure (In Progress)
- Hopefully can connect this to Google Sheets (or whatever else that can update in real-time), so the front desk staff can monitor and enforce sign-in.
- Essentially the same as current procedure, but the front desk does not have to manually input data on people coming in, simply monitor it.

#### Things that should stay informal

 - Who specifically is in the space?
 - Are there BIDS fellows who aren't showing up?
 - How can we make this a space that our Fellows want to use?

#### Example report

This seems reasonable to the current planning team. What do others think?

|                    | Unique Individuals | Unique Organizations  |
| ------------------ |:------------------:| :-------------------: |
| Academic - non UCB | 7                  | 7                     |
| Foundation         | 2                  | 1                     |
| Industry           | 19                 | 14                    |
| LBNL               | 11                 | 6                     |
| UC Berkeley        | 173                | 54                    |
| UCOP               | 4                  | 1                     |
| **Total**          | 216                | 83                    |
