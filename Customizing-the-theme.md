The site is built on the [Syna](https://about.okkur.org/syna/) theme. Syna is a theme that is built upon what they term "fragments". Each fragment is basically a markdown file with the _fragment_ variable set to the particular fragment type. One page in Hugo can be listed under a directory and can contain multiple fragments. Refer to the [documentation](https://themes.gohugo.io//theme/syna/docs/fragments/) for a more detailed explanation of Syna and how fragments work in Syna.

# Custom Fragments
 
As per Syna documentation, new custom fragments are located in _layouts/partials/fragments/_. Currently, the theme has the following custom fragments: *custom_nav*, *custom_footer*, and *custom_copyright*. These fragments are essentially the same as their Syna counterparts: [*nav*](https://themes.gohugo.io//theme/syna/fragments/nav/), [*footer*](https://themes.gohugo.io//theme/syna/fragments/footer/), and [*copyright*](https://themes.gohugo.io//theme/syna/fragments/copyright/).

# Overriding fragments and other layouts

Similar to how custom fragments can be created in _layouts/partials/fragments/_, if you add a new file in this folder that has the same name as a fragment in _themes/syna/layouts/partials/fragments/_, then the original fragment from the theme will be overriden. Since fragments in Syna are just [Hugo partials](https://gohugo.io/templates/partials/), any fragment can be overriden. Also, any layouts from the theme can be overriden as well as per the [Hugo documentation](https://gohugo.io/templates/lookup-order/).

For example, in our repo _layouts/head.html_ overrides _themes/syna/layouts/head.html_ in order to add a _fullcalendar_ config setting in the Syna [config fragment](https://themes.gohugo.io//theme/syna/fragments/config/). 

For the _fullcalendar_ config setting, _fullcalendar.calendarElement_ revers to the html div id that contains a calendar to embed into the page. _fullcalendar.calendarObj_ is basically a [fullcalendar.calendar object](https://fullcalendar.io/docs) with _fullcalendar.calendarObj.events_ always being a url of a json file relative to _content/_. 

```toml
[[fullcalendar]]
  calendarElement = "upcomingEventsCalendar"

  [fullcalendar.calendarObj]    
    events = "events/index.json"
    plugins = ["bootstrap", "list"]
    themeSystem = "bootstrap"
    header = false
    defaultView = "list"
    [fullcalendar.calendarObj.views]
        [fullcalendar.calendarObj.views.list]
            [fullcalendar.calendarObj.views.list.duration]
                days = 240
```