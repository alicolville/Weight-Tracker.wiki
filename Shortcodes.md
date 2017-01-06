The majority of the plugin revolves around the use of [WordPress Shortcodes](https://codex.wordpress.org/Shortcode_API). This allows you to place plugin functionality amongst your Page and Post content. For example, the main shortcode for the WLT plugin is:

**[weight-loss-tracker]**

Simply place this within the content of a Page or Post. When saved, the public won't see the sortcode as it will be replaced with the main Weight Loss Tracker tool.

![](https://www.yeken.uk/github-wiki-images/shortcode-example.png)

## Core Shortcodes

* [weight-loss-tracker] - main Weight Loss Tracker interface
* [weightloss_weight_difference] - total weight lost by the logged in member
* [weightloss_weight_start] - start weight of the logged in member
* [weightloss_weight_most_recent] - end weight of the logged in member
* [weightloss_weight_difference_from_target] - difference from target
* [weightloss_target_weight] - display a user's target weight

### [weight-loss-tracker]

This is the main shortcode for the plugin. For core, without this shortcode the plugin will serve no purpose. If you have Pro, you can use a combination of Pro shortcodes to rebuild parts of this one. However, this shortcode will display the graph, target form, weight form and data table. If you have the Pro version, you will also see the User Preference tab and advanced data tables. The chart display, target forms, use of tabs, etc can all be modified via the main settings page. The image below shows the shortcode in tab mode with Pro enabled:

![](https://www.yeken.uk/github-wiki-images/weight-loss-tracker-three-tabs.png?v=4)

There is only one argument for this shortcode (as of 3.1) "min-chart-points". This specifies how many weight entries must be present before the chart is displayed. By default, it is set to 2.

[weight-loss-tracker min-chart-points=5]

### [weightloss_weight_difference], [weightloss_weight_start], [weightloss_weight_most_recent] and [weightloss_weight_difference_from_target]

These tags are all self explanatory and can be embedded on one or more pages / posts. Below is an example of their output when all are placed on one page.

![](https://www.yeken.uk/github-wiki-images/core-text-shortcodes.png)

## Pro Shortcodes

The Pro version comes with two additional Shortcodes:

[weight-loss-tracker-chart] - Displays a chart
[weight-loss-tracker-form] - Displays a form

### [weight-loss-tracker-chart]

You can now place a Weight Loss Tracker chart anywhere on your site by placing this shortcode. It also has several arguments that can be used to override the defaults specified in the Admin setting page. The following is an example with all the arguments specified:

[weight-loss-tracker-chart user-id="1" max-data-points="5" type="line" weight-line-color="#000000" weight-fill-color="#CCCCCC" weight-target-color="red" show-gridlines="false" bezier="false" exclude-measurements="false"]

As you can see, each argument is self explanatory and also optional. If none are specified, it will use the defaults specified in the admin page and display data for the current user. The only attribute to explain is "user-id". If it isn't specified, it will display data for the current logged in user. However, say you wish to display data for a given member to all visitors simply get the ID of that user and specify it with "user-id".

The above shortcode gave the following chart:

![](https://www.yeken.uk/github-wiki-images/shortcode-chart.png)

### [weight-loss-tracker-form]

This shortcode allows you to display target and weight entry forms where you wish. It has four optional arguments:

* user-id - the ID of the user that data should be saved against. If not specified defaults to the current logged in user
* target - If set to true, specifies that the form is for recording target weight. Default is false.
* class - Allows you to specify an additional CSS class on the <form> element
* hide-titles - If set to true, the title (e.g. Target Weight) above the form will be hidden

Here are two examples. First, a standard weight entry form with the titles hidden:

[weight-loss-tracker-form target="true" class="additional-css-class" hide-titles="false"]

Output:

![](https://www.yeken.uk/github-wiki-images/shortcode-form.png)

Target form:

[weight-loss-tracker-form user-id="1" target="true"]

Output:

![](https://www.yeken.uk/github-wiki-images/shortcode-form-target.png)

### [weight-loss-tracker-table]
(as of version 3.1)

This shortcode allows you to display a data table for a given user. It's default will display the data for the current user logged in:

[weight-loss-tracker-table]

If you would like to display a table for a given user then use the following syntax:

[weight-loss-tracker-table user-id="5"]

Output:

![](https://www.yeken.uk/github-wiki-images/shortcode-table.png)

### [weight-loss-tracker-most-recent-bmi]

As of version 4.0, you are now able to add the following shortcode to display a user's latest BMI:

[weight-loss-tracker-most-recent-bmi]

The shortcode has two arguments "display" and "no-height-text" - both of which are optional and control the shortcode's output e.g.

[weight-loss-tracker-most-recent-bmi display="label" no-height-text="Before calculating your BMI, you must enter your height"]

The "display" argument has the following options:
* display="index" [Default] - Renders the numerical value of the person's BMI.
* display="label" - displays the readable BMI label e.g. Healthy, Overweight, etc.
* display="both" - displays both the label and numerical value.

The "no-height-text" allows you to specify the message that is displayed to the user when they haven't entered their height.

### [weight-loss-tracker-total-lost]  

This shortcode displays the total lost or gained by the community and has the three arguments:

"display". By default the shortcode displays the words "Gained" and "Lost" in front of the weight value. The default also strips out the negative symbol when required. If you prefer to remove the text, but keep the negative symbol and only have the weight itself, set the display argument to "number" e.g. display="number"

"invert". By default the shortcode displays total community weight lost in negative numbers. For example, say the community lost 140Kg between them, the shortcode would actually show -140Kg. If the community has gained 140Kg between them then it will display 140Kg. Some people prefer to inverse this logic - if you wish to, set the argument "invert" to true e.g. 	invert="true"

"force-to-kg" - if set to true, override global and user settings and display in Kg.

Below is an example output from the shortcode.

[weight-loss-tracker-total-lost]

![](https://www.yeken.uk/github-wiki-images/weight-loss-tracker-total-lost.png)

### [weight-loss-tracker-league-table]

A shortcode that displays a league table of Weight Loss Tracker users and their gain / lost and has the following arguments:

"display". By default the shortcode displays the words "Gained" and "Lost" in front of the weight value. The default also strips out the negative symbol when required. If you prefer to remove the text, but keep the negative symbol and only have the weight itself, set the display argument to "number" e.g. display="number". By default it will be set to "number".

"invert". By default the shortcode displays total community weight lost in negative numbers. For example, say the community lost 140Kg between them, the shortcode would actually show -140Kg. If the community has gained 140Kg between them then it will display 140Kg. Some people prefer to inverse this logic - if you wish to, set the argument "invert" to true e.g. 	invert="true"

"force-to-kg" - if set to true, override global and user settings and display in Kg.

"number_to_show" - maximum number of records to show in table (defaul is 10).

"losers_only" - if set to "true" (Default is false) only people that have lost weight will be in the table.

"show_percentage" - if set to "true" (default) then the % lost / gained column is included in the table.

"ignore_cache" - by default the shortcode only looks in the database every 15 mins for the latest stats (reduces load on your database). If you wish to have instant stats, then set this argument to "true" (not recommended) e.g. ignore_cache="true"

"order" - Sort the table by weight lost / gained. "asc" = most lost first to least. "desc" least lost to most. e.g. order="desc"

[weight-loss-tracker-league-table display="number" losers_only="false"]

![](https://www.yeken.uk/github-wiki-images/wlt-league-table.png)
