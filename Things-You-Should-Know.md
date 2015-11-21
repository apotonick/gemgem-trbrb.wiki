This page lists steps you shouldn't forget to set up your own Trailblazer app. As this is still in flux, these steps are not documented in the book, yet.

1. ~~Include the [Trb railtie](https://github.com/apotonick/gemgem-trbrb/blob/748828cf530ba324a45d67ca55a98e6069cc4960/config/application.rb#L30) for library/CRUD autoloading.~~
2. ~~Make sure your [Trb initializer](https://github.com/apotonick/gemgem-trbrb/blob/88dabcdbe9b75d2408e934093d945ad1732cd2f1/config/initializers/trailblazer.rb#L7) loads `trailblazer/autoloading`. This is all [documented here](https://github.com/apotonick/trailblazer#operation-autoloading).~~
3. ~~You also need [this trick](https://github.com/apotonick/gemgem-trbrb/blob/88dabcdbe9b75d2408e934093d945ad1732cd2f1/config/initializers/trailblazer.rb#L27) to avoid a `undefined method 'reforms_path'` error for now. This will be done automatically soon.~~
3. Include the `trailblazer-rails` gem.
3. For controller helpers (`run`, `form`, `present`, etc), include the [Trb controller module](https://github.com/apotonick/gemgem-trbrb/blob/master/app/controllers/application_controller.rb#L6) in your controller, or `ApplicationController` to enable it site-wide.
5. ~~DONE: The code examples all are written with Reform 2. This is why I link against the github version of Reform. Reform will hopefully be ready for the public in 2-4 weeks (sometime in June 2015).~~
6. My test setup for Minitest: https://gist.github.com/apotonick/aa768d47d56429b6dc4b
7. In earlier chapters, we're using controller tests. This will change to capybara integration tests with the final book version.