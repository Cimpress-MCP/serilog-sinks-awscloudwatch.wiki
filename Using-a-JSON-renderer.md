Various issues and pull requests discussed the simplicity of this library (that is, by default it just renders a standard message to text) and related missing features (such as providing enrichers). As example discussion, see [issue 37](https://github.com/Cimpress-MCP/serilog-sinks-awscloudwatch/issues/37).

The reason for not providing a specific JSON, XML or other custom renderer is that this library is about forwarding logs to cloud watch, and additional dependencies should be avoided for simplicity, single responsibility but also library size perspective.

That said, it's very easy to inject a custom renderer. One example is a JSON renderer. To provide a specific example, below some sample code.

In `Startup.cs`, configure the renderer like this:

```cs
var options = new CloudWatchSinkOptions
{
    LogGroupName = logGroupName,
    LogEventRenderer = new JsonLogMessageRenderer()
};

AmazonCloudWatchLogs client = new AmazonCloudWatchLogsClient(settings.GetAwsCredentials(), settings.GetRegionEndpoint());
var loggerConfig = new LoggerConfiguration()
    .MinimumLevel.Information()
    .Destructure.AsScalar<JObject>()
    .Destructure.AsScalar<JArray>()
    .Enrich.FromLogContext()
    //.Enrich.WithWhateverOtherData()
    .WriteTo.AmazonCloudWatch(options, client);
```

Create a custom rendering class, for example `JsonLogMessageRenderer.cs`, and base it on the following idea:

```cs
public class JsonLogMessageRenderer : ILogEventRenderer
{
    // the cached host name which is part of every log message
    private readonly string hostname;

    public JsonLogMessageRenderer()
    {
        hostname = Dns.GetHostName();
    }

    public string RenderLogEvent(LogEvent logEvent)
    {
        try
        {
            // try logging according to the preferred template
            using (var writer = new StringWriter())
            {
                // flatten the message as a simpler option to look at it within the RenderedMessage property of the JSON file
                logEvent.RenderMessage(writer);

                // create the message object
                var message = new {logEvent.MessageTemplate, logEvent.Properties, RenderedMessage = writer.ToString(), Level = logEvent.Level.ToString(), Exception = logEvent.Exception?.ToString(), Hostname = hostname};

                // serialize the object as JSON
                return JsonConvert.SerializeObject(message);
            }
        }
        catch (Exception exception)
        {
            try
            {
                var message = new {RenderedMessage = "Failed to render log message.", MessageTemplate = logEvent.MessageTemplate.Text, Exception = exception.ToString()};
                return JsonConvert.SerializeObject(message);
            }
            catch (Exception ex)
            {
                // fallback to just return the fact that we were unable to render the log message
                return "Unable to render log message. Reason was " + ex;
            }
        }
    }
}
```

Based on above example, it should be straight forward to create additional custom renderers, be it JSON, XML or any other custom format.