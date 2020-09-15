## Thought Dumps
1. jackbox model for server channel and user initialisation
- Server generates room code
- When users join, have them enter a nickname
- Nickname acts as uid for each user in that room
- If a user disconnects and reconnects with the same name, give them their old state

2. set an activity timeout
- We will have to be quite careful about garbage collection

3. do we want pass and play?

## Class Diagram
### Server
| Name | Type | Description |
| ---- | ---- | ----------- |
| rooms | Array<Room> | List of all the current rooms in the server |
| Content Cell  | Content Cell  | |

![class-diagram](https://user-images.githubusercontent.com/28850773/93211919-7813b780-f794-11ea-8aae-dccfcd2ebbee.png)