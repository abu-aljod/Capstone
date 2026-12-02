# Capstone Proposal

## Overview

This project will be a website that makes planning events more flexible, easier and more organized. When a host creates an event, they choose what kind it is, and the app shows only the tools that event needs. Everything stays in one place, so guests always know what is happening and what is expected of them. The users will be friends, families, students and community groups who organize events together. I will build the site with HTML, CSS, JavaScript and React so it works well on phones and computers.

## What Makes It Unique
Inviting people is the easy part of an event; the hard part starts after "I'll be there." Who is driving? Who is bringing the food? Where do out-of-town guests stay? When do we leave? Usually the answers are buried in a group chat, and someone ends up without a ride, empty-handed, or lost. My app is different because it understands that not every event is the same: the host chooses the type of event, and the app shapes itself around it. For a family lunch, it organizes rides by neighborhood, lets guests claim what to bring with a link to where to get it, and reminds them if something is missing. For a wedding, guests don't need to carry anything, so they get a map, nearby activities and hotel suggestions instead. Rather than making every event fit one app, the app fits the event, so guests arrive knowing exactly what to do and hosts get to enjoy their event instead of chasing people in a group chat.

## Functionality
**For all users:** sign up and log in, a home page showing what to do next, an events page (invited and hosting shown separately), and a profile.

**Hosts:** create an event, choose its type, invite people, set neighborhoods, list items needed (if the event needs that), build the schedule, and send reminders.

**If the event is a group event and each guest has a commitment:** guests RSVP and say if they need a ride or can give one. The host sets neighborhoods, so drivers and passengers from the same area can match up. Guests volunteer for items from the host's list and mark them once brought, and each item has a link with suggestions for where to get it. If an item isn't marked, the guest and the host get a reminder that this item needs to be brought and still is not. On the day, everyone sees a step-by-step schedule with set times so everyone knows what to do and when.

**Bigger events where most commitments are on the host side:** guests aren't asked to bring things or arrange rides. Instead, they see the event details and the location on a map, an "activities around" section with suggestions based on the location so they can make their own plan, and hotel suggestions if they are coming from outside the area. On the day of the event, they could see a schedule for every part of the event.

## User Flow
**Host:** log in → create event → choose type → add details and location → invite people → (for collaborative events) list the items needed and set guests neighborhoods for rides → (host-and-guests events) create a detailed invitation and provide the location → build the schedule → submit → track responses.

**Guest:** receive invitation → see details and location → choose going or not going → (small event) say if they need or can give a ride, then volunteer for an item → (large event) view the map, activities and hotels and make their own plan around the event → on the day, follow the schedule.

## Database Schema
I will keep track of the following information, and each piece connects to an event or a user:

| Table | What it stores |
|---|---|
| users | name, email, password (stored securely), neighborhood, whether they have a car |
| events | host, title, event type, date, time, location, description |
| event_neighborhoods | the neighborhoods the host sets for an event |
| invitations | which user is invited to which event, and their response |
| ride_offers | event, driver, neighborhood, seats, pickup spot, departure time |
| ride_requests | passenger, which ride offer, status (pending, accepted, declined) |
| items | event, item name, link for where to get it, who volunteered, whether it was brought |
| schedule_steps | event, time, what to do |
| reminders | which user, which event or item, message, when it was sent |

One user can host many events, and many users can be invited to many events. Each event has its own rides, items and schedule. For large events, the map, activities and hotels come from outside APIs and don't need to be stored.

## Possible API Issues
**My own API:** forms could send empty or incorrect information, so I need to check it before saving. I need to make sure people can only do what they're allowed to, such as a guest not being able to edit the host's schedule. Two passengers could request the last seat at the same time, so seat counts need careful handling. When an event is deleted, its rides, items and schedule need to be removed with it.

**Outside APIs (maps, nearby activities, hotels):** free versions limit how many requests I can make, results can be missing or inaccurate in smaller areas, and services can be slow or go down. Different APIs also return information in different formats. The site will show a clear message instead of breaking when an API fails, and item shopping links will be suggestions that can't break the page if they stop working.

## Information I Need to Secure
- Passwords, stored in protected form and never as plain text
- Personal details like email, neighborhood and contact information shared for rides, visible only to matched drivers and passengers
- Event details and locations, visible only to invited people
- Host-only actions like editing the event, assigning items and sending reminders
- API keys, kept out of the code that people can see

## Features I Might Add
- Automatic ride matching
- A schedule whose times adjust to travel time
- A shared photo and notes page after the event

## Why I Chose This
Planning events isn't the same every time, and the tools shouldn't be either. This project will help people avoid the common problems of rides, forgotten items and unclear plans. It will also let me practice the skills I've learned, put them together, and improve my abilities as a programmer.
