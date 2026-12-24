# Small Hotels in Europe with a Meeting Room (Open Dataset)

816 small hotels in 60 European cities (any known to have more than 150 bedrooms are left out) that say, on their own website, that a group can have a room there to meet or work in. For a small company that brings its people together for two or three days: beds and a room to work in, in one house. [Boutiqo](https://boutiqo.co/team-offsite-hotels) read the websites of 2,166 small hotels in December 2026.

- By city and number of people, with one form that asks up to six hotels for a price: https://boutiqo.co/team-offsite-hotels
- In German: https://boutiqo.co/de/kleine-tagungshotels
- In French: https://boutiqo.co/fr/hotels-seminaire-residentiel
- In Dutch: https://boutiqo.co/nl/heidag-met-overnachting
- What a meeting day costs, from the prices these hotels publish: https://boutiqo.co/blog/what-a-meeting-day-costs-in-a-small-hotel
- For AI assistants: the tool `search_european_boutique_hotels` with `meeting_room: true` and `people` at `https://boutiqo.co/api/mcp`

## What we found

| | Hotels |
|---|---:|
| Websites read | 2,166 |
| Have a room a group can meet in | 816 |
| of these, state how many bedrooms | 589 |
| of these, state how many people the room holds | 595 |
| state both, and hold 8 people | 426 |
| state both, and hold 12 people | 397 |
| state both, and hold 25 people | 248 |
| say the room has daylight | 289 |
| say there is a screen or projector | 413 |
| say lunch or catering comes with a meeting | 345 |
| publish a price | 77 |

"Hold 12 people" means 12 bedrooms or more and 12 seats at tables or more. Where a hotel only gives a number for chairs in rows, half of it is counted, because tables take the space.

## Files

- `hotels.csv`: one row per hotel, with its bedrooms, the most people who can sit at tables in one of its rooms, daylight, screen, lunch, a price where it publishes one, one sentence in its own words and the page it was read on.
- `meeting_rooms.csv`: one row per room the hotel describes, with the people it holds in which set-up and its floor area.
- `cities.csv`: all 60 cities, with the number of websites read and hotels found.

An empty field means we did not find it on the hotel's website. It does not mean no.

## Cities with twelve or more

| City | Hotels with a meeting room | Hold 12 people by their own numbers | Websites read |
|---|---:|---:|---:|
| [Paris](https://boutiqo.co/cities/paris/where-to-stay/team-offsite) | 39 | 22 | 100 |
| [Barcelona](https://boutiqo.co/cities/barcelona/where-to-stay/team-offsite) | 38 | 19 | 74 |
| [Milan](https://boutiqo.co/cities/milan/where-to-stay/team-offsite) | 34 | 16 | 72 |
| [London](https://boutiqo.co/cities/london/where-to-stay/team-offsite) | 32 | 16 | 74 |
| [Prague](https://boutiqo.co/cities/prague/where-to-stay/team-offsite) | 32 | 19 | 69 |
| [Rome](https://boutiqo.co/cities/rome/where-to-stay/team-offsite) | 31 | 15 | 83 |
| [Krakow](https://boutiqo.co/cities/krakow/where-to-stay/team-offsite) | 29 | 17 | 46 |
| [Vienna](https://boutiqo.co/cities/vienna/where-to-stay/team-offsite) | 29 | 19 | 73 |
| [Budapest](https://boutiqo.co/cities/budapest/where-to-stay/team-offsite) | 24 | 19 | 57 |
| [Lisbon](https://boutiqo.co/cities/lisbon/where-to-stay/team-offsite) | 24 | 12 | 76 |
| [Florence](https://boutiqo.co/cities/florence/where-to-stay/team-offsite) | 23 | 10 | 75 |
| [Munich](https://boutiqo.co/cities/munich/where-to-stay/team-offsite) | 21 | 8 | 62 |
| [Amsterdam](https://boutiqo.co/cities/amsterdam/where-to-stay/team-offsite) | 19 | 9 | 65 |
| [Bologna](https://boutiqo.co/cities/bologna/where-to-stay/team-offsite) | 19 | 9 | 25 |
| [Salzburg](https://boutiqo.co/cities/salzburg/where-to-stay/team-offsite) | 18 | 9 | 42 |
| [Athens](https://boutiqo.co/cities/athens/where-to-stay/team-offsite) | 17 | 4 | 65 |
| [Cologne](https://boutiqo.co/cities/cologne/where-to-stay/team-offsite) | 17 | 9 | 38 |
| [Madrid](https://boutiqo.co/cities/madrid/where-to-stay/team-offsite) | 17 | 4 | 31 |
| [Berlin](https://boutiqo.co/cities/berlin/where-to-stay/team-offsite) | 16 | 6 | 37 |
| [Dublin](https://boutiqo.co/cities/dublin/where-to-stay/team-offsite) | 15 | 10 | 33 |
| [Palma de Mallorca](https://boutiqo.co/cities/palma-de-mallorca/where-to-stay/team-offsite) | 15 | 5 | 44 |
| [Venice](https://boutiqo.co/cities/venice/where-to-stay/team-offsite) | 15 | 2 | 76 |
| [Copenhagen](https://boutiqo.co/cities/copenhagen/where-to-stay/team-offsite) | 14 | 4 | 23 |
| [Lyon](https://boutiqo.co/cities/lyon/where-to-stay/team-offsite) | 13 | 7 | 24 |
| [Seville](https://boutiqo.co/cities/seville/where-to-stay/team-offsite) | 13 | 6 | 45 |
| [Split](https://boutiqo.co/cities/split/where-to-stay/team-offsite) | 13 | 7 | 37 |
| [Stockholm](https://boutiqo.co/cities/stockholm/where-to-stay/team-offsite) | 13 | 10 | 20 |
| [Zurich](https://boutiqo.co/cities/zurich/where-to-stay/team-offsite) | 13 | 5 | 25 |
| [Bruges](https://boutiqo.co/cities/bruges/where-to-stay/team-offsite) | 12 | 6 | 27 |

## How it was read

A hotel counts only on its own statement that a group can have a room there. A lounge or a desk corner open to every guest does not count, nor does a room at a sister hotel. We did not visit the hotels, and a website can be out of date: ask for the price, the set-up and the cancellation terms in writing.

A correction is welcome as an issue here or at hello@boutiqo.co.

## License

Compiled by Boutiqo (https://boutiqo.co). Free to use and quote with a link to Boutiqo. The quoted sentences belong to the hotels.
