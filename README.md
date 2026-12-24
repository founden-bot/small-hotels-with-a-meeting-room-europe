# Small Hotels in Europe with a Meeting Room (Open Dataset)

767 hotels with 150 bedrooms or fewer in 60 European cities that say, on their own website, that a group can have a room there to meet or work in. For a small company that brings its people together for two or three days: beds and a room to work in, in one house. [Boutiqo](https://boutiqo.co/team-offsite-hotels) read the websites of 2,169 small hotels in December 2026.

- By city and number of people, with one form that asks up to six hotels for a price: https://boutiqo.co/team-offsite-hotels
- In German: https://boutiqo.co/de/kleine-tagungshotels
- In French: https://boutiqo.co/fr/hotels-seminaire-residentiel
- In Dutch: https://boutiqo.co/nl/heidag-met-overnachting
- What a meeting day costs, from the prices these hotels publish: https://boutiqo.co/blog/what-a-meeting-day-costs-in-a-small-hotel
- For AI assistants: the tool `search_european_boutique_hotels` with `meeting_room: true` and `people` at `https://boutiqo.co/api/mcp`

## What we found

| | Hotels |
|---|---:|
| Websites read | 2,169 |
| Have a room a group can meet in | 767 |
| of these, state how many bedrooms | 531 |
| of these, state how many people the room holds | 513 |
| state both, and hold 8 people | 348 |
| state both, and hold 12 people | 323 |
| state both, and hold 25 people | 191 |
| say the room has daylight | 265 |
| say there is a screen or projector | 396 |
| say lunch or catering comes with a meeting | 334 |
| publish a price | 47 |

"Hold 12 people" means 12 bedrooms or more and 12 seats at tables or more. Where a hotel only gives a number for chairs in rows, half of it is counted, because tables take the space.

## Files

- `hotels.csv`: one row per hotel, with its bedrooms, the most people who can sit at tables in one of its rooms, daylight, screen, lunch, a price where it publishes one, one sentence in its own words and the page it was read on.
- `meeting_rooms.csv`: one row per room the hotel describes, with the people it holds in which set-up and its floor area.
- `cities.csv`: all 60 cities, with the number of websites read and hotels found.

An empty field means we did not find it on the hotel's website. It does not mean no.

## Cities with twelve or more

| City | Hotels with a meeting room | Hold 12 people by their own numbers | Websites read |
|---|---:|---:|---:|
| [Barcelona](https://boutiqo.co/cities/barcelona/where-to-stay/team-offsite) | 37 | 14 | 75 |
| [Paris](https://boutiqo.co/cities/paris/where-to-stay/team-offsite) | 37 | 17 | 100 |
| [Milan](https://boutiqo.co/cities/milan/where-to-stay/team-offsite) | 31 | 11 | 72 |
| [Prague](https://boutiqo.co/cities/prague/where-to-stay/team-offsite) | 31 | 18 | 69 |
| [Rome](https://boutiqo.co/cities/rome/where-to-stay/team-offsite) | 30 | 14 | 83 |
| [Krakow](https://boutiqo.co/cities/krakow/where-to-stay/team-offsite) | 29 | 14 | 46 |
| [London](https://boutiqo.co/cities/london/where-to-stay/team-offsite) | 28 | 11 | 74 |
| [Vienna](https://boutiqo.co/cities/vienna/where-to-stay/team-offsite) | 26 | 16 | 73 |
| [Budapest](https://boutiqo.co/cities/budapest/where-to-stay/team-offsite) | 23 | 12 | 57 |
| [Florence](https://boutiqo.co/cities/florence/where-to-stay/team-offsite) | 21 | 9 | 75 |
| [Munich](https://boutiqo.co/cities/munich/where-to-stay/team-offsite) | 21 | 7 | 62 |
| [Lisbon](https://boutiqo.co/cities/lisbon/where-to-stay/team-offsite) | 20 | 8 | 76 |
| [Amsterdam](https://boutiqo.co/cities/amsterdam/where-to-stay/team-offsite) | 19 | 7 | 65 |
| [Bologna](https://boutiqo.co/cities/bologna/where-to-stay/team-offsite) | 18 | 7 | 25 |
| [Salzburg](https://boutiqo.co/cities/salzburg/where-to-stay/team-offsite) | 17 | 6 | 42 |
| [Athens](https://boutiqo.co/cities/athens/where-to-stay/team-offsite) | 16 | 3 | 65 |
| [Berlin](https://boutiqo.co/cities/berlin/where-to-stay/team-offsite) | 15 | 6 | 37 |
| [Cologne](https://boutiqo.co/cities/cologne/where-to-stay/team-offsite) | 15 | 6 | 38 |
| [Madrid](https://boutiqo.co/cities/madrid/where-to-stay/team-offsite) | 15 | 4 | 31 |
| [Palma de Mallorca](https://boutiqo.co/cities/palma-de-mallorca/where-to-stay/team-offsite) | 15 | 5 | 44 |
| [Copenhagen](https://boutiqo.co/cities/copenhagen/where-to-stay/team-offsite) | 14 | 4 | 23 |
| [Zurich](https://boutiqo.co/cities/zurich/where-to-stay/team-offsite) | 13 | 5 | 25 |
| [Bruges](https://boutiqo.co/cities/bruges/where-to-stay/team-offsite) | 12 | 6 | 27 |
| [Split](https://boutiqo.co/cities/split/where-to-stay/team-offsite) | 12 | 6 | 37 |
| [Stockholm](https://boutiqo.co/cities/stockholm/where-to-stay/team-offsite) | 12 | 8 | 20 |
| [Venice](https://boutiqo.co/cities/venice/where-to-stay/team-offsite) | 12 | 1 | 76 |

## How it was read

A hotel counts only on its own statement that a group can have a room there. A lounge or a desk corner open to every guest does not count, nor does a room at a sister hotel. We did not visit the hotels, and a website can be out of date: ask for the price, the set-up and the cancellation terms in writing.

A correction is welcome as an issue here or at hello@boutiqo.co.

## License

Compiled by Boutiqo (https://boutiqo.co). Free to use and quote with a link to Boutiqo. The quoted sentences belong to the hotels.
