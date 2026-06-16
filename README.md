[Eventbrite Event Scraper](https://apify.com/muscular_quadruplet/eventbrite-event-scraper?fpr=data)

Extract events from Eventbrite - dates, venues, prices, organizers.

## Features

- Search by city and category
- Get event details, dates, times
- Extract venue information
- Find ticket prices

## Input

```
{
  "location": "ny--new-york",
  "category": "music",
  "maxEvents": 50
}
```

## Output

```
{
  "title": "Jazz Night at Blue Note",
  "date": "2026-01-25",
  "time": "8:00 PM",
  "venue": "Blue Note Jazz Club",
  "address": "131 W 3rd St, New York",
  "price": "$35",
  "organizer": "Blue Note NYC",
  "url": "https://eventbrite.com/..."
}
```

## Location Format

Use `state--city` format:

- ny--new-york
- ca--los-angeles
- il--chicago
- tx--austin

## Categories

- music
- nightlife
- food-and-drink
- business
- arts
- sports
- health
- tech

## Usage with AI (MCP)

Connect to [mcp.apify.com](https://mcp.apify.com) and ask:

- "Find music events in New York this week"
- "Get business conferences in San Francisco"
- "List food festivals in Chicago"