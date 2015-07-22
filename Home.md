
PART ONE:Intro to MVC
1.) The program first runs Startup.Configuration() which calls the method Startup.Auth.ConfigureAuth() then calls the HomeController.Index() to display the first page
2.)65151
3.) HomeController.About() and HomeController.Contact()

PART TWO: ADDING a CONTROLLER
1.)The RouteConfig.cs file contains the DEFAULT route, 
CONTROLLER = "Home" ACTION ="Index"  ID = UrlParameter.Optional
2.)The DEFAULT controller is the HOMECONTROLLER it's ACTION is to display the "Index" file
3.) Send the parameters in the URL using a QUERY string like this:
URL:  http://localhost:xxx/HelloWorld/Welcome/3?name=Rick
The ? (question mark) in the above URL is a separator, and the query strings follow. The & character separates query strings.
You can add a new MAPROUTE to your RouteConfig.cs file to add additional parameters you'd like to pass through the BROWSER like this
routes.MapRoute(
           name: "Hello",
           url: "{controller}/{action}/{name}/{id}"
       );
When a URL like below is entered it takes in the NAME as an additional parameter and uses the routes.MapRoute named "Hello" to send those parameters   
localhost:XXX/HelloWorld/Welcome/Scott/3.

PART THREE: ADDING A VIEW
1.)
2.) A ViewBag is a dynamic object that provides a convenient late-bound way to pass information to the view
3.)

PART FOUR: ADDING A MODEL
1.)
2.)

PART FIVE: CONFIGURING DATABASES
1.)
2.)The Connection String is found in the web.config file
3.)Connection string format:
    <connectionStrings>
    <add name="DefaultConnection" connectionString="Data Source=(LocalDb)\v11.0;AttachDbFilename=|DataDirectory|\aspnet-7_16_15_ExperIT_IntroMVC_Lab-20150716111434.mdf;Initial Catalog=aspnet-7_16_15_ExperIT_IntroMVC_Lab-20150716111434;Integrated Security=True" providerName="System.Data.SqlClient" />

    <add name="MovieDBContext" connectionString="Data Source=(LocalDB)\v11.0;AttachDbFilename=|DataDirectory|\Movies.mdf;Integrated Security=True" providerName="System.Data.SqlClient" />
    
  </connectionStrings>

PART SIX: SCAFFOLDING CONTROLLER
1.) jquery.validate.js (a javascript file that is bundled with other js files in the bundle.config file)
2.)@foreach (loops through each entry in the database and list it to the screen)
3.)App.Data folder in the Project. (Show all files if not visible)

PART SEVEN:UNDERSTANDING SCAFFOLDING CONTROLLERS
1.) GET Method
2.) POST Method
3.) @Html.HiddenFor(model => model.ID)
 @Html.LabelFor(model => model.Title, htmlAttributes: new { @class = "control-label col-md-2" })
 @Html.EditorFor(model => model.Genre, new { htmlAttributes = new { @class = "form-control" } })
@Html.ValidationMessageFor(model => model.Genre, "", new { @class = "text-danger" })

PART EIGHT: ADDING SEARCH
1.)Search uses a GET, it is only retrieving the information for the view. It doesn't alter the data. 
2.)
3.)

PART NINE: MIGRATIONS AND SEEDING
1.)seed(), it populates the database if the values that are hard coded in the method don't exit if they already exist it does nothing to that value. 
2.)You don't want 2 records with the same data, so checking for existence prevents this. A record could already exist if the user enters the same data twice or the same data again. 
3.)up() and down() methods

PART TEN: MIGRATIONS AND
1.)
2.)
3.)

PART ELEVEN MIGRATIONS AND SEEDING
1.)
2.)
3.)