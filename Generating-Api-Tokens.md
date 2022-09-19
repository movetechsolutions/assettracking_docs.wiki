In order to use the API, you'll need to generate an API key that will be associated with your user. You can do this through the Moveassets web interface, by going to your account dropdown in the top right and clicking on "Manage API Keys".

<img width="379" alt="Api token pic" src="https://user-images.githubusercontent.com/57526446/191011991-1ff45c24-71a7-4e69-a6f0-362bd079307d.png">

If you run into an error when trying to create API tokens through the GUI, try running:

SHELL
`php artisan passport:install
php artisan passport:client --personal`

If you're planning on writing custom code to interact with the API or want to just use this interactive documentation to play with our development API, read on -- or get a quick start interacting with your API via Postman