Aether Media Embeds is a Statamic add-on for the video and audio embed support of UAMS sites. It validates video and audio links in blueprints, gives templates the MIME type of a Box.com direct link, ships the lite-YouTube facade, and keeps the UAMS Health Talk podcast's episodes in step with the podcast's feed.

This wiki holds the walkthrough, the task guides, the reference and troubleshooting. The [README](https://github.com/UAMS-Web/aether-media-embeds#readme) keeps the overview.

## Getting started

*   [Installation](Installation): add the package to a Statamic site and turn on the parts it uses.
*   [Your first Health Talk sync](Your-first-Health-Talk-sync): configure the feed, run the sync and read its result on the dashboard.

## Guides

*   [Mapping Health Talk speakers](Mapping-Health-Talk-speakers): release the episodes a sync deferred by mapping their speakers.
*   [Validating video and audio links](Validating-video-and-audio-links): add a rule to a blueprint field and render a Box.com link.
*   [Lite video facade](Lite-video-facade): register the YouTube thumbnail-and-play-button component.
*   [Content-Security-Policy origins](Content-Security-Policy-origins): the origins a site's policy must allow for each embed.

## Troubleshooting

*   [Troubleshooting](Troubleshooting): one entry per symptom, with its cause and fix.

## Reference

*   [Health Talk configuration](Health-Talk-configuration): every `uams_health_talk` setting and its environment variable.
*   [Health Talk command, widget and permission](Health-Talk-command-widget-and-permission): the console command, the schedule, the dashboard widget, its route and its permission.
*   [Validation rules and modifier](Validation-rules-and-modifier): the nine URL rules, their messages, and `box_mime`.
*   [The `rss_feed` tag](RSS-feed-tag): its parameters, its items, and its cache.
*   [Stable handles](Stable-handles): every name a site may depend on, checked against the code by a test.

## Project

*   [Project](Project): where the add-on is developed and how to report a problem.
