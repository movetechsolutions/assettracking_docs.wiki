To pull data from the Moveassets API into Power BI, you will need to set up a new data source in Power BI. 

![power bi](https://user-images.githubusercontent.com/57526446/191023010-b8fb717b-d12c-407d-8be5-c4a8687bd4e7.png)
![power bi](https://user-images.githubusercontent.com/57526446/191023014-9ca77ccc-1c41-4432-838b-be5195f2dc5c.png)

Next you will set up your URL and HTTP parameters. You must use your API URL. You can find more information about our API endpoints within this documentation.

For the parameters you will need to [generate an API key]
 for the “Authorization” header which you will precede with “Bearer”.

As is the same whenever you [authenticate with the Snipe-IT REST API](https://snipe-it.readme.io/reference/authenticating-with-the-api), you will need to set an Accept header and set that value to application/json, and also a Content-Type header, and set that value to application/json.

It should look something like this, if your API key were MY-AWESOME-API-KEY:
<html>
<body>
<!--StartFragment-->

Header | Value
-- | --
Authorization | Bearer MY-AWESOME-API-KEY
Accept | application/json
Content-Type | application/json

<!--EndFragment-->
</body>
</html>

The Moveassets URL should include /api/v1/ and then whatever Moveassets specific endpoints you're looking to interact with.

![from web](https://user-images.githubusercontent.com/57526446/191023919-2c031fd4-b112-4e02-ad2d-0cc2c42ab82f.png)

Next be sure the connection type is set to Anonymous and then you are ready to connect.

![from web 2](https://user-images.githubusercontent.com/57526446/191023933-5ffb3bbb-1ad4-4bc7-96f7-4121c0cb1ea2.png)

This should complete your data source setup. Repeat these steps for each API URL you wish to query.