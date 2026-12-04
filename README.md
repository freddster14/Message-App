# Message-App
Full-stack messaging application showcasing WebSocket-based real-time communication, dual authentication strategy for cross-origin security, and cursor-based pagination.
👉 [View deployed app](https://message-app-xi-two.vercel.app/)

<div align="center">
  <img src="./client/public/message-app.png" width="50%" />
</div>

## Features

**Real-Time Chats**
- Send and receive messages instantly
- Scroll through conversation history
- Leave conversations at any time

**Connection-Based Messaging**
- Search for users and send chat invitations
- Accept or decline connection requests
- Only message users you've mutually connected with

**Flexible Group Chats**
- Create group chats with your known users
- Add members to existing groups
- Anyone can add members to group chats

## Technical Highlights

**Real time messages with Socket.io**
- Implements room-based broadcasting for chat isolation
- Dual authentication (cookies for REST, tokens for WebSocket)

**CI/CD with Github Actions**
- Automated test on every push
- Branch protection prevents deploying broken code

**Integration Testing**
- 20+ test suite covering authentication, messaging, invites, and group chats
- Automated tests run on every commit via CI/CD

**Blog Post**
👉 [View Blog](https://dev.to/freddster14/solving-cross-origin-cookies-54j8)

## Benchmarking

### Offset Vs Cursor Pagination

<table>
  <tr>
    <th colspan="1" align="center"></th>
    <th colspan="2" align="center">First Page</th>
    <th colspan="2" align="center">10k</th>
    <th colspan="2" align="center">100k</th>
    <th colspan="2" align="center">900k</th>
  </tr>
  <tr>
    <th></th>
    <th>Execution Time</th>
    <th>Rows Read</th>
    <th>Execution Time</th>
    <th>Rows Read</th>
    <th>Execution Time</th>
    <th>Rows Read</th>
    <th>Execution Time</th>
    <th>Rows Read</th>
  </tr>
  <tr>
    <th>OFFSET</th>
    <td align="center">0.096 ms</td>
    <td align="center">20</td>
    <td align="center">4.55 ms</td>
    <td align="center">10,020</td>
    <td align="center">28.61 ms</td>
    <td align="center">100,020</td>
    <td align="center">217.08 ms</td>
    <td align="center">900,020</td>
  </tr>
  <tr>
    <th>CURSOR</th>
    <td align="center">0.062 ms</td>
    <td align="center">21</td>
    <td align="center">0.22 ms</td>
    <td align="center">21</td>
    <td align="center">0.167 ms</td>
    <td align="center">21</td>
    <td align="center">0.185 ms</td>
    <td align="center">21</td>
  </tr>
</table>

I achieved these numbers by using PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)` to get the execution plan and run time of the queries given the depth of the chat.
Measured with one chat in the database with 100% selectivity. Meaning all of the messages the database read were from this one chat.
The idea behind my tests was to show the real output of my application that proves that using cursor instead of offset is quicker to fetch data when it is deep pagination.
The theory was offset keeps track of the amount of messages that are already grabbed, it walks through the depth by reading and discarding each row. On the other hand, cursor uses the id of the last message read in my application, it will seek that id.
In PostgreSQL, a B-tree is created for its primary key and pairing it with cursor makes my query times quicker. It fetches with a time complexity of O(log N + K). N representing the amount of all messages in the database. K represents the data that will be returned. While Offset's time complexity is O(n + K), n being the depth. When you need to go through over 1 million messages cursor pagination goes through a few levels to grab the next set of rows while offset needs to walk to all of the rows to grab the next set.
Given the numbers, querying with cursor is about 1,200x faster and about 43,000x fewer rows read at a depth of 900k.

## Quick Start

### Prerequisites
- Node.js
- PostgreSQL database

### Setup
1. Clone and install dependencies
2. Configure environment variables (see `.env.example`)
3. Run database migrations
4. Start backend and frontend

For detailed setup instructions, see [SETUP.md](./SETUP.md)
