### MultiPlug Websocket

_A WebSocket is a computer communications protocol, providing a simultaneous two-way communication channel over a single Transmission Control Protocol (TCP) connection._

_WebSocket is distinct from HTTP used to serve most webpages. Although they are different, RFC states that WebSocket "is designed to work over HTTP ports 443 and 80 as well as to support HTTP proxies and intermediaries", thus making it compatible with HTTP. To achieve compatibility, the WebSocket handshake uses the HTTP Upgrade header to change from the HTTP protocol to the WebSocket protocol._

* MultiPlug uses a Web Socket to update the User Interface with Live data. The Web Socket can also be connected to via Desktop Applications.

### JavaScript Includes
* [MultiPlug.Ext.MPLib](https://github.com/british-systems/MultiPlug.Ext.MPLib) provides JavaScript libraries to connect to the MultiPlug Web Socket.
* @Model.Extension.GetSubscriptionByGuid("") allows you to lookup a static, known value, to a runtime dynamic value.
* A Subscription is made via the Http Response Controller and the page will only receive these Event IDs

### Example Html and .Net Razor Code (.cshtml)
```
@model MultiPlug.Base.Http.EdgeApp

<!DOCTYPE html>
<head>
  <script src="@Raw(Model.Context.Paths.Roots.Assets)multiplug.ext.mplib/scripts/jquery-1.10.2.js" type="text/javascript"></script>
</head>
<body>
  <script src="@Raw(Model.Context.Paths.Roots.Assets)multiplug.ext.mplib/scripts/websocket.min.js" type="text/javascript"></script>
  <script src="stream/hubs"></script>
  <script src="@Raw(Model.Context.Paths.Roots.Assets)multiplug.ext.mplib/scripts/multiplug.js?id=@Model.Context.WebSocketId" type="text/javascript"></script>
  <script>
    $(document).ready(function () {
      $.connection.wS.on("Send", function (id, Group) {
        EVENT CODE GOES HERE
        if( id == '@Model.Extension.GetSubscriptionByGuid("TheAlias")')
        {
          EVENT CODE GOES HERE
        }
      });
    });
  </script>
</body>
</html>
```

### Example .Net C# Http Response Controller
```
[HttpEndpointType(HttpEndpointType.App)]
[ViewAs(ViewAs.FullScreen)]
[Name("A Hello World App")]
public class HelloWorldApp : Controller
{
}

public class HomeController : HelloWorldApp
{
  public HomeController()
  {
  }

  public Response Get()
  {
    return new Response
    {
      Subscriptions = new Subscription[]
      {
        new Subscription { Guid = "TheAlias", Id = "TheCurrentEventId" },
      },
      Model = new AEmptyModel
      {
      },
      Template = "TemplateName"
    }    
}
```

