in the web.config add the following.
<system.webServer>
    <handlers>
      <add name="HtmlFileHandler" path="*.html" verb="GET" type="System.Web.Handlers.TransferRequestHandler" preCondition="integratedMode,runtimeVersionv4.0" />
      <add name="PhpFileHandler" path="*.php" verb="GET" type="System.Web.Handlers.TransferRequestHandler" preCondition="integratedMode,runtimeVersionv4.0" />
    </handlers>
</system.webServer>


in the routes.config add the following maproute a static page 
routes.MapRoute(
            name: "CrazyPhpRoute",
            url: "wcms/json/products.php",
            defaults: new { controller = "Home", action = "About", page = UrlParameter.Optional }
            );

or a dynamic php page.
routes.MapRoute(
            name: "CrazyPhpRoute",
            url: "wcms/json/{page}.php",
            defaults: new { controller = "Home", action = "About", page = UrlParameter.Optional }
            );