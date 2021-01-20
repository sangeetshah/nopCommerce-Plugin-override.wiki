
Understand nopCommerce 4.30 structure and code techniques.


Below topic.

1) nopCommerce code structure.
2) Code techniques
    I. Plugin 
    II. Create table using plugin
    III. How to override action method using plugin
    IV. How to override service/modelfactory method using plugin
    V. How to use action filter using plugin
    VI. How to use Event consumer events using plugin
    VII. How to override view file using plugin
    VIII. How to do customization into project

















1) nopCommerce code structure.



















1. Libraries\Nop.Core
classes for nopCommerce, such as caching, events, and business objects (for example, Order and Customer entities). 
→ All table entity is define into domain folder 
→ EngineContext helps to declare the instance of interface that used into your services and methods.
Infrastructure/ EngineContext

→ This project also contain the value into static class instead of hard coded values. 
e.g. NopCustomerDefaults

nopCommerce uses the Code-First approach. It allows you to define entities
IstoreContext created interface but implemenation define into nop.web.framwork


Question
what is nop.Core?
Why its used into nopCommerce.
How many feature it contain?
Its depended with any another project or not?

2. Libraries\Nop.Data
Builders:-				
  		This project contain the Builders that help to define the table name to entity of class or mapping with class to table(we can set the validation of entity).
Builders.Customers/CustomerBuilder

Migrations:- 
	 	Help to create table of domain class into database at the time of project installation.
classes and functions for reading and writing to a database
nopCommerce follow the repository pattern(EntityRepository).

Question
what is nop.Data?
Why its used into nopCommerce.
How many feature it contain?
Its depended with any another project or not?

3. Libraries\Nop.Service
services, business logic, validations or calculations related with the data(Business Access Layer (BAL))
PagedList concept into service. 

Question
what is nop.Service?
Why its used into nopCommerce.
How many feature it contain?
Its depended with any another project or not?

4. Plugins
Its having the individual add-On’s(Libraries). 
	Plugins dll are automatically copied in Nop.Web/Plugin directory when we build our project.

Question
what is Plugins?
Why its used into nopCommerce.
Its depended with any another project or not?

5. Presentation/Nop.Web
	this one is MVC web application project included as an area.
DataSettings.json
plugins.json
defaultResources.nopres.xml
area- admin 
1. product list page how work, create,update,delete
public area
1. product detail page
RouteProvider (/Infrastructure/)
Logs folder
Plugin dll that ready to use.
Themes folder

Question
what is nop.web project?
Why its used into nopCommerce.
Its depended with any another project or not?



6. Presentation/Nop.Web.Framework
	Its contain the common presentation(shared logic for admin/public website) things for the Nop.Web project.
→ SlugRouteTransformer file help to call the related action method based on seName from url.
→ Custom TaqHelper be used from this project like we are using nop-Editor,nop-Label into view file of admin and front end. 
→ Controllers > BaseController.cs
→ WebWorkContext implement into this project.

Question
what is nop.web.framwork project?
Why its used into nopCommerce.
Its depended with any another project or not?


7. Test/
It contain the test project of Nop.Core,Nop.Data,Nop.Services,Nop.Web

nopCommerce widely use caching to improve performance.  

2) Code Techniques

 I have created one plugin for the sample. 


i) Create table using plugin

For demo purpose I have create notification.cs class with one property and created SchemaMigration.cs  file to create table into database at the time of plugin installation.

Question
→ How to create table using plugin?



ii) How to override action method using plugin

Right now I am going to override the contact us(action method) page from my plugin. I have created Routeprovide file and mapped “contactus” route with my newly create controller name and action method name of my plugin. Make sure that we have to set Priority to max value so our action method will be getting call instead of default contact us action method.

Question
→ What is the mean of override?
→ How to override action method?
→ Why we have to override controller action method.


iii) How to override service/modelfactory method using plugin

I have created one new service name “MyPlugIn_CustomerRegistrationService” and inherit with “CustomerRegistrationService”.

Newly create service having base method name into their contractor and copy the RegisterCustomer method with set override value to call my service method. I have override RegisterCustomer service method. 

We have to dependencies injection with this newly created service name into newly created DependancyRegister class and  set as below code

builder.RegisterType<MyPlugIn_CustomerRegistrationService>().As<ICustomerRegistrationService>().InstancePerLifetimeScope();


Question
→ How to override action method?
→ Why we have to override service method.


iv) How to use action filter using plugin
I have created new file name is ”AutoAddRolesFilterAttribute.cs” into Filters folder. So we have  to perform some modification when customer register get action method is called.

We have to add this file name into NopStartup.cs to get call at the time of method get call from front side 

services.AddScoped<AutoAddRolesFilterAttribute>();
services.AddMvc(options =>
            {
                options.Filters.Add(typeof(AutoAddRolesFilterAttribute));         // By type
            }).SetCompatibilityVersion(CompatibilityVersion.Version_2_0);

and need to set this file name into dependency file. 

builder.RegisterType<AutoAddRolesFilterAttribute>().As<IFilterProvider>().InstancePerLifetimeScope();

We are only set session value when customer register action method is called.


Question
→ What is action filter in nopCommerce.
→ How to use action filter?


vi) How to use Event consumer events using plugin

I have create EventConsumer file into service folder for to track the CustomerLoggedInEvent. So we can able to get the call into our method when any of user is successfully loggedIn. In this method we can able to get all detail of logged in customer.

→ event search into solution explorer.


Entity Insert,Update,Delete event

I have created ShoppingCartItemEntityEvent to track the shoppingcartItem insert method event. So we always get call in out method when shoppingCartitem record into table.


Question
→ What is event consumer in nopCommerce.
→ 


vii) How to override view file using plugin

I have override the _ProductBox partial view file into our plugin to modify some of changes into this view file. 

For this we have created ViewLocationExpander.cs file and add our view file name into this file when _ProductBox partial view file getting call. It find view file from our plugin instead from default location of view file.

We have to add  this  ViewLocationExpander.cs file into NopStartUp.cs file with the RazorViewEngineOptions 

viiii) How to do customization into project
  I have created one property name is “Note” into product entity and insert data from admin side and display into front side on product detail page.

