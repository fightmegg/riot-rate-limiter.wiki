**NB: This has not been implemented yet, and is documentation for an upcoming feature**

#### Motivation

Often you will have multiple servers / services interacting with the Riot API, and since the Riot API returns encrypted IDs based on your API Token, you will not be able to use multiple tokens (such as 1 per server). We will want to use the same API Token across all servers, however we need to make sure that each server is aware of the current rate limits imposed by the API. One way of doing this would just be to make the RateLimiter update its current limits on every response, however we can utilise Redis to store our rate-limiters resevoirs and counts, so that they can be shared across servers.


#### Usage

In order to use Redis as a shared global store, we must pass in our `Redis` instance into the constructor:

```ts
import Redis from "ioredis"

const redisInstance = new Redis({ ... });
const limiter = new RiotRateLimiter({ redis: redisInstance });
```

