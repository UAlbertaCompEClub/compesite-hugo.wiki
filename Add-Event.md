# Create a new event

We store newsletter posts with the following path: _content/events/events/YYYY-MM-DD-event-name.md_.

To create a new event, run the following command from the root of the repo:

`hugo new --kind event content/events/events/YYYY-MM-DD-event-name.md`

Make sure to replace YYYY with the year, MM with the month, and DD with the day of the event start.

For example, say we want to create a new event on December 19, 2019 for hacktime. Run:

`hugo new --kind newsletter content/events/events/2019-12-19-hacktime.md`

A new file _content/events/events/2019-12-19-hacktime.md_ will be created and populated with sample content. Replace the sample content with the contents of the newsletter for the week. Replace the sample content with the real contents. Make sure to change the fields **start** and **end** to the correct datetime of the start and end of the events as specified in [TOML date format](https://github.com/toml-lang/toml#offset-date-time). Do not include timezone information, since the build server will assume MST.

```markdown
+++
fragment = "event"
weight = 100

title = "EVENT TITLE"
start = 2019-12-19T21:12:32
end = 2019-12-19T21:12:32
+++

**When**: INSERT DATE HERE 
**Where**: INSERT TIME HERE

INSERT DESCRIPTION OF EVENT.
```

The event archetype is located at _archetypes/event.md_. Although it is entirely possible to create a new event by creating a new markdown file with the correct front matter in the appropriate directory, it is recommended to use `hugo new --kind event content/events/events/YYYY-MM-DD-event-name.md` to save time and prevent mistakes.