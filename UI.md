The UI is built with React + Vite.
 - [Repo](https://github.com/bretten/mlb-the-show-forecaster-ui)
 - [Docs](https://github.com/bretten/mlb-the-show-forecaster-ui/wiki)

# How is the UI deployed?
In the Gateway app's [configuration](../blob/main/src/Apps/MlbTheShowForecaster.Apps.Gateway/appsettings.json), you will see the following config options:
 - `Auth:AllowCors` - True to enable CORS (for development mode only). `Production` sets this to `false`
 - `CorsTrustedOrigins` - Array of trusted CORS URLs
 - `Spa:Active` - True to load a static SPA when starting the ASP.NET Core app

## Why is CORS not allowed in Production?
This is for security reasons. In `Production`, we also set `Spa:Active` to `true`. This means that the ASP.NET Core application will look in the webroot for the React SPA and load those static files. This ensures the only URLs that can make requests to the app are from the server itself.

Conversely, in `development` mode, `CORS` is enabled for ease of development. You just run the React app in its own dev server and point it to the URL for the local instance of the gateway app running on your system.

## How is the UI included?
Whenever the UI's repo has a release created, its CD pipeline uploads the React build files. And then when the gateway app's Docker image is built, it gets the React files for the latest release (can be overridden by specifying a tag) and includes them in the webroot. The gateway app then loads the React files as a static SPA.

# SignalR
Websockets are used to provide real-time updates about the jobs currently running in each domain. Each domain [publishes the progress](../blob/main/src/GameCards/Apps/MlbTheShowForecaster.GameCards.Apps.MarketplaceWatcher/RealTime/SignalRCommService.cs) of its jobs over its own SignalR hub. The gateway app connects to each domain's SignalR hub, and then [multiplexes](../blob/main/src/Apps/MlbTheShowForecaster.Apps.Gateway/SignalR/SignalRMultiplexer.cs) all the messages into its own SignalR hub that the UI consumes.