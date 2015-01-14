This page lists steps you shouldn't forget to set up your own Trailblazer app. As this is still in flux, these steps are not documented in the book, yet.

1. Include the [Trb railtie](https://github.com/apotonick/gemgem-trbrb/blob/748828cf530ba324a45d67ca55a98e6069cc4960/config/application.rb#L30) for CRUD autoloading. 
2. Make sure your [Trb initializer](https://github.com/apotonick/gemgem-trbrb/blob/748828cf530ba324a45d67ca55a98e6069cc4960/config/initializers/trailblazer.rb#L6) loads `trailblazer/autoloading`.
3. For controller helpers (`run`, `form`, `present`, etc), include the [Trb controller module](https://github.com/apotonick/gemgem-trbrb/blob/master/app/controllers/application_controller.rb#L6) in your controller, or `ApplicationController` to enable it site-wide.