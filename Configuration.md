# Configuration

Poco.Sql allows you to configure it's behavior, which affects the way it creates queries, handle caching and map objects.

To configure Poco.Sql you use the static `Initialize' method inside the `Configuration` class of Poco.Sql library.

    Configuration.Initialize(config =>
    {
        // configuration
    }

The configuration object supports the following configuration options: