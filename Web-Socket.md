### JavaScript Includes
* [MultiPlug.Ext.MPLib](https://github.com/british-systems/MultiPlug.Ext.MPLib) provides JavaScript libraries to connect to the MultiPlug Web Socket.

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
      });
    });
  </script>
</body>
</html>

