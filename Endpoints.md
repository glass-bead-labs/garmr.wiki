Can also be found by looking at garmr/view.py.

##For Humans
(Anything labeled @App.html)

###Regular Guests
`/`: sign-in for guests  
`/guests/view`: view guests

###Events
`/events/new`: make new event  
`/events/view`: view events (also includes links for each event's "new guest" and "view guests" pages

###Event Guests
`/events/{eventID}/new-guest`: sign-in for event guests  
`/guests-by-event/{eventID}/view`: view guests for events

##For Computers
(Anything labeled @App.json)

`/guest/{guestID}`: data for a guest  
`/guests`: data for guests (default 10 at a time)  
`/guests-by-event/{eventID}`: data for guests for events (default 10 at a time)
`/events/{id}`: data for event  
`/events`: data for events (default 10 at a time)  
`/guests/add`: add new guest  
`/events/add`: add new event  
