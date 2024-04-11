# TrophyTracker Group Meetings

## Online Meeting - January 21, 2024
**Members Attended:**
- Pierre Tawfik
- Venkat Yenduri
- Zavaar Shah
- Yusef Turfe
- Alberto Cervantes
- Sukrut Nadigotti

**Topics:**
- Initial project overview and objectives.
- Establishment of roles and responsibilities.
- Discussion on project milestones and deadlines.

## Online Meeting - January 24, 2024
**Members Attended:**
- Pierre Tawfik
- Venkat Yenduri
- Zavaar Shah
- Yusef Turfe
- Alberto Cervantes
- Sukrut Nadigotti

**Topics:**
- Review of functional requirements including user registration, authentication, and profile management.
- Discussion on OAuth integration for user registration.

## Online Meeting - January 26, 2024
**Members Attended:**
- Pierre Tawfik
- Venkat Yenduri
- Zavaar Shah
- Yusef Turfe
- Sukrut Nadigotti

**Topics:**
- Design and architecture of REST API endpoints for CRUD operations.
- Planning for search and filter capabilities implementation.

## Online Meeting - January 31, 2024
**Members Attended:**
- Pierre Tawfik
- Venkat Yenduri
- Zavaar Shah
- Yusef Turfe
- Alberto Cervantes
- Sukrut Nadigotti

**Topics:**
- Detailed review of non-functional requirements including application security, performance, and accessibility.
- Strategies for application maintainability and scalability.

## In-Person Meeting - February 7, 2024
**Members Attended:**
- Pierre Tawfik
- Venkat Yenduri
- Zavaar Shah
- Yusef Turfe
- Alberto Cervantes
- Sukrut Nadigotti

**Topics:**
- Integration with third-party services and external systems.
- Discussion on serverless architecture support and business logic customization.

## Online Meeting - February 11, 2024
**Members Attended:**
- Pierre Tawfik
- Zavaar Shah
- Sukrut Nadigotti
- Venkat Yenduri

**Topics:**
- User feedback mechanism and issue tracking.
- Preparations for usability and performance testing.

## Online Meeting - February 14, 2024
**Members Attended:**
- Pierre Tawfik
- Venkat Yenduri
- Zavaar Shah
- Sukrut Nadigotti

**Topics:**
- Final review of project requirements before development phase.
- Assignment of tasks for upcoming sprint.

## Online Meeting - Febuary 23, 2024
**Members Attended:**
- Sukrut Nadigotti
- Venkat Yenduri
- Zavaar Shah
- Pierre Tawfik
- Yusef Turfe
- Alberto Cervantes

**Topics:**
- **Interacting with Achievements**: Current work on functionalities like liking, commenting, viewing, editing, and deleting achievements.

- **Interacting with Games**: Discussion on whether to create more pre-defined games in addition to existing ones like Fortnite and GTA V.

