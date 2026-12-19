# PieSocket

### Realtime communication, made easy as pie.

Developer SDKs, managed cloud infrastructure, and self-hosted servers
for building instant, bidirectional communication into web, mobile, and
IoT applications.

[Get Started](https://piehost.com/docs/3.0/piesocket-getting-started) ·
[Documentation](https://piehost.com/docs/3.0) ·
[Website](https://piehost.com/piesocket)

------------------------------------------------------------------------

## What is PieSocket?

PieSocket is a realtime communication platform that gives developers the
SDKs and server infrastructure to build live features into their
applications.

Use PieSocket's managed cloud or run your own self-hosted server. Either
way, you can add WebSocket-powered messaging, notifications, presence,
and realtime data exchange without building the entire realtime stack
from scratch.

## What can you build?

-   **Live chat and messaging**: power chat rooms, direct messages,
    and support experiences.
-   **Realtime notifications**: deliver in-app alerts and activity
    updates instantly.
-   **Presence**: show who's online and keep participant lists in
    sync.
-   **Collaborative applications**: synchronize shared state and user
    activity.
-   **Live dashboards**: stream metrics, events, and changing data
    without polling.
-   **Multiplayer experiences**: exchange low-latency events between
    connected clients.
-   **Realtime integrations**: connect your backend, services, and
    clients through events.

## SDKs and client libraries

Use an official SDK or connect with any standard WebSocket client.

  ---------------------------------------------------------------------------------------------------------
  Platform                            Repository / Guide
  ----------------------------------- ---------------------------------------------------------------------
  JavaScript                          [piesocket-js](https://github.com/piesocket/piesocket-js)

  Node.js                             [piesocket-nodejs](https://github.com/piesocket/piesocket-nodejs)

  Android / Java                      [piesocket-android](https://github.com/piesocket/piesocket-android)

  iOS / macOS / Swift                 [piesocket-swift](https://github.com/piesocket/piesocket-swift)

  Flutter                             [piesocket-flutter](https://github.com/piesocket/piesocket-flutter)

  React Native                        [React Native
                                      guide](https://piehost.com/docs/3.0/piesocket-getting-started)

  Laravel                             [Laravel Echo integration](https://piehost.com/docs/3.0/laravel-echo)

  Any WebSocket client                [WebSocket API](https://piehost.com/docs/3.0/websocket-api)
  ---------------------------------------------------------------------------------------------------------

See the [Getting Started
guide](https://piehost.com/docs/3.0/piesocket-getting-started) for
installation instructions and platform-specific examples.

## Choose how to run PieSocket

### Managed cloud

Get started quickly with PieSocket's managed realtime infrastructure.
Create a cluster, get your `apiKey` and `clusterId`, and connect using
an SDK.

[Create a PieSocket
cluster](https://piehost.com/docs/3.0/piesocket-getting-started)

### Self-hosted server

Need to run realtime infrastructure in your own environment? PieSocket
also offers a self-hosted server, so you can deploy and operate your own
cluster.

[Learn about self-hosted
PieSocket](https://piehost.com/docs/3.0/self-hosted-piesocket)

## Get started

1.  [Create an account and a PieSocket
    cluster](https://piehost.com/register).
2.  Find your `apiKey` and `clusterId` in the cluster dashboard.
3.  [Install the
    SDK](https://piehost.com/docs/3.0/piesocket-getting-started) for
    your platform.
4.  Connect, subscribe to a channel, and start exchanging events.

### JavaScript example

Install the SDK:

``` bash
npm i piesocket-js@7
```

Connect and subscribe to a channel:

``` javascript
import PieSocket from 'piesocket-js';

const pieSocket = new PieSocket({
  version: 4,
  clusterId: 'YOUR_CLUSTER_ID',
  apiKey: 'YOUR_API_KEY'
});

const channel = await pieSocket.subscribe('my-channel');

channel.listen('new_message', (data) => {
  console.log('Received:', data);
});

channel.publish('new_message', {
  message: 'Hello, realtime!'
});
```

For backend publishing, use the [REST
API](https://piehost.com/docs/3.0/piesocket-getting-started). Keep
secret credentials on your server and follow the recommended
authentication approach for production applications.

## Core capabilities

-   WebSocket-based realtime Pub/Sub
-   Client-to-client messaging
-   Backend-to-client event publishing
-   Channels and rooms
-   Presence and system events
-   SDKs for popular web and mobile platforms
-   REST API for backend integrations
-   Managed cloud and self-hosted deployment options

Explore the [PieSocket
documentation](https://piehost.com/docs/3.0/piesocket-getting-started)
for setup guides, API references, and next steps.

## Open source and contributions

This GitHub organization hosts official PieSocket SDKs, server software,
examples, and related developer tools.

Issues, bug reports, and pull requests are welcome. Before contributing:

1.  Check the relevant repository's contribution guidelines.
2.  Open an issue to discuss significant changes.
3.  Include reproduction steps for bug reports.
4.  Add tests or examples when changing behavior.

Please check each repository for its license and contribution
guidelines.

## Links

-   [Getting
    Started](https://piehost.com/docs/3.0/piesocket-getting-started)
-   [PieSocket Documentation](https://piehost.com/docs/3.0)
-   [WebSocket API](https://piehost.com/docs/3.0/websocket-api)
-   [WebSocket Tester](https://piehost.com/websocket-tester)
-   [Laravel Echo](https://piehost.com/docs/3.0/laravel-echo)
-   [Self-hosted
    PieSocket](https://piehost.com/docs/3.0/self-hosted-piesocket)
-   [Website](https://piesocket.com)
-   [GitHub organization](https://github.com/piesocket)

------------------------------------------------------------------------

**Realtime made easy as pie.**
