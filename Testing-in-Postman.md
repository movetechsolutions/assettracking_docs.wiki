# How to test requests using the popular Postman application

[Postman](https://www.postman.com/) is a popular and powerful API tool that allows you to build API requests using a GUI from your desktop without having to know cURL or other programming languages. You can use Postman during development to test API endpoints, or you can use it to access your real-world Moveassets installation (self-hosted or hosted with us) - and all of the API calls documented within the Moveassets API documentation here can be reproduced using Postman.

If you're new to Postman, getting started can be a little daunting, but you'll soon see it's not that difficult.

1. Install Postman
Go to https://www.postman.com/ and download the application for whatever desktop platform you're using.

2. Generate an API token
Follow the directions on Generating an API Token Once you hit "Create", the window should return what looks like a long string of characters. Make sure you copy this down somewhere.

🚧
The API token will only be shown to you ONCE, so make sure you store it in Postman or somewhere else while you're getting this set up.
<img width="1233" alt="PAT pic" src="https://user-images.githubusercontent.com/57526446/191014200-b0159729-88b8-48a2-b86a-64286f1447e0.png">
📘
If you get a "Whoops" message when creating your first API token...

run php artisan passport:install from your Moveassets project root.

That long string of letters and numbers is your API personal access token. You'll need this in every call you make to the Moveassets API.

If you try to make requests to the API without your personal access token (or an incorrect one), you'll see the following from Postman:

<img width="1197" alt="postman pic" src="https://user-images.githubusercontent.com/57526446/191014862-a4f02346-96d0-4ffc-8521-a039e625ebf3.png">

❗️
NEVER SHARE THIS TOKEN
This Personal Access Bearer Token should not be shared with anyone else, and should never be used in client-side javascript.

<html>
<body>
<!--StartFragment--><h2 class="heading heading-2 header-scroll" align="" style="box-sizing: border-box; margin-top: var(--markdown-title-marginTop,1em); margin-bottom: var(--markdown-title-marginBottom,1rem); line-height: 1.25; color: rgb(56, 66, 72); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: var(--markdown-title-size,1.5em); font-weight: var(--markdown-title-weight,600); display: flex; -webkit-box-pack: start; justify-content: flex-start; -webkit-box-align: center; align-items: center; position: relative; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="heading-text" style="box-sizing: border-box; -webkit-box-flex: 1; flex: 1 1 100%;">3. Setting it up in Postman</div><a aria-label="Skip link to 3. Setting it up in Postman" class="heading-anchor-icon fa fa-anchor" href="https://snipe-it.readme.io/reference/testing-in-postman#3-setting-it-up-in-postman" style="color: inherit; text-decoration: none; display: inline !important; font-style: normal; font-variant: normal; font-weight: normal; font-stretch: normal; line-height: 1; font-family: FontAwesome; font-size: 0.8rem !important; text-rendering: auto; -webkit-font-smoothing: antialiased; box-sizing: border-box; transition: all 0.2s ease 0s; opacity: 0; order: -1; right: 516px; margin-right: -0.8rem; transform: translateX(-100%); position: absolute !important; top: unset !important; padding: 0.8rem 0.2rem 0.8rem 0px !important;"></a></h2><p style="color: rgb(59, 59, 57) !important; box-sizing: border-box; margin-top: 0px; margin-bottom: 15px; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The quickest way to get started is to open a new Postman tab and enter your values directly, as documented in the<a target="_self" href="https://snipe-it.readme.io/v5.0.0-develop/reference" style="color: rgb(137, 46, 136); text-decoration: underline; box-sizing: border-box; transition: all 0.15s ease 0s;"><span> </span>Authenticating with the API section</a>.</p><div class="rdmd-table" style="box-sizing: border-box; margin-top: 15px; margin-bottom: 15px !important; display: block; position: relative; color: rgb(56, 66, 72); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="rdmd-table-inner" style="box-sizing: content-box; min-width: 100%; overflow: auto; width: 516px;">

Key | Value
-- | --
Authorization | Bearer MY-AWESOME-API-KEY
Accept | application/json
Content-Type | application/json

</div></div><!--EndFragment-->
</body>
</html>
3. Setting it up in Postman
The quickest way to get started is to open a new Postman tab and enter your values directly, as documented in the[ Authenticating with the API section](https://snipe-it.readme.io/v5.0.0-develop/reference).

Key	Value
Authorization	Bearer MY-AWESOME-API-KEY
Accept	application/json
Content-Type	application/json

📘
Make sure you add "Bearer" before your API token, as pictured above and below. Simply putting in the API token without Bearer prefacing it will not work.
Where this can get confusing is exactly where to put these key/values. It's critical that you put these in the HEADERS section of the Postman interface.

<img width="559" alt="postman api" src="https://user-images.githubusercontent.com/57526446/191016193-6e731d9a-811d-4a90-91a0-0bcaa08c6a70.png">

Once you have those three Header key/values set, you can immediately start using Postman to interact with the API.
It's a little counter-intuitive, but in the Authorization tab of Postman, you'll want to select "No Auth". This is because you're already including the bearer token in the Headers section. (There are other ways to store your authentication tokens in Postman using Environments, but that's out of scope for this documentation.)

<img width="660" alt="api 3 pic" src="https://user-images.githubusercontent.com/57526446/191016620-fc71a8b5-9fa5-4e0b-9226-efe9ea19c533.png">


Example Doing a PATCH Update in Postman
In this example, we're going to do a PATCH update (one where we only update the fields we pass through the request) on a user in our database. The user's ID in our example is ID 51.

First let's start by doing a GET request to make sure the user we're about to update is the right one. In the Postman UI, make sure the method type is GET, pass the correct Snipe-IT user endpoint (/api/v1/users/51), then click SEND.

<img width="660" alt="Postman pic2" src="https://user-images.githubusercontent.com/57526446/191016854-b4f5f696-00af-4572-85d5-b78e041469c2.png">

We can see that the record for user ID 51 looks correct via that GET request, so now let's make an update. We're going to update Vivianne Feeney's first name from Vivianne to Awesomesauce.

We need to change the method of the request to PATCH, and add a new field in the BODY tab, as seen below. Since we're changing the first_name record for that user, we need to pass the PATCH request first_name as a key and Awesomesauce as the value for that key


<img width="660" alt="postpic" src="https://user-images.githubusercontent.com/57526446/191017125-122dfd54-68af-4ac5-8576-f09cf857df6f.png">

Once we've hit SEND, we can see that there is a success message, and the response we get back from the server shows us the newly updated user record with Awesomesauce as the first name.