- **Steam OAuth Provider**: 
    - Implementation using [@hyperplay/next-auth-steam](https://www.npmjs.com/package/@hyperplay/next-auth-steam) for user authentication through Steam.
    - Exploration of various Steam API endpoints:
        - [Steam Web API Documentation](https://developer.valvesoftware.com/wiki/Steam_Web_API#Formats)
        - Retrieving a list of all Steam games: [GetAppList API](https://api.steampowered.com/ISteamApps/GetAppList/v0002/)
        - Obtaining user information: [ResolveVanityURL API](https://api.steampowered.com/ISteamUser/ResolveVanityURL/v0001/?key=key_here&vanityurl=uname_here)
        - Accessing game image banners (example with GTA V): [Game Banner URL](https://cdn.cloudflare.steamstatic.com/steam/apps/271590/hero_capsule.jpg)
        - Fetching Steam user achievements: [GetPlayerAchievements API](https://api.steampowered.com/ISteamUserStats/GetPlayerAchievements/v0001/?appid=game_id&key=steam_api_key&steamid=76561197972495328)
        - Global achievement percentages: [GetGlobalAchievementPercentagesForApp API](https://developer.valvesoftware.com/wiki/Steam_Web_API#GetGlobalAchievementPercentagesForApp_.28v0002.29)
        - Obtaining Steam API key: [Steam Community Forum Post](https://steamcommunity.com/discussions/forum/1/5077247524960444296/)

- **Steam Integration Strategies**: Discussion on cataloging/indexing Steam data and the extent of data cataloging.

- **Achievement Viewing and Sorting**: Implementing features for sorting achievements by author, game, etc.

- **Moderation Tools**: Introduction of the UserSettings schema for managing user roles and preferences.

- **Website Content Development**: Assigning Yusef and Alberto to work on the content for the home page and about page.

## Online Meeting - February 29, 2024
**Members Attended:**
- Sukrut Nadigotti
- Venkat Yenduri
- Zavaar Shah
- Pierre Tawfik
- Yusef Turfe
- Alberto Cervantes

**Topics:**
- **System Architecture for Games**: Planning the general system architecture for adding and using new game features.

- **Steam OAuth Provider**: Continuing efforts to implement user authentication through Steam using `@hyperplay/next-auth-steam`. Consideration of alternatives due to potential complexity.

- **Moderation Tools**: Discussion on the creation of moderation tools with a focus on a user role hierarchy. Likely implementation involves a separate collection of roles, distinct from the user profile.

- **Website Content Development**: Efforts to fill out content for the home page and about page. Open for anyone seeking tasks.

- **Achievement Viewing and Sorting**: Planning for features that allow sorting achievements by author, game, etc.

- **General Steam rest API integration**: This may be harder than initially planned because of how poorly documented the api is from further research.


## Online Meeting - March 8, 2024
**Members Attended:**
- Sukrut Nadigotti
- Venkat Yenduri
- Zavaar Shah
- Pierre Tawfik
- Yusef Turfe
- Alberto Cervantes

**Topics:**
- **Interacting with Achievements**: Current work on functionalitie ~~liking, commenting, viewing~~, editing, and deleting achievements. Zavaar will finish this up. 

- **Interacting with Games**: Discussion on whether to create more pre-defined games in addition to existing ones. Users will be able to add their own games.
 - We will most likely be using https://rawg.io/ for game indexing as they have a lot of useful data and a generous API plan. **TODO**.

- **Steam OAuth Provider**: 
    - Implementation using [@hyperplay/next-auth-steam](https://www.npmjs.com/package/@hyperplay/next-auth-steam) for user authentication through Steam.
    - Exploration of various Steam API endpoints (will transition to rawg.io)

- **Steam Integration Strategies**: Discussion on cataloging/indexing Steam (now rawg.io) data and the extent of data cataloging. Zavaar will start to work on data ingesting w/ creating games.

- **Achievement Viewing and Sorting**: Implementing features for sorting achievements by author, game, etc. **In planning**.

- **Unit-testing**: Need to setup unit tests for database (or backend) and e2e testing for the frontend to make sure website functions correctly. **Anyone can pick this up.**

- **Contact page**: Setup a working contact page. Form submit data to database? or could send to a discord webhook and reply through email?. **Anyone can pick this up** - planning is needed for this.

- **Moderation Tools**: Introduction of the UserSettings schema for managing user roles and preferences. **In planning**.

- **Website Content Development**: Assigning Yusef and Alberto to work on the content for the home page and about page. **TODO**.

## Online Meeting - March 15, 2024
**Members Attended:**
- Sukrut Nadigotti
- Venkat Yenduri
- Zavaar Shah
- Pierre Tawfik
- Yusef Turfe
- Alberto Cervantes

What I've done over the break:

- completed achievements (liking, commenting [creating, editing, and deleting comments], deleting.

- Completed library (formally known as Games). 

	- The library is essentially a collection of user-added games directly from Steam. All the data is provided via Steam API.

	- Library items (or games) can only be added by logged in users.

	- Library items are not on a per-user basis, it's sitewide.

	- Achievements can only have games from the library

- Modified some of the other schemas when refactoring.

- other small issues like page-wide caching breaking stuff, minor cosmetic issues), proper time stamping.
 
- Still have issues around the mongodb connection pooling.

- also I need to figure out why forcing static on a page ruins the functionality for client components.

	- to me, it seems like forcing static ruins the session provider so sessioning in client components on a static page works 70% of the time. As of now, I am forcing dynamic behavior rather than caching but this isn't a good use of resources and undermines the use of next.js

- TODO (stuff that other people should do):

	- Steam login integration w/next.js. there is an npm package https://www.npmjs.com/package/@hyperplay/next-auth-steam that can facilitate this easily. I already have an api key so just let me know!

	- Proper unit-testing for both frontend (e2e testing) and backend (jest would work). Backend tests can validate db schemas, db queries, and server actions.

	- **Achievement Viewing and Sorting**: Implementing features for sorting achievements by author, game, etc. 
	- **Contact page**: Setup a working contact page. Form submit data to database? or could send to a discord webhook and reply through email?. **Anyone can pick this up** - planning is needed for this.

	- **Moderation Tools**: Introduction of the UserSettings schema for managing user roles and preferences. **In planning**.

	- **Website Content Development**: Fill out the about us page and the home page. These are still full of boilerplate content.

## Online Meeting - April 1, 2024

**Members Attended:**
- Sukrut Nadigotti
- Venkat Yenduri
- Zavaar Shah
- Pierre Tawfik
- Yusef Turfe
- Alberto Cervantes

Discussed the following:

- Started creating product backlog items.
- TODO: Users page for viewing an dediting user profiles.
- TODO: Achievement sorting based on **game**, **author**, or **genre**.
- TODO: User moderation tooling.

## Online Meeting - April 10, 2024

**Members Attended:**
- Sukrut Nadigotti
- Venkat Yenduri
- Zavaar Shah
- Pierre Tawfik
- Yusef Turfe
- Alberto Cervantes

Discussed the following:

Finish the entire project by end of week:
- Add all of our unit tests (for asmt 6)
- User moderation (user role integration) - any moderator can delete ALL comments, posts, etc.
- Fix caching issues for pages.
