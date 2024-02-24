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

