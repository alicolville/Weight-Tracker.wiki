The majority of the plugin revolves around the use of [WordPress Shortcodes](https://codex.wordpress.org/Shortcode_API). This allows you to place plugin functionality amongst your Page and Post content. For example, the main shortcode for the WLT plugin is:

[weight-loss-tracker]

Simply place this within the content of a Page or Post. When saved, the public won't see the sortcode as it will be replaced with the main Weight Loss Tracker tool.

![](https://www.yeken.uk/github-wiki-images/shortcode-example.png)

**Core Shortcodes**

* [weight-loss-tracker] - main Weight Loss Tracker interface
* [weightloss_weight_difference] - total weight lost by the logged in member
* [weightloss_weight_start] - start weight of the logged in member
* [weightloss_weight_most_recent] - end weight of the logged in member
* [weightloss_weight_difference_from_target] - difference from target

*[weight-loss-tracker]*

This is the main shortcode for the plugin. For core, without this shortcode the plugin will serve no purpose. If you have Pro, you can use a combination of Pro shortcodes to rebuild parts of this one. However, this shortcode will display the graph, target form, weight form and data table. If you have the Pro version, you will also see the User Preference tab and advanced data tables. The chart display, target forms, use of tabs, etc can all be modified via the main settings page. The image below shows the shortcode in tab mode with Pro enabled:

![](https://www.yeken.uk/github-wiki-images/weight-loss-tracker-three-tabs.png)

There are no arguments for this shortcode.

*[weightloss_weight_difference], [weightloss_weight_start], [weightloss_weight_most_recent] and [weightloss_weight_difference_from_target]*

These tags are all self explanatory and can be embedded amongst more that one page / post on your site. Below is an example of their output when all placed on one page.

![](https://www.yeken.uk/github-wiki-images/core-text-shortcodes.png)

